# ADR-014: IPv6 Fragment Header Processing (Deferred)

**Status:** Accepted
**Date:** 2026-02-20

## Context

RFC 8200 §4.5 defines Fragment Header processing for IPv6 packets that exceed the Maximum Transmission Unit (MTU) of the path. IPv6 **requires** routers to drop packets that exceed the MTU and return an ICMPv6 "Packet Too Big" message. However, **senders can choose to fragment packets themselves** before sending them. The Fragment Header (nh=44) is used to communicate this fragmentation state.

**RFC 8200 Fragment Header format:**
- Next Header (1 byte)
- Hdr Ext Len (1 byte)
- Fragment Offset (13 bits)
- Reserved (2 bits)
- More Fragments flag (1 bit)
- Identification (4 bytes)

**Current Shield XDP behavior:**
Shield's `strip_extension_headers()` identifies nh=44 and skips over the header. However, **the kernel does not automatically reassemble IPv6 fragments at XDP ingress**. Instead:

1. Fragmented packets arrive as separate packets (one per fragment).
2. The kernel's IP reassembly layer (in the network stack, not in XDP) would normally combine them.
3. **XDP hooks run BEFORE kernel reassembly**, so XDP code sees only individual fragments.

In practice, Shield currently **drops fragmented packets** because fragment reassembly happens at a later kernel layer.

There is also a **DoS risk**: an attacker can send millions of fragment headers to exhaust kernel reassembly buffers, causing memory pressure or packet loss for legitimate traffic.

## Decision

**DEFER full IPv6 fragmentation support. Maintain current drop-on-fragment behavior.** Instead of buffering and reassembling fragments, we recommend that **all services use PMTUD (Path MTU Discovery, RFC 8201)** to avoid fragmentation entirely.

**Rationale:**

1. **In-kernel reassembly is expensive**: Buffering fragments uses kernel memory, creates state management overhead, and opens a vector for DoS (reassembly buffer exhaustion, "Frag-O-Matic" attacks).

2. **XDP cannot handle fragmentation safely**: XDP would need to maintain a fragment reassembly buffer in a BPF map, hash fragments by (src, dst, identification) tuple, allocate temporary storage for partial packets, and implement a timeout and cleanup mechanism. This is **O(fragments) per packet** and introduces memory pressure at the data plane.

3. **Modern services use PMTUD**: Properly configured services discover the path MTU at connection setup (RFC 8201), send packets within MTU bounds, and receive ICMPv6 "Packet Too Big" messages if they ever exceed MTU.

4. **Unheaded's MTU is sufficient**: RFC 8200 mandates a **minimum IPv6 MTU of 1280 bytes**. Monad's 24-byte HBH header leaves **1256 bytes for payload** — more than enough for typical HTTP, DNS, and gRPC traffic.

5. **Fragmentation = misalignment with modern practice**: IPv6 was designed on the assumption that fragmentation would be rare. TCP-over-IPv6 in production networks shows <0.1% fragmented packets. Datacenter traffic (which Unheaded targets) is even lower because MTU is standardized at 1500+ bytes (or 9000 with jumbo frames).

6. **DoS protection**: Dropping fragmented packets at ingress prevents fragment-based attacks (buffer exhaustion, off-path attacks, etc.) from reaching the Kingdom.

## Consequences

**Positive:**

- **No state management overhead**: Fragmented packets are dropped, no reassembly buffer needed.
- **No memory exhaustion risk**: DoS attacks via fragment bombardment are mitigated (we drop fragments).
- **Simpler eBPF code**: No reassembly logic, no timeout handling, no state cleanup.
- **Production-aligned**: Aligns with real-world datacenter practices where fragmentation is avoided.
- **Clear operational semantics**: "Fragments are unsupported" is easier to document and debug than "fragments are reassembled with timeout T".

**Negative:**

- **Fragmented packets are dropped**: Services that send fragmented packets (misconfigured MTU, missing PMTUD) will experience packet loss.
- **No diagnostic path**: Unlike ICMP-based MTU discovery, dropped fragments leave no error signal to the sender (the fragment is silently dropped, not rejected with an error message).
- **Incompatible with legacy applications**: Old applications that deliberately send large packets without PMTUD will fail when deployed in the Kingdom.

**Mitigation:**

- **Documentation**: Operational guides must state: _"All services MUST use PMTUD (RFC 8201). Fragmented IPv6 packets are dropped at ingress."_
- **Validation**: Pre-production testing MUST include MTU verification (e.g., `tracepath6` to discover MTU, `ping6 -s` to test specific sizes).
- **Monitoring**: Track the `STAT_EXT_STRIPPED` counter; if it grows unexpectedly, investigate MTU misconfiguration.

## PMTUD Configuration Checklist

When deploying services in the Kingdom, ensure:

- [ ] **TCP MSS Clamping**: TC ingress/egress clamps MSS to 1220 bytes (assuming 1280 MTU, 40-byte IPv6, 20-byte TCP).
- [ ] **UDP payload limit**: Application layer enforces max UDP datagram size ≤ 1256 bytes.
- [ ] **gRPC streaming**: HTTP/2 frame size negotiation defaults to 16KB, which WILL fragment. Explicitly configure frame size limits.
- [ ] **DNS over IPv6**: Ensure DNS response size fits within 1280 bytes (UDP) or use TCP fallback (RFC 6891 EDNS0).
- [ ] **Monitoring**: Log all ICMPv6 "Packet Too Big" messages (ICMP type 2, code 0) and alert if they appear frequently.

## References

- **RFC 8200**: IPv6 Specification, §4.5 (Fragment Header)
- **RFC 8201**: Path MTU Discovery for IPv6
- **RFC 2460**: IPv6 Specification (historical, defines Fragment Header)
- **Security**: "Frag-O-Matic" attacks documented in Linux kernel security advisories
- **BPF limitations**: RFC 9669 §2.2 (BPF verifier constraints on memory allocation and loops)
- **Protocol spec**: draft-bellis-unheaded-protocol-foundation-04 §5 (Shield boundary enforcement)
- **ADR-003**: eBPF in Rust with Aya Framework
- **ADR-012**: BPF Verifier Risk Mitigation

---

- [[ADR Index|ADR-Index]]
- **Source:** [docs/adr/ADR-014-ipv6-fragmentation-support.md](../docs/adr/ADR-014-ipv6-fragmentation-support.md)
