# Transport Cascade — "The King's Road"

All Unheaded services use gRPC as the primary transport, with HTTP as fallback.

## Priority Order

1. **Wotan gRPC** (port 18001) — persistent bi-directional streaming
2. **HTTP/3** (QUIC) — zero RTT, multiplexed
3. **HTTP/2** (TLS 1.3) — multiplexed
4. **HTTP/1.1** (TLS 1.3) — keepalive

## Health Monitoring

Every service exposes BOTH:
- `GET /health` — HTTP health check (200 OK = healthy)
- `grpc.health.v1.Health/Check` — gRPC health check (SERVING = healthy)

If gRPC fails but HTTP works → service is DEGRADED.
If both fail → service is DOWN.

## Configuration

```
--transport=grpc    # Default: use gRPC
--transport=http    # Force HTTP only
--transport=auto    # Try gRPC, fallback to HTTP
```

## Related

- [[Port-Registry]] — Port allocation
- [[Service-Wotan]] — Wotan message bus
- [[Architecture]] — System architecture
