# Quick Start

## Docker Compose (recommended)

```bash
git clone https://github.com/BTF-Kabir-2020/NebulaGrid.git
cd NebulaGrid
docker compose -f labs/docker-compose.lab.yml --profile full up -d --build
```

| Service | URL / port |
|---------|------------|
| Dashboard | http://localhost:5173 |
| Gateway API | http://localhost:8080 |
| Login | `admin` / `admin123` |

Profiles: `core` (gateway+dashboard), `infra` (Postgres/Redis/NATS), `agents` (simulators), `full` (everything).

On Windows, host ports **3000** and **4222** are often reserved; the lab compose maps dashboard → **5173** and NATS → **14222**.

## Manual

```bash
# Terminal 1
cd control-plane
cargo run -p nebula-gateway

# Terminal 2
cd dashboard
npm install
npm run dev
```

More detail: [docs/setup.md](https://github.com/BTF-Kabir-2020/NebulaGrid/blob/main/docs/setup.md)
