# Internet-Drafts Index

IETF Experimental track specifications for the Unheaded Protocol suite. All 6 drafts submitted to the IETF datatracker on March 19, 2026 as Independent Submissions.

## Current Drafts

| Draft | Version | Subject | Category |
|-------|---------|---------|----------|
| draft-bellis-unheaded-protocol-foundation | -06 | Monad wire format (20-byte register file, 12 IANA registries) | Core |
| draft-bellis-unheaded-sophia-dictionary | -03 | Sophia BPF map dictionaries (exponent encoding, QPACK compression) | Core |
| draft-bellis-unheaded-wotan-memory | -03 | Wotan distributed memory model (ring buffer + event bus + protocol RAM) | Core |
| draft-bellis-unheaded-mbc-isa | -00 | MBC instruction set architecture (48 opcodes, 16-register, 32-bit words) | UPC |
| draft-bellis-unheaded-shim | -00 | Shim execution pipeline (MBC-to-eBPF translation, tick packets, Dream Ladder) | UPC |
| draft-bellis-unheaded-pqc-authentication | -00 | Post-quantum authentication (SLH-DSA, ML-DSA, FN-DSA, ML-KEM, HQC) | Security |

## Specification Dependency Graph

```
protocol-foundation-06 (Monad)
├── sophia-dictionary-03 (Sophia)
├── wotan-memory-03 (Wotan)
├── mbc-isa-00 (MBC ISA) ──► shim-00 (Shim Pipeline)
└── pqc-authentication-00 (PQC Auth)
    ├── references sophia-03
    └── references wotan-03
```

## Build

```bash
cd ietf-submission/
make all       # build txt + html for all 6
make validate  # check warnings/errors only
make clean     # remove artifacts
```

## Review & Analysis

- [[Architect Review|Architect-Review]] — Architecture review of protocol specs
- [[Micromanager QA|Micromanager-QA-Review]] — QA review
- [[RFC Technical Review|RFC-Technical-Review]] — RFC Editor compliance review
- [[BlackMage HTTP/3 Analysis|BlackMage-HTTP3-Analysis]] — Security analysis of RFC 9114

---

> **Source:** [docs/protocol/](../docs/protocol/) and [ietf-submission/](../ietf-submission/)
