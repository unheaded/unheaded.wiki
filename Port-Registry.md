# Port Registry — "The Doom Range" (16666-26666)

All Unheaded services use high ports in the Doom Range to avoid conflicts with common development tools (8080, 3000, 9090, etc.).

## Allocation Table

| Port | Service | Protocol | Tier |
|------|---------|----------|------|
| 16666 | doom-bridge | WebSocket | Infrastructure |
| 16667 | doom-go-injector | TCP | Infrastructure |
| 16670 | trace-collector | HTTP (health) | Infrastructure |
| 16671 | trace-collector | HTTP (metrics) | Infrastructure |
| 17000 | unheaded-daemon | HTTP | Control Plane |
| 17001 | unheaded-daemon | gRPC | Control Plane |
| 17010 | unheaded-cli | HTTP (server mode) | Control Plane |
| 18000 | wotan | HTTP (REST API) | Message Bus |
| 18001 | wotan | gRPC (streaming) | Message Bus |
| 19000 | timeguru | HTTP | Core Services |
| 19001 | architect | HTTP | Core Services |
| 19002 | captain | HTTP | Core Services |
| 19003 | micromanager | HTTP | Core Services |
| 19004 | monad | HTTP | Core Services |
| 19005 | sophia | HTTP | Core Services |
| 20000 | dashboard-backend | HTTP + WebSocket | Applications |
| 20001 | kanban-app | HTTP | Applications |
| 20002 | wiki-server | HTTP | Applications |
| 21000 | gateway | HTTP | Gateway |
| 21443 | gateway | HTTPS | Gateway |
| 22000 | cert-gen | HTTP | Utilities |
| 26000-26666 | customer apps | Various | Customer Tier |

## Why "The Doom Range"?

Port 16666 begins with 666 — the number that proved computational completeness when Doom ran inside eBPF over IPv6 packets. The range 16666-26666 provides 10,001 ports, enough for thousands of services. No conflicts with standard HTTP (80/443/8080), databases (3306/5432/6379), or common dev tools (3000/5000/8000).

## Configuration Override

Every service supports three levels of port configuration:

1. **Command-line flag:** `--port=19000`
2. **Environment variable:** `PORT=19000`
3. **Config file:** `/opt/unheaded/<service>/config.yaml`

Priority: CLI flag > env var > config file > compiled default.

## Related

- [[Architecture]] — System architecture overview
- [[Service-Discovery]] — How services find each other
- [[Transport-Cascade]] — gRPC-first communication policy
