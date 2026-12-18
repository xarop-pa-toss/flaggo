---
type: build-containerization
title: Containerization
description: How Flaggo is packaged into container images and run as a multi-service stack with Docker Compose.
tags: [docker, containerization, compose, distroless]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-e201e686a785f09b6d899f0b
    resource: repo://compose.yaml
  - id: openwiki-source-617551d27beb40063c3c4624
    resource: repo://Dockerfile.backend
  - id: openwiki-source-96c6a14d9629409d26255bf2
    resource: repo://Dockerfile.client
  - id: openwiki-source-cd191afb9f44a1a29c78d716
    resource: repo://Dockerfile.web
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Containerization

## Responsibility

Package each of the three Flaggo binaries into minimal, secure container images using multi-stage builds and distroless runtime images, and orchestrate them alongside a persistent PostgreSQL database using Docker Compose on a private bridge network.

## Dockerfiles and Multi-Stage Builds

All three binaries (`cmd/flaggo` via `Dockerfile.backend`, `cmd/flaggo-web` via `Dockerfile.web`, and `examples/client` via `Dockerfile.client`) employ a standardized two-stage build pattern to optimize image size and security:

1. **Build Stage** (`golang:1.27.2-alpine`):
   - Sets working directory to `/src`, copies `go.mod` and `go.sum`, and runs `go mod download` to maximize Go module download layer caching.
   - Copies remaining source code and compiles with static linking: `CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/binary ./...`.
2. **Runtime Stage** (`gcr.io/distroless/static-debian12:nonroot`):
   - Copies the compiled static binary from the builder stage.
   - Executes as non-root user `65532:65532` (UID/GID `nonroot`) to enforce least-privilege security.
   - Exposes port `8080` where applicable (`backend` and `frontend`) and sets `ENTRYPOINT ["/binary"]`.

### Service Port and Network Topology

- **`Dockerfile.backend`**: Compiles `cmd/flaggo`. Exposes port `8080` on the internal container network. Communicates with PostgreSQL and accepts control plane or gateway traffic.
- **`Dockerfile.web`**: Compiles `cmd/flaggo-web`. Exposes port `8080` internally and serves as the frontend/gateway proxy.
- **`Dockerfile.client`**: Compiles `examples/client`. Outbound-only data plane consumer polling the backend API; exposes no ports.

## `.dockerignore`

The root `.dockerignore` file prevents unrelated files from entering the Docker build context:
- **Version Control & Temp**: `.git`, `.gitignore`, `/tmp`, `/bin`, `/dist`, binaries, and test outputs.
- **Secrets & Local Config**: `.env`, `.env.*`, TLS keys, and `.pem` files.
- **Documentation & IDE**: Markdown files (`*.md`), `.vscode`, `.idea`, and macOS `.DS_Store`.
- **Container Artifacts**: `Dockerfile*` and `compose*.yaml` to avoid recursive inclusion.

This ensures clean layer caching and prevents accidental secret leakage into container images.

## Docker Compose Orchestration

`compose.yaml` defines a four-service application stack running on a shared private Docker network:

```mermaid
graph TD
    subgraph Host Machine
        Browser["Browser / Client (Port 8080)"]
    end

    subgraph Docker Bridge Network
        Frontend["frontend (Port 8080)"]
        Backend["backend (Port 8080)"]
        Client["client (Data Plane)"]
        Postgres["postgres (Port 5432)"]
    end

    Browser -->|HTTP Port 8080| Frontend
    Frontend -->|HTTP / Reverse Proxy| Backend
    Client -->|HTTP Polling| Backend
    Backend -->|Postgres Wire Protocol| Postgres
    Postgres -.->|Healthcheck pg_isready| Backend
```

### Services

1. **`postgres`**:
   - Image: `postgres:16-alpine`.
   - Environment: Configured with `POSTGRES_USER=admin`, `POSTGRES_PASSWORD=totallysecurepassword`, and `POSTGRES_DB=flaggo`.
   - Healthcheck: Periodically runs `pg_isready -U admin -d flaggo` to guarantee database readiness before dependent services start.
2. **`backend`**:
   - Build Context: Root directory using `Dockerfile.backend`.
   - Environment: `STORE=postgres`, `DATABASE_URL=postgres://admin:totallysecurepassword@postgres:5432/flaggo?sslmode=disable`, `PORT=8080`.
   - Dependencies: Waits for `postgres`.
3. **`frontend`**:
   - Build Context: Root directory using `Dockerfile.web`.
   - Environment: `PORT=8080`, `BACKEND_URL=http://backend:8080`.
   - Ports: Maps host port `8080` to container port `8080` (`"8080:8080"`). This is the **only** service with a host-published port.
   - Dependencies: Waits for `postgres`.
4. **`client`**:
   - Build Context: Root directory using `Dockerfile.client`.
   - Environment: `CONTROL_PLANE_URL=http://backend:8080`.
   - Dependencies: Waits for `backend`.

## Build and Operational Commands

### Local Container Build and Stack Startup

To build backend images and launch the complete stack in detached mode:

```sh
docker build -f Dockerfile.backend -t flaggo-backend:local .
docker compose up -d
```

### Stack Verification

The repository includes `test_stack.sh`, which verifies the running container stack against `http://127.0.0.1:8080`:
1. Checks the health endpoint (`/healthz`).
2. Creates a test feature flag (`dark-mode`).
3. Lists active feature flags and retrieves flag details.
4. Triggers an instant kill-switch and verifies the updated state.
5. Cleans up by deleting the test flag.

## Related

- [Architecture Overview](../architecture/overview.md)
- [CI Pipeline](../build/ci-pipeline.md)
