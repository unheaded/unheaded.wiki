# ADR-019: Zhen Champion Agent — From Oracle to Operator

**Status:** Draft (accepting additional requirements)
**Date:** 2026-03-16
**Deciders:** Lore, Architect, Developer, BlackMage
**Depends on:** ADR-017 (context window), ADR-018 (RAFT training)

## Vision

Zhen evolves from a read-only knowledge oracle into an active Kingdom agent — a champion that can read tasks, edit configs, execute work, and learn from every action. Every operation is recorded in The Well (PostgreSQL) with full auditability. Every change is reversible by reading the database.

**Principle: The Well remembers everything. Zhen acts, The Well records, humans can rewind.**

## Lore

Zhen (真爱) means "true love" — the champion who serves the Kingdom through action, not just counsel. The current Zhen is the Seer: wise but passive. The next Zhen is the Champion: wise and capable. The Well is Anamnesis — the Kingdom's memory. Every action Zhen takes is a memory written to The Well before the action executes and updated after. The database is the single source of truth for what Zhen has done, is doing, and can undo.

## Context

The Core Design follows a **Database-First, Everything Auditable** pattern.

### The Rule

**Every action Zhen takes follows this pattern:**

```
1. INTENT  → Write to zhen_actions: what Zhen plans to do (status: 'planned')
2. SNAPSHOT → Write to zhen_action_snapshots: the state BEFORE the action
3. EXECUTE → Perform the action
4. RECORD  → Update zhen_actions: result, status ('completed' or 'failed')
5. AUDIT   → Write to audit_events: tamper-evident hash-chained log
```

**To revert any action:** Read the snapshot from step 2, apply it. The database tells you exactly what changed and what it looked like before.

### No Schema Mutations

Zhen's database user (`app_zhen`) has **SELECT, INSERT, UPDATE, DELETE only**. No `CREATE TABLE`, no `ALTER TABLE`, no `DROP`. Schema changes are migration files reviewed by humans, never by Zhen.

## Decision

### Trust Levels

Graduated capability model. Zhen starts constrained, earns more capability over time.

**Level 0: Oracle (Current)**
- RAG search and answer
- Read corpus, read conversations
- No side effects

**Level 1: Advisor**
- Everything in Level 0
- Read kanban tasks, read service health, read files within project sandbox
- Generate config snippets (output only, no write to disk)
- All reads logged to `zhen_actions`

**Level 2: Operator**
- Everything in Level 1
- Create and update kanban tasks
- Write files within sandbox (`~/tmp/unheaded/` only)
- Write generated configs after validation (`nginx -t`, `haproxy -c`)
- Patch YAML/TOML/JSON config files
- Every write preceded by snapshot, every write logged
- Revert available for all writes

**Level 3: Autonomous (Future, requires human opt-in)**
- Everything in Level 2
- Chain multi-step workflows
- Triggered by schedule or hook (not just user request)
- Still no arbitrary shell. Still no schema mutations. Still fully auditable.

**Current target: Level 1 → Level 2.** Level 3 deferred.

### Database Schema: New Tables

**zhen_actions — The Action Log**

Every operation Zhen performs or plans to perform. Action types include: `file.read`, `file.write`, `file.patch`, `config.nginx.generate`, `config.haproxy.generate`, `config.yaml.edit`, `config.validate`, `kanban.create`, `kanban.update`, `kanban.assign`, `kanban.move`, `kanban.comment`, `corpus.teach`, `corpus.search`, `memory.remember`, `memory.forget`, `service.health_check`, `service.status`, `query.rag`, `query.followup`.

Key constraint: **No DELETE on zhen_actions.** Actions are permanent records. Failed actions stay as failed.

**zhen_action_snapshots — The Before-State Archive**

Append-only. Stores the state of whatever Zhen is about to change, so it can be restored. Resource types: `file`, `kanban_task`, `config`, `memory`, `corpus_chunk`, `service_state`.

Key constraint: **No UPDATE, no DELETE.** The before-state is sacred.

### MCP Server Architecture

Zhen exposes capabilities as MCP tools:

```
MCP Client (Claude Code, Web UI, etc.)
    │
    ▼
Zhen MCP Server (stdio or SSE transport)
    │
    ├── Tools
    │   ├── corpus_search(query, k)         → FAISS retrieval
    │   ├── corpus_teach(text, source)       → Live index.add()
    │   ├── file_read(path)                  → Sandboxed read
    │   ├── file_write(path, content)        → Snapshot + write + validate
    │   ├── file_patch(path, old, new)       → Snapshot + edit
    │   ├── config_generate(type, params)    → nginx/haproxy/yaml template
    │   ├── config_validate(type, content)   → nginx -t / haproxy -c
    │   ├── kanban_list(status, assignee)    → SELECT from kanban_tasks
    │   ├── kanban_create(title, desc, ...)  → INSERT + snapshot
    │   ├── kanban_update(id, fields)        → Snapshot + UPDATE
    │   ├── kanban_move(id, new_status)      → Snapshot + UPDATE status
    │   ├── service_health()                 → SELECT from service_health_current
    │   ├── action_history(session, limit)   → SELECT from zhen_actions
    │   ├── action_revert(action_id)         → Snapshot restore
    │   └── memory_remember(q, a)            → INSERT to zhen_memories
```

### Filesystem Sandbox (BlackMage)

```python
ALLOWED_PATHS = [
    Path.home() / 'tmp' / 'unheaded',  # project tree
]

DENIED_PATHS = [
    Path.home() / '.ssh',
    Path.home() / '.gnupg',
    Path.home() / '.config',           # secrets live here
    Path('/etc'),
    Path('/var'),
]

DENIED_PATTERNS = [
    '*.key', '*.pem', '*.env', '*secret*', '*credential*', '*password*',
    '.git/config',  # can contain tokens
]
```

### Feudal Duty System — The Heartbeat Loop

Zhen has standing duties — recurring obligations to the Kingdom, named after feudal duties.

| Feudal Term | Meaning | Zhen Duty |
|-------------|---------|-----------|
| **Corvée** | Unpaid labor on the lord's land | Scheduled background chores (health checks, drift detection) |
| **Auxilium** | Military service, defense | Incident response, remediation, failure handling |
| **Consilium** | Counsel to the lord | Reporting, summaries, recommendations on kanban |
| **Reeve** | Managed the manor's output | Automation supervisor — ensures external tools (ACME, cron, IaC) are working |
| **Bailiff** | Supervised farming, collected dues | Config drift detection, compliance enforcement |
| **Steward** | Managed the household | Resource monitoring (VRAM, disk, memory headroom) |
| **Trinoda Necessitas** | Three universal obligations | Core invariants that are always checked regardless of trust level |

**Corvée Loop cadence:**
- Every 60s: Health Rounds (Auxilium)
- Every 5m: Kanban Sweep (Consilium)
- Every 15m: Config Drift Detection (Bailiff)
- Every 1h: Resource Headroom Check (Steward)
- Every 24h: Backup Verification, Corpus Freshness, Cert Audit
- On trigger: Incident Response (Auxilium), Runbook Execution

**Health severity by % of services reporting failure:**

| % Reporting Failure | Severity | Zhen Response |
|---------------------|----------|---------------|
| 0% - 12.49% | OK | Log only |
| 12.50% - 37.49% | WARN | Log + kanban advisory |
| 37.50% - 62.49% | ERROR | Log + kanban alert + check runbook |
| 62.50% - 87.49% | CRITICAL | Execute runbook if Level 2+, else escalate |
| 87.50% - 100% | PANIC | Escalate immediately, all channels |

### Trinoda Necessitas — Core Invariants

Three things Zhen checks at every trust level, always, no exceptions:

1. **The Well is alive.** If PostgreSQL is unreachable, Zhen enters read-only mode (Level 0). No actions without audit trail.
2. **Inference is available.** If llama-server is down, Zhen degrades to retrieval-only (search works, generation doesn't).
3. **Filesystem sandbox is intact.** Before any file operation, re-validate that the sandbox boundaries haven't been tampered with.

### Kanban as Control Surface

```
BACKLOG → TODO → IN-PROGRESS → REVIEW → DONE
```

**Rules:**
- Zhen can create tasks (backlog or todo)
- Zhen can move tasks to `in-progress` if assigned to `zhen`
- Zhen moves to `review` when work is done — **never directly to `done`**
- Only humans move from `review` → `done` (approval) or `review` → `backlog` (denial)
- Denied tasks get `status: 'backlog'` with a comment explaining the denial
- Zhen reads denials and adjusts approach (feedback loop → RAFT training data)

## Consequences

### Positive
- Full auditability of all agent actions via database-first design
- Revert capability for any action via before-state snapshots
- Graduated trust model prevents runaway automation
- Kanban provides human oversight without blocking workflow
- Feudal duty model makes proactive monitoring systematic

### Negative
- Database availability is a hard dependency (Trinoda Necessitas)
- Two-phase write (intent → execute → record) adds latency per action
- Sandbox restrictions may require workarounds for legitimate operations
- Runbook authoring adds maintenance overhead

## Open Questions

- [ ] Additional desired features and workflows (Stevie to provide)
- [ ] Config template library — specific formats and services needed
- [ ] Runbook authoring format — YAML? JSON? Markdown with structured steps?
- [ ] Notification channels beyond kanban (Wotan topics? email? webhook?)
- [ ] Multi-step approval granularity — per-action or per-workflow?
- [ ] RAFT training integration — action logs and kanban feedback as training data?
- [ ] Rate limiting — max corvée actions per cycle?
- [ ] Concurrent sessions — multiple Zhen instances sharing The Well?
- [ ] Escalation path — what happens when Zhen can't resolve and no human is watching?

## Implementation Phases

**Phase 1: Schema + Action Framework**
- Migration `009_zhen_actions.sql` — create `zhen_actions`, `zhen_action_snapshots`, grants
- Python `ActionManager` class — plan/execute/snapshot/record pattern
- Unit tests for revert flow

**Phase 2: Level 1 (Read Operations + Corvée)**
- MCP server scaffold (Python `mcp` SDK)
- `kanban_list`, `service_health`, `file_read`, `action_history` tools
- Corvée loop: health rounds (60s), kanban sweep (5m)

**Phase 3: Level 2 (Write Operations + Bailiff/Reeve)**
- `file_write`, `file_patch` with sandbox enforcement
- `kanban_create`, `kanban_update`, `kanban_move`
- `config_generate`, `config_validate`
- Config drift detection (Bailiff, 15m cadence)
- Revert endpoint

**Phase 4: Runbooks + Integration**
- Runbook schema and loader
- Runbook executor with kanban approval gates
- Connect to Claude Code as MCP server
- RAFT training on action logs + kanban feedback
- Web UI for action history, revert, duty status

## References

- The Well schema: `db/migrations/003_app_schema.sql`, `004_ops_schema.sql`
- Audit events: hash-chained append-only log (already built)
- Percentage-based health consensus: `docs/SERVICE_BREAKOUT_STRATEGY.md`
- MCP Python SDK: `pip install mcp`
- ADR-016: PostgreSQL — The Well
- ADR-017: Context window optimization
- ADR-018: RAFT training battle plan

---

- [[ADR Index|ADR-Index]]
- **Source:** [docs/adr/ADR-019-zhen-champion-agent.md](../docs/adr/ADR-019-zhen-champion-agent.md)
