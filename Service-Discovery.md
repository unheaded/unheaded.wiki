# Service Discovery — "The Cartographer's Eye"

Unheaded uses a three-layer service discovery architecture. Since we own infrastructure top-to-bottom, we leverage conventions, port scanning, and Wotan registration.

## Layer 1: Convention-Based (Static)

Services install to `/opt/unheaded/<service-name>/` with a `config.yaml` declaring their port and capabilities.

## Layer 2: Port-Scan (Dynamic)

On container boot, scan `/opt/unheaded/*/config.yaml`, read declared ports, verify they're listening via TCP connect. Report results to Wotan topic `system.discovery.report`. Re-scan on SIGHUP.

## Layer 3: Wotan Registration (Active)

On startup, services publish to `system.discovery.register`:
```json
{
  "name": "timeguru",
  "port": 19000,
  "proto": ["grpc", "http"],
  "health": "/health",
  "ready": "/ready",
  "version": "0.1.0"
}
```

On shutdown: publish to `system.discovery.deregister`.

Wotan maintains the authoritative service registry. Fallback: static `/opt/unheaded/services.yaml`.

## Related

- [[Port-Registry]] — Port allocation table
- [[Architecture]] — System architecture
- [[Service-Wotan]] — Wotan message bus
