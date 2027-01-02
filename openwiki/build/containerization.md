---
type: build-containerization
title: Containerization
description: How Flaggo services are packaged into minimal distroless container images and orchestrated via Docker Compose.
tags: [docker, containerization, compose, distroless, deployment]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-715dace563ef484b6e8bd1e2
    resource: repo://.dockerignore
  - id: openwiki-source-e201e686a785f09b6d899f0b
    resource: repo://compose.yaml
  - id: openwiki-source-617551d27beb40063c3c4624
    resource: repo://Dockerfile.backend
  - id: openwiki-source-96c6a14d9629409d26255bf2
    resource: repo://Dockerfile.client
  - id: openwiki-source-cd191afb9f44a1a29c78d716
    resource: repo://Dockerfile.web
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Containerization

## Responsibility and Architectural Role

Containerization in Flaggo packages the application binaries and their orchestration environment into minimal, secure container images and a multi-container Docker Compose stack. This ensures reproducible builds, isolated network boundaries between backend control planes, frontend gateways, data-plane clients, and persistent storage.

```mermaid
graph TD
    User["Host Machine (Port 8080)"] -->|HTTP / Dashboard| Frontend["frontend (Dockerfile.web)<br/>Exposes 8080"]
    Frontend -->|Backend API / Internal| Backend["backend (Dockerfile.backend)<br/>Internal 8080"]
    Client["client (Dockerfile.client)<br/>Outbound Only"] -->|Control Plane / SDK| Backend
    Backend -->|Postgres Protocol| Postgres["postgres (postgres:16-alpine)<br/>Internal 5432"]
```

## Dockerfiles and Multi-Stage Builds

All three component Dockerfiles (`Dockerfile.backend`, `Dockerfile.web`, and `Dockerfile.client`) follow a consistent two-stage build pattern using Alpine Linux for compilation and Distroless for the production runtime [repo://Dockerfile.backend#L1-L16, repo://Dockerfile.web#L1-L16, repo://Dockerfile.client#L1-L15]:

1. **Build Stage (`golang:1.27.2-alpine`)**:
   - Sets working directory to `/src` [repo://Dockerfile.backend#L2-L3].
   - Copies `go.mod` and `go.sum` first and runs `go mod download` to optimize dependency layer caching [repo://Dockerfile.backend#L4-L6].
   - Copies remaining source code and compiles statically linked binaries with symbol and debug information stripped (`CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w"`) [repo://Dockerfile.backend#L7-L9].
2. **Runtime Stage (`gcr.io/distroless/static-debian12:nonroot`)**:
   - Copies the compiled binary from the builder stage [repo://Dockerfile.backend#L12-L13].
   - Runs as non-root user `65532:65532` to mitigate container breakout risks [repo://Dockerfile.backend#L14].
   - Exposes port `8080` (for backend and web components) and defines `ENTRYPOINT ["/binary"]` [repo://Dockerfile.backend#L15-L16].

### Component Entrypoints

- **Backend** (`Dockerfile.backend`): Compiles `./cmd/flaggo` to run the control-plane API service on internal port `8080` [repo://Dockerfile.backend#L9].
- **Web / Frontend** (`Dockerfile.web`): Compiles `./cmd/flaggo-web` to run the dashboard and gateway service on port `8080` [repo://Dockerfile.web#L9].
- **Client** (`Dockerfile.client`): Compiles `./examples/client` to run the data-plane simulation service as an outbound-only client [repo://Dockerfile.client#L9].

## Build Context Optimization (`.dockerignore`)

The root `.dockerignore` file prevents unnecessary files from entering the Docker build context [repo://.dockerignore#L1-L26]:
- **Version Control**: Excludes `.git` and `.gitignore` [repo://.dockerignore#L2-L4].
- **Build Artifacts**: Excludes local `/tmp`, `/bin`, `/dist`, binaries, and test outputs [repo://.dockerignore#L7-L12].
- **Secrets**: Excludes `.env` files, keys, and certificates [repo://.dockerignore#L15-L18].
- **Documentation & IDE**: Excludes Markdown documentation (`*.md`), VS Code, IntelliJ, and OS metadata (`.DS_Store`) [repo://.dockerignore#L21-L24].
- **Container Files**: Excludes `Dockerfile*` and `compose*.yaml` [repo://.dockerignore#L25-L26].

This keeps build contexts small and ensures that unrelated documentation or configuration edits do not invalidate Docker layer caches.

## Orchestration with Docker Compose

The `compose.yaml` configuration orchestrates four interdependent services on a shared private network [repo://compose.yaml#L1-L48]:

1. **`postgres`**:
   - Image: `postgres:16-alpine` [repo://compose.yaml#L4]
   - Configuration: Admin user, password, and `flaggo` database [repo://compose.yaml#L5-L9].
   - Healthcheck: Uses `pg_isready` with a 2-second interval, 3-second timeout, and 5 retries to verify readiness before dependent services initialize [repo://compose.yaml#L10-L15].
2. **`backend`**:
   - Build: Uses `Dockerfile.backend` [repo://compose.yaml#L18-L21].
   - Environment: Configures `STORE=postgres`, `DATABASE_URL`, and `PORT="8080"` [repo://compose.yaml#L22-L26].
   - Dependencies: Waits for `postgres` [repo://compose.yaml#L27-L28].
3. **`frontend`**:
   - Build: Uses `Dockerfile.web` [repo://compose.yaml#L31-L34].
   - Environment: Sets `PORT="8080"` and `BACKEND_URL=http://backend:8080` [repo://compose.yaml#L35-L38].
   - Ports: Publishes port `8080:8080` to the host machine [repo://compose.yaml#L39-L40]. **This is the only service that opens a host port**, keeping direct backend traffic securely isolated inside the private Docker network [repo://compose.yaml#L39].
   - Dependencies: Waits for `postgres` [repo://compose.yaml#L41-L42].
4. **`client`**:
   - Build: Uses `Dockerfile.client` [repo://compose.yaml#L45-L48].
   - Environment: Points `CONTROL_PLANE_URL` to `http://backend:8080` [repo://compose.yaml#L49-L51].
   - Dependencies: Waits for `backend` [repo://compose.yaml#L52-L53].

## Related Pages

- [CI Pipeline](../build/ci-pipeline.md)
- [Health and Readiness](../operations/health-and-readiness.md)
