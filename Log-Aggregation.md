# Log Aggregation — "The Chronicler's Well"

Centralized log collection via Wotan ring buffer with dashboard visibility.

## Architecture

```
Service → zerolog (JSON) → stdout + Wotan topic logs.<service>.<level>
                                     ↓
                           Wotan ring buffer (10K lines/service)
                                     ↓
                           Dashboard /api/v1/logs
                           WebSocket /ws/logs (live tail)
```

## Test Phase Storage

- In-memory ring buffer per service
- 10,000 lines retained per service per version
- Retained until service restart or buffer overflow

## Dashboard API

- `GET /api/v1/logs?service=timeguru&lines=100` — fetch logs
- `GET /api/v1/logs?service=all&level=error` — filter by level
- `ws://dashboard:20000/ws/logs` — live tail

## Dashboard UI Features

- Service selector dropdown
- Level filter (debug/info/warn/error/fatal)
- Full-text search
- Timestamp range filter
- Auto-scroll (tail -f mode)

## Future: Production Storage

Configurable per observability backend:
- ELK (Elasticsearch/Logstash/Kibana)
- Loki + Grafana
- Custom Wotan log aggregator
- Splunk, Graylog, Fluentd

## Related

- [[Observability-Backends]] — Backend options
- [[Service-Wotan]] — Wotan message bus
- [[Architecture]] — System architecture
