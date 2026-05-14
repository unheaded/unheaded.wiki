# Unheaded Wiki

**Unheaded** is a configuration management automation platform built around the Unheaded Protocol, a mapped data bus over IPv6 Hop-by-Hop Options with eBPF-powered observability providing control plane, service mesh, observability, and security baseline.

**Status:** Alpha Complete · Age 3 In Progress · 34 services · 23 eBPF programs · 6 Internet-Drafts (IETF Experimental) · [[Mímir's Law|Mimirs-Law]] PoC complete (2026-04-11) · **ASCEND-LINUX L5: `init: starting sh` prints from xv6 user mode on the UPC** (2026-05-14, [[Linux on UPC|Linux-on-UPC]])

---

## Getting Started

- [[Quick Start Guide|Quick-Start]] — Build, run, test in ~10 minutes
- [[Vision|Vision]] — What Unheaded is, who it's for, how it works
- [[The Meta Moment|The-Meta-Moment]] — Self-hosting as proof of concept

## Architecture

- [[Architecture Overview|Architecture]] — 6-layer architecture, design principles
- [[System Diagram|System-Diagram]] — Visual component overview
- [[Kingdom Architecture|Kingdom-Architecture]] — Component hierarchy and naming conventions
- [[Project Structure|Project-Structure]] — Repository layout and conventions
- [[Microservices|Microservices]] — Service catalog and responsibilities
- [Auth Framework](../pkg/auth/README.md) — Security hardening, token management, rate limiting

## The Protocol

**Status:** Wire format FROZEN at v0x01, 12 IANA registries (S67, Feb 28, 2026)

- [[Protocol Foundation|Protocol-Foundation]] — Monad 20-byte wire format (FROZEN)
- [[Protocol Technical Summary|Protocol-Technical-Summary]] — Quick technical reference
- [[Sophia Dictionaries|Sophia-Dictionaries]] — Exponent-encoded BPF maps
- [[Wotan Memory Model|Wotan-Memory-Model]] — Ring buffer + event bus + protocol RAM
- [[The First Packet|The-First-Packet]] — Protocol design origin and rationale
- [[MBC ISA Reference|MBC-ISA-Reference]] — Monad Bytecode instruction set
- [[Error Registry|Error-Registry]] — Protocol error codes

### Internet-Drafts

- [[draft-bellis-unheaded-protocol-foundation-06|Draft-Protocol-Foundation-06]] — Monad wire format
- [[draft-bellis-unheaded-sophia-dictionary-03|Draft-Sophia-Dictionary-03]] — Sophia BPF dictionaries
- [[draft-bellis-unheaded-wotan-memory-03|Draft-Wotan-Memory-03]] — Wotan memory model
- [[draft-bellis-unheaded-mbc-isa-00|Draft-MBC-ISA-00]] — MBC instruction set architecture
- [[draft-bellis-unheaded-shim-00|Draft-Shim-00]] — Shim execution pipeline
- [[draft-bellis-unheaded-pqc-authentication-00|Draft-PQC-Authentication-00]] — Post-quantum authentication

### RFC References

- [[IANA Guide|IANA-Guide]] — IANA considerations for Unheaded
- [[RFC Cross-Reference|RFC-Cross-Reference]] — Standards we build on
- [[Wire Format Patterns|Wire-Format-Patterns]] — Common wire format idioms

## Architecture Decision Records

- [[ADR-001|ADR-001-Gnostic-State-Management]] — Gnostic state management
- [[ADR-002|ADR-002-Kingdom-Naming-Convention]] — Kingdom naming convention
- [[ADR-003|ADR-003-eBPF-Rust-Aya-Framework]] — eBPF with Rust + Aya
- [[ADR-004|ADR-004-No-External-Deps-Policy]] — No external dependencies policy
- [[ADR-005|ADR-005-Wotan-Message-Backbone]] — Wotan as message backbone
- [[ADR-006|ADR-006-Vanilla-JS-Frontend]] — Vanilla JS frontend (no framework)
- [[ADR-007|ADR-007-Container-Hardening-Strategy]] — Container hardening strategy
- [[ADR-008|ADR-008-Security-Hardening-Baseline]] — Security hardening baseline
- [[ADR-009|ADR-009-Parish-Boundaries]] — Parish boundaries
- [[ADR-010|ADR-010-Sealed-Cask-Deployment]] — Sealed cask deployment
- [[ADR-011|ADR-011-Storage-Layer-Planning]] — Storage layer planning
- [[ADR-012|ADR-012-BPF-Verifier-Risk-Mitigation]] — BPF verifier risk mitigation
- [[ADR-013|ADR-013-Routing-Header-Support]] — Routing header support
- [[ADR-014|ADR-014-IPv6-Fragmentation-Support]] — IPv6 fragmentation support
- [[ADR-015|ADR-015-Go-Fiber-HTTP-Layer]] — Go Fiber HTTP layer
- [[ADR-016|ADR-016-Postgres-The-Well]] — PostgreSQL multi-DB architecture
- [[ADR-017|ADR-017-Zhen-Hybrid-Inference]] — Zhen hybrid inference strategy
- [[ADR-018|ADR-018-Zhen-RAFT-Training]] — Zhen RAFT training battle plan
- [[ADR-019|ADR-019-Zhen-Champion-Agent]] — Zhen champion agent design

## Security & Legal

- [[Security Overview|Security]] — Security policy and reporting
- [[Security Audit|Security-Audit]] — Full audit findings
- [[Security TODOs|Security-TODOs]] — Current security work items
- [[LICH Fuzzing Campaigns|LICH-Campaigns]] — Automated adversary testing
- [[Dark Grimoire|Dark-Grimoire]] — Attack surface taxonomy and offensive security notes
- [License](../docs/legal/LICENSE-MIT.md) — Project license
- [IP Inventory](../docs/legal/IP-INVENTORY.md) — Intellectual property and legal components
- [IANA Registration](../docs/legal/IANA-REGISTRATION.md) — IANA type allocation strategy
- [Contributor Guide](../CONTRIBUTOR-GUIDE.md) — Contributing to Unheaded
- [ADR-69420 (Sleipnir + Yggdrasil)](../docs/adr/ADR-69420-kingdom-bgp-and-unheaded-os.md) — Pipe-dream OS + BGP vision

## Services

- [[Wotan|Service-Wotan]] — Message bus / ring buffer / protocol RAM
- [[Timeguru|Service-Timeguru]] — Timeline tracking
- [[Captain|Service-Captain]] — Strategy and vision
- [[Architect|Service-Architect]] — Infrastructure design
- [[Micromanager|Service-Micromanager]] — Execution and QA
- [[Dashboard Backend|Service-Dashboard-Backend]] — Metrics + WebSocket
- [[Kanban App|Service-Kanban-App]] — The Meta Moment app

## S36 Four Pillars

- [[Port Registry|Port-Registry]] — The Doom Range (16666-26666) port allocation
- [[Transport Cascade|Transport-Cascade]] — gRPC-first transport with HTTP fallback
- [[Log Aggregation|Log-Aggregation]] — The Chronicler's Well: centralized structured logging
- [[Service Discovery|Service-Discovery]] — The Cartographer's Eye: four-layer resolution

## Mímir's Law Spike (ADR-043, S77)

UPC-controlled OS baseline delivery, drift detection, alerts-only self-healing.
Two-plane architecture: Wotan steady-state + Gjallarhorn discrete UPC triggers.
Real-metal validation on EAST 2026-04-11.

- [[Mímir's Law Overview|Mimirs-Law]] — All 13 phases COMPLETE, naming, hard conditions, real-metal validation
- [[Wotan Topic Signing|Wotan-Topic-Signing]] — ML-DSA-65 enforcement on `config.*` (prerequisite)
- [[Wave 10C Backprop|Wave-10C-Backprop]] — 3 backprop bugs fixed, 32-layer descent proof
- [[So The Game Goes On|So-The-Game-Goes-On]] — The chapter that named the rhythm section

## Recent Sessions & Waves

### Wave 1 (S51): Security Hardening
- **pkg/auth/** — 3,093 LOC, 64 tests
- **Security baseline** — MaxHeaderBytes, rate limiter hardening, token management
- See: [ADR-008 Security Hardening Baseline](../docs/adr/ADR-008-security-hardening-baseline.md)

### Wave 2 (S52): Legal & Compliance
- **SPDX headers** — 838 .go files with proper license attribution
- **THIRD_PARTY.md** — Dependency and attribution tracking
- **IANA-REGISTRATION.md** — Type allocation and RFC strategy
- **CONTRIBUTOR-GUIDE.md** — Community contribution guidelines
- See: [docs/legal/](../docs/legal/)

### Wave 3 (S59): Dashboard Polish
- **design-system.css** — 76 design tokens
- **demo-data.js** — 9 data generators
- **Kanban review actions** — Interactive UI improvements
- See: [[Service-Dashboard-Backend]]

### Wave 4-B (S60): IPv6 Metrics
- **UNHEADED_METRIC_V1** — Type 0x2A protocol definition
- **IPv6 HbH extension** — 52-byte metric header, 103-byte practical limit
- **Alpha demo script** — 5-minute technical walkthrough
- See: [Alpha Demo Script](../docs/demo/ALPHA_DEMO_SCRIPT.md)

## Infrastructure

- [[Load Balancers|Load-Balancers]] — HAProxy edge/internal + Nginx per-app sidecars. Docker, bare metal, LXD, containerd, NixOS
- [[Containers|Containers]] — Immutable container definitions. LXD, containerd, NixOS, Docker
- [[IaC Backends|IaC-Backends]] — Interchangeable config management. Ansible, Terraform, Puppet, Kubernetes, Chef, Salt
- [[Observability Backends|Observability-Backends]] — Interchangeable logging/metrics/tracing. Prometheus, Grafana, ELK, Fluentd, Jaeger, Nagios + more
- [[eBPF Programs|eBPF-Programs]] — Rust/Aya + cilium/ebpf packet tracing (L2–L7)
- [[Fae Chamber Contracts|Fae-Chamber-Contracts]] — Service interface contracts
- [[Service Breakout Strategy|Service-Breakout-Strategy]] — Post-alpha repo separation

## Lore & Naming

- [[Lore Index|Lore-Index]] — All lore documents and naming conventions
- [[Naming Map|Naming-Map]] — Complete lore name → technical component reference
- [[Gnostic Architecture|Gnostic-Architecture]] — Gnostic cosmology → state management mapping
- [[Medieval Armory|Medieval-Armory]] — Armor pieces → infrastructure layers
- [[Norse Mythology|Norse-Mythology]] — Norse/Wagnerian names → protocol and messaging
- [[Sacred Hierarchy|Sacred-Hierarchy]] — Full component hierarchy
- [[Protocol Heritage|Protocol-Heritage]] — Lineage from ARINC 429 to Unheaded
- [[The Phylactery|Phylactery]] — Encrypted storage layer and state persistence
- [[Kingdom Mode Math|Kingdom-Mode-Math]] — Extended register space verification
- [[Doom over IPv6|Doom-over-IPv6]] — Computational completeness proof *(legacy stub — see [[Doom on UPC|Doom-on-UPC]])*

## The Protocol Computer (UPC)

The UPC is a virtual CPU implemented in the eBPF runtime. Monad packets are the clock; XDP is the dispatcher; BPF maps are ROM / RAM / page-tables / TTY / framebuffer.

- [[UPC Overview|UPC-Overview]] — substrate, BPF maps, MBC ISA summary, Boot Protocol v2, privilege model
- [[Unheaded Protocol|Unheaded-Protocol]] — Monad + Sophia + Wotan + MBC + Shim + PQC tied together
- [[Dream Ladder|UPC-Dream-Ladder]] — six-level ascent (L1→L6), per-level status + gate criteria
- [[Linux on UPC|Linux-on-UPC]] — ASCEND-LINUX, current frontier (Phase 0 → 1.6, 2026-05-14)
- [[Doom on UPC|Doom-on-UPC]] — L3 computational-completeness proof

## Research & Innovation

- [IPv6 Metric Capacity](../docs/research/IPV6_METRIC_CAPACITY.md) — Header space analysis, 52–6,124 byte ranges
- See: [docs/research/](../docs/research/)

## Skills

- [[Skills Index|Skills-Index]] — 16 AI agent specializations for development, ops, and docs

## Development

- [[Developer Guide|Developer-Guide]] — CLAUDE.md — standards, patterns, guidelines
- [Alpha Demo Script](../docs/demo/ALPHA_DEMO_SCRIPT.md) — 5-minute technical demonstration walkthrough
- [[Agent Operating Procedure|Agent-Operating-Procedure]] — AI agent workflow
- [[Rust Components|Rust-Components]] — Rust crate inventory

## Battle Plans & Timeline

- [[Timeline|Timeline]] — Project roadmap (references/timeline.md)
- [[Current Sprint Plan|Battle-Plan]] — Active sprint plan and deliverables
- [[Upcoming Tasks|Upcoming-Tasks]] — Task backlog and blockers

## Session History

See [[Session Index|Session-Index]] for the complete session handoff archive.

---

*Last updated: April 11, 2026*
