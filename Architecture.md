# Architecture

## High level

```
Dashboard (React/Vite)
        │ HTTP + JWT
        ▼
Gateway (Rust Axum :8080)
   Auth · RBAC · REST · WebSocket
        │
   ┌────┼────┐
   ▼    ▼    ▼
Agents  Infra  Domain crates
        (PG/Redis/NATS optional)
```

## Components

| Component | Location | Notes |
|-----------|----------|-------|
| API Gateway | `control-plane/gateway` | Primary runtime binary |
| Dashboard | `dashboard` | React 18 + TypeScript + Tailwind |
| Host agent | `agent` | Metrics collectors → gateway |
| Domain services | `control-plane/*-service` | Scaffolded services (node, docker, vm, k8s, storage, …) |
| Labs stack | `labs/` | Compose profiles + Python simulators |
| Deployment | `deployment/` | Dockerfiles, Helm, Terraform |
| Protos | `proto/` | Agent gRPC definitions |

## Runtime notes

- The gateway exposes a full management API with seeded in-memory state for fast local/demo use.
- Compose can start Postgres, Redis, and NATS under `--profile infra|full` for future persistence wiring.
- Put TLS and a reverse proxy (nginx/Caddy) in front when exposing a public IP or domain.

See also [docs/architecture.md](https://github.com/BTF-Kabir-2020/NebulaGrid/blob/main/docs/architecture.md).
