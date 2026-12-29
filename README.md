# TaskFlow API

A lightweight REST API for managing tasks, built in Rust with **Axum**, **SQLx**, and **PostgreSQL**.

## Tech Stack

- **Web framework:** Axum 0.8 + Tokio
- **Database:** PostgreSQL 16 via SQLx (compile-time/async queries + migrations)
- **Serialization:** Serde / `serde_json`
- **Config:** `dotenvy`

## Getting Started

### Prerequisites

- Rust toolchain (edition 2024)
- Docker & Docker Compose (for local PostgreSQL)

### Setup

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Start PostgreSQL:
   ```bash
   docker compose up -d
   ```

3. Run the server (migrations are applied on startup):
   ```bash
   cargo run
   ```

## API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Health check |
| `GET` | `/tasks` | List all tasks ordered by ID |
| `POST` | `/tasks` | Create a new task (`{"title": "..."}`) |

## Project Structure

```text
├── compose.yaml
├── migrations/
│   └── 20261022164737_create_tasks.sql
└── src/
    ├── db.rs
    ├── main.rs
    ├── server.rs
    ├── models/
    └── routes/
```
