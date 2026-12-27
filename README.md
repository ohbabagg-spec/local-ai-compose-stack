# Local AI Compose Stack

[![Docker Compose](https://img.shields.io/badge/Docker-Compose%20Ready-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Self-Hosted](https://img.shields.io/badge/privacy-100%25%20local-success)](#included-stacks)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Ready-to-run **Docker Compose starter stacks** for self-hosting modern local AI, RAG vector databases, PostgreSQL + `pgvector`, and observability in one command.

---

## Included Stacks

| File | Services | Use Case |
| --- | --- | --- |
| `compose.ollama.yml` | Ollama + Open WebUI | Private ChatGPT-style local LLM workbench |
| `compose.rag.yml` | Postgres (`pgvector`) + Qdrant + Redis | Full vector DB & caching layer for RAG apps |
| `compose.monitoring.yml` | Prometheus + Grafana | Metrics & dashboard monitoring stack |
| `.env.example` | Default ports & credentials template | Safe starting configuration |

---

## Quickstart

```bash
cp .env.example .env

# Start local LLM + Web UI
docker compose -f compose.ollama.yml up -d

# Pull a lightweight model
docker exec -it ollama ollama pull llama3.2:3b

# Start RAG data layer (Postgres pgvector + Qdrant + Redis)
docker compose -f compose.rag.yml up -d
```

Open WebUI at `http://localhost:3000`, Qdrant dashboard at `http://localhost:6333/dashboard`, or Grafana at `http://localhost:3001`.

> **Security note:** Always change default passwords in `.env` and keep services bound to localhost (`127.0.0.1`) unless placed behind HTTPS + authentication.

## License

Released under the [MIT License](LICENSE).
