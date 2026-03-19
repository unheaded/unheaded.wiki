# ADR-018: Zhen RAFT Training — Battle Plan

**Status:** Planned
**Date:** 2026-03-16
**Deciders:** Developer, Scientist
**Depends on:** ADR-017 (context window optimization — complete)

## Context

Upgrade Zhen from base Mistral-7B (RAG only) to a RAFT-tuned Mistral-7B that has learned how to use retrieved context effectively. Same retrieval pipeline, smarter model underneath.

**Current state:** Zhen answers from raw Mistral-7B + RAG context stuffing. The model has no training on Unheaded-specific material — it treats retrieved chunks as generic text.

**Target state:** Zhen answers from a fine-tuned model that understands Unheaded terminology, architecture patterns, and how to extract answers from noisy retrieval results (source doc + distractor chunks = RAFT).

### What RAFT Is (vs RAG)

**RAG** = Retrieval-Augmented Generation. At query time, retrieve chunks from FAISS, stuff into prompt. Model reads them cold.

**RAFT** = Retrieval-Augmented Fine-Tuning. Train the model on QA pairs that include retrieved context (oracle + distractor chunks), so it learns:
- How to identify the relevant chunk among noise
- How to extract precise answers from Unheaded-specific documentation
- Unheaded terminology, architecture names, port numbers, service roles

### Hardware

| Component | Spec | Constraint |
|-----------|------|------------|
| GPU | AMD RX 7700 XT | 12 GB VRAM (shared with inference) |
| RAM | 16 GB DDR5 | Limits batch size during training |
| ROCm | 6.4.2 | Installed, llama.cpp uses it for inference |
| Storage | ~100 GB free | Merged model + GGUF intermediates need ~30 GB |

### Current State of Pipeline

| Script | Purpose | Status |
|--------|---------|--------|
| `05_generate_qa.py` | Generate QA pairs from Ring 1 corpus via Mistral | Works |
| `11_generate_qa_ring234.py` | Generate QA pairs from Ring 2-4 corpus | Works |
| `07_prepare_training.py` | Format QA → Mistral instruct training examples | Works |
| `08_train_qlora.py` | QLoRA fine-tuning (4-bit, LoRA rank 16) | Untested (dep issue) |
| `09_merge_and_quantize.sh` | Merge adapter → GGUF → Q5_K_M quantize | Untested |
| `10_hotswap_index.py` | Swap active FAISS index without restart | Works |

### Training Data

| File | Entries | Notes |
|------|---------|-------|
| `raft_dataset.jsonl` | 401 | Ring 1 QA pairs |
| `raft_dataset_ring234.jsonl` | 215 | Ring 2-4 QA pairs |
| `raft_dataset_combined.jsonl` | 616 | Combined |
| `training/train.jsonl` | 360 | 90% split (Ring 1 only!) |
| `training/eval.jsonl` | 41 | 10% split |

**Problem:** Only 360 training examples. This is far too few for meaningful fine-tuning. Need 2K-5K minimum, ideally 10K+.

### Dependency Blocker

| Package | Installed | Issue |
|---------|-----------|-------|
| PyTorch | 2.10.0+cu128 (CUDA) | **Wrong build.** Need ROCm build for GPU training. |
| ROCm | 6.4.2 | Installed, but no ROCm PyTorch wheel for Python 3.13 yet. |
| bitsandbytes | Not installed | Needed for 4-bit QLoRA. ROCm support is experimental. |

**Root cause:** Python 3.13 + ROCm 6.4 = no prebuilt PyTorch wheel available from pytorch.org. Options:
1. Build PyTorch from source with ROCm 6.4 support (complex, 1-2 hours)
2. Use Python 3.12 in a separate venv (easiest)
3. Use `unsloth` which bundles its own ROCm-compatible torch

## Decision

### Battle Plan

#### Phase 1: Expand Training Data (No GPU needed)

Generate more QA pairs using the existing Mistral-7B inference server (already running at `-c 16384`).

- Run `05_generate_qa.py --count 2000` against the full Ring 1 corpus → expand to ~2000 entries
- Run `11_generate_qa_ring234.py --count 1000` for Ring 2-4 → expand to ~1000 entries
- Combine and deduplicate
- Rebuild training split: 90/10 train/eval, target 2500+ train, 250+ eval

**Milestone:** 3000+ QA pairs in `training/train.jsonl`, formatted as Mistral instruct.

#### Phase 2: Fix PyTorch ROCm (Required for GPU Training)

**Option A (Recommended): Separate Python 3.12 venv for training**

```bash
python3.12 -m venv ~/.venv/zhen-train
~/.venv/zhen-train/bin/pip install torch --index-url https://download.pytorch.org/whl/rocm6.2
~/.venv/zhen-train/bin/pip install transformers peft trl datasets accelerate
~/.venv/zhen-train/bin/pip install bitsandbytes
```

The inference venv (`~/.venv/zhen`) stays on Python 3.13 — it doesn't need GPU PyTorch (it talks to llama.cpp via HTTP).

**Milestone:** `torch.cuda.is_available() == True` in training venv, with AMD GPU detected.

#### Phase 3: Training Config Updates

Update `08_train_qlora.py` with:

- `max_seq_length: 4096` (was 2048 — match expanded context window)
- `lora_rank: 16`, `lora_alpha: 32`
- `per_device_train_batch_size: 1` (safer for 12GB with 4096 seq)
- `gradient_accumulation_steps: 8` (effective batch 8)
- `num_train_epochs: 2` (more data means fewer epochs needed)
- `gradient_checkpointing: True` (critical for VRAM)

#### Phase 4: Train

```bash
# Stop inference server to free VRAM (training needs full 12GB)
kill $(lsof -ti :20100)
source ~/.venv/zhen-train/bin/activate
cd ~/tmp/unheaded/raft/scripts
python3 08_train_qlora.py
```

**Expected:** 1-3 hours, ~10-11 GB VRAM, output: `training/checkpoints/final-adapter/` (~100 MB LoRA weights)

#### Phase 5: Merge + Quantize + Deploy

`./09_merge_and_quantize.sh` produces:
1. `training/merged-model/` — full Mistral-7B with LoRA weights merged (~14 GB)
2. `models/zhen-raft-mistral-7b-f16.gguf` — GGUF float16 (~14 GB)
3. `models/zhen-raft-mistral-7b-q5km.gguf` — Q5_K_M quantized (~5 GB)

Deploy by updating `start-zhen.sh` to point to `zhen-raft-mistral-7b-q5km.gguf`.

#### Phase 6: Validate

A/B comparison — run the same 20 questions against both models.

**Test categories:**
1. Unheaded-specific: "What port does Wotan use?" (should answer 18000/18001 precisely)
2. Architecture: "Explain the 6 layers" (should match CLAUDE.md exactly)
3. Retrieval quality: Give it 3 chunks (1 relevant, 2 distractors) — does it pick the right one?
4. General knowledge: "What is eBPF?" (should not degrade general ability)
5. Conversation follow-up: multi-turn with "elaborate on #3" style queries

**Success criteria:**
- Unheaded-specific questions: >80% factually correct (vs ~50% now)
- No regression on general knowledge
- Speed: within 5% of baseline

#### Phase 7: Continuous Improvement Loop

1. **Conversation mining:** Export good Q&A from `zhen_conversations` table → add to training set
2. **Remember → Train loop:** "Remembered" answers (via UI button) become future training examples
3. **Teach → Train loop:** `/api/v1/teach` content queued for next training batch
4. **Periodic retraining:** Monthly or after 500+ new QA pairs accumulated
5. **Model versioning:** Keep old GGUFs so you can roll back

## Consequences

### Positive
- Zero cost — all local, all open-source, all on hardware you own
- Experiment-driven quality improvement
- Continuous improvement loop built in from day one

### Negative
- PyTorch ROCm setup is non-trivial
- RAFT model may degrade general knowledge if training data is too narrow
- ~1-2 day implementation time from start to production

## Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| PyTorch ROCm doesn't work on this hardware | Training blocked | Option B/C, or rent cloud GPU for training only |
| 12GB VRAM OOM during training | Training crashes | Reduce batch_size=1, seq_len=2048, lora_rank=8 |
| RAFT model degrades general knowledge | Worse at non-Unheaded questions | Eval set includes general knowledge questions |
| QA generation produces low-quality pairs | Model learns garbage | Manual review of sample, filter by answer length/quality |
| bitsandbytes ROCm broken | Can't do 4-bit QLoRA | Use 8-bit or full precision with aggressive gradient checkpointing |

## Timeline Estimate

| Phase | Effort | Calendar |
|-------|--------|----------|
| Phase 1: Expand training data | ~4 hours (automated) | Day 1 |
| Phase 2: Fix PyTorch ROCm | ~1-2 hours | Day 1 |
| Phase 3: Update training config | ~15 minutes | Day 1 |
| Phase 4: Train | ~2-3 hours (automated) | Day 1-2 |
| Phase 5: Merge + quantize | ~30 minutes (automated) | Day 2 |
| Phase 6: Validate | ~1 hour | Day 2 |

**Total:** ~1-2 days from start to RAFT-tuned Zhen in production.

## References

- Existing pipeline: `raft/scripts/05_generate_qa.py` through `09_merge_and_quantize.sh`
- Training data: `raft/raft_dataset_combined.jsonl` (616 existing pairs)
- Model: `raft/models/mistral-7b-instruct-q5_k_m.gguf` (base, 5.1 GB)
- ADR-017: Context window benchmark results (16384 tokens, zero speed loss)
- Benchmark data: `raft/experiments/context_window_benchmark.json`
- [RAFT paper](https://arxiv.org/abs/2403.10131): "RAFT: Adapting Language Model to Domain Specific RAG"

---

- [[ADR Index|ADR-Index]]
- **Source:** [docs/adr/ADR-018-zhen-raft-training-battle-plan.md](../docs/adr/ADR-018-zhen-raft-training-battle-plan.md)
