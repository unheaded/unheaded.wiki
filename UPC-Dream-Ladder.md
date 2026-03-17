# UPC Dream Ladder

The Unheaded Protocol Computer (UPC) is a virtual CPU that executes MBC (Monad Bytecode) instructions carried inside IPv6 Hop-by-Hop Options headers. The "Dream Ladder" is the progression from bare-metal eBPF instruction execution to a fully self-hosting computational substrate.

## Architecture

```
Layer 4 — Linux Port         (Linux userspace on UPC)
Layer 3 — Doom Proof          (Section 12 computational completeness)
Layer 2 — MBC ISA             (Monad Bytecode instruction set)
Layer 1 — eBPF Substrate      (XDP/TC programs, BPF maps)
Layer 0 — IPv6 Wire           (Hop-by-Hop Options, 20-byte Monad)
```

## MBC ISA

The Monad Bytecode Instruction Set Architecture provides:

- **5 general-purpose registers** (R0-R4) in the base 20-byte Monad
- **Extended register space** via Kingdom Mode (up to 48 bytes per packet)
- **Arithmetic, logic, branch, and I/O instructions** encoded in Sophia dictionaries
- **Per-hop execution** via eBPF programs at XDP and TC hook points

See [[MBC ISA Reference|MBC-ISA-Reference]] for the complete instruction set.

## Doom Proof (Section 12)

The Doom-over-IPv6 demonstration proves computational completeness of the UPC by running a modified Doom engine where:

- Game state is encoded in Monad registers
- Frame rendering is driven by packet processing
- Input is carried via protocol fields
- The eBPF substrate (`monad-cpu-ebpf`, `yaldabaoth-ebpf`) executes game logic per-hop

This constitutes a formal proof that the UPC is Turing-complete within the constraints of a Limited Domain network.

## Linux Port

The long-term goal of the Dream Ladder is running a minimal Linux userspace on the UPC:

- Boot sequence encoded as MBC instruction streams
- Memory management via BPF map allocation
- Process scheduling via Wotan ring buffer events
- I/O via protocol-native packet streams

## Infrastructure

- **23 eBPF programs** across the compute pipeline
- **53K LOC Rust** (30K in eBPF programs)
- **267K LOC Go** in production services
- **Bare metal:** WEST + EAST clusters online

---

*Last updated: March 17, 2026*
