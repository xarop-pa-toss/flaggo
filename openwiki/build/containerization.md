---
type: concept
title: Containerization
description: Container build instructions using multi-stage distroless Dockerfiles and multi-service Docker Compose orchestration for Flaggo.
tags: [docker, containerization, compose, distroless, build]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-e201e686a785f09b6d899f0b
    resource: repo://compose.yaml
  - id: openwiki-source-617551d27beb40063c3c4624
    resource: repo://Dockerfile.backend
  - id: openwiki-source-96c6a14d9629409d26255bf2
    resource: repo://Dockerfile.client
  - id: openwiki-source-cd191afb9f44a1a29c78d716
    resource: repo://Dockerfile.web
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Containerization

## Overview

Flaggo packages its core Go binaries into minimal, secure container images using multi-stage builds and `gcr.io/distroless/static-debian12` runtime base images. The complete system is orchestrated locally or in staging environments via Docker Compose (`compose.yaml`), linking a PostgreSQL database, the backend API control plane, the frontend web application gateway, and a simulated client workload on a shared internal network.

## Dockerfiles & Multi-Stage Build Architecture

<!-- openwiki: broken internal link [../Dockerfile.backend] file "../Dockerfile.backend" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../Dockerfile.client] file "../Dockerfile.client" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../Dockerfile.web] file "../Dockerfile.web" does not exist. Fix the href or restore the target, then delete this comment. -->
All three component Dockerfiles—[Dockerfile.backend](../Dockerfile.backend), [Dockerfile.client](../Dockerfile.client), and [Dockerfile.web](../Dockerfile.web)—follow a consistent two-stage build pattern designed for minimal image size, zero shell overhead, and strict non-root security enforcement:

1. **Build Stage (`golang:1.27.2-alpine`)**:
   - Sets the working directory to `/src`.
   - Copies `go.mod` and `go.sum` and runs `go mod download` to leverage Docker layer caching for dependency retrieval.
   - Copies the full repository source (`COPY . .`).
   - Compiles a statically linked Go binary with `CGO_ENABLED=0 GOOS=linux`, stripping debug symbols (`-ldflags="-s -w"`), and outputs it to `/app/binary`.
2. **Runtime Stage (`gcr.io/distroless/static-debian12:nonroot`)**:
   - Copies the compiled binary from the builder stage to `/binary`.
   - Runs as non-root user `65532:65532`.
   - Defines the entrypoint (`ENTRYPOINT ["/binary"]`).

### Component-Specific Build Targets

| Component | Dockerfile | Main Package Path (`cmd`/`examples`) | Port Exposed | Description |
| :--- | :--- | :--- | :--- | :--- |
<!-- openwiki: broken internal link [../Dockerfile.backend] file "../Dockerfile.backend" does not exist. Fix the href or restore the target, then delete this comment. -->
| **Backend API** | [Dockerfile.backend](../Dockerfile.backend) | `./cmd/flaggo` | `8080` | Control plane API server managing flag state and persistence. |
<!-- openwiki: broken internal link [../Dockerfile.web] file "../Dockerfile.web" does not exist. Fix the href or restore the target, then delete this comment. -->
| **Frontend Web** | [Dockerfile.web](../Dockerfile.web) | `./cmd/flaggo-web` | `8080` | Web application and gateway routing UI and client requests. |
<!-- openwiki: broken internal link [../Dockerfile.client] file "../Dockerfile.client" does not exist. Fix the href or restore the target, then delete this comment. -->
| **Client Workload** | [Dockerfile.client](../Dockerfile.client) | `./examples/client` | None (outbound only) | Simulated client binary evaluating feature flags against the control plane. |

## Build Context & `.dockerignore`

<!-- openwiki: broken internal link [../.dockerignore] file "../.dockerignore" does not exist. Fix the href or restore the target, then delete this comment. -->
The root [/.dockerignore](../.dockerignore) excludes version control metadata (`.git`), build outputs (`/bin`, `/dist`, `/tmp`), sensitive files (`.env`, keys), documentation (`*.md`), IDE configuration, and container definition files (`Dockerfile*`, `compose*.yaml`). This keeps the build context small, prevents accidental secret leaks into container layers, and optimizes build cache invalidation.

## Docker Compose Orchestration

<!-- openwiki: broken internal link [../compose.yaml] file "../compose.yaml" does not exist. Fix the href or restore the target, then delete this comment. -->
The [compose.yaml](../compose.yaml) orchestration configuration defines four interconnected services running on a shared internal Docker network:

```mermaid
graph TD
    subgraph Docker Compose Network
        postgres["postgres:16-alpine\n(PostgreSQL Store)"]
        backend["backend\n(Flaggo API Control Plane\nPort 8080)"]
        frontend["frontend\n(Flaggo Web Gateway\nPort 8080 : Host 8080)"]
        client["client\n(Simulated Client Workload)"]
    end

    host["Host Machine\n(Port 8080)"] -->|HTTP / Browser| frontend
    frontend -->|HTTP| backend
    backend -->|PostgreSQL Wire Protocol| postgres
    client -->|HTTP Control Plane API| backend
    backend -.->|Depends on| postgres
    frontend -.->|Depends on| postgres
    client -.->|Depends on| backend
```

### Services Breakdown

1. **`postgres`**:
   - Image: `postgres:16-alpine`
   - Environment: Configured with `POSTGRES_USER=admin`, `POSTGRES_PASSWORD=totallysecurepassword`, and `POSTGRES_DB=flaggo`.
   - Healthcheck: Uses `pg_isready` with a 2-second interval, 3-second timeout, and 5 retries to ensure readiness before dependent services start.
2. **`backend`**:
<!-- openwiki: broken internal link [../Dockerfile.backend] file "../Dockerfile.backend" does not exist. Fix the href or restore the target, then delete this comment. -->
   - Build: Uses [Dockerfile.backend](../Dockerfile.backend).
   - Environment: `STORE=postgres`, `DATABASE_URL=postgres://admin:totallysecurepassword@postgres:5432/flaggo?sslmode=disable`, `PORT="8080"`.
   - Dependencies: `depends_on: - postgres`.
3. **`frontend`**:
<!-- openwiki: broken internal link [../Dockerfile.web] file "../Dockerfile.web" does not exist. Fix the href or restore the target, then delete this comment. -->
   - Build: Uses [Dockerfile.web](../Dockerfile.web).
   - Environment: `PORT="8080"`, `BACKEND_URL=http://backend:8080`.
   - Ports: Maps host port `8080` to container port `8080` (`8080:8080`). This is the **only** service that exposes a port to the host machine; backend traffic remains isolated on the internal network.
   - Dependencies: `depends_on: - postgres`.
4. **`client`**:
<!-- openwiki: broken internal link [../Dockerfile.client] file "../Dockerfile.client" does not exist. Fix the href or restore the target, then delete this comment. -->
   - Build: Uses [Dockerfile.client](../Dockerfile.client).
   - Environment: `CONTROL_PLANE_URL=http://backend:8080`.
   - Dependencies: `depends_on: - backend`.

## Operational Commands

### Building Individual Images
```sh
docker build -f Dockerfile.backend -t flaggo-backend:local .
docker build -f Dockerfile.web -t flaggo-web:local .
docker build -f Dockerfile.client -t flaggo-client:local .
```

### Running the Stack via Docker Compose
```sh
# Start all services in the background
docker compose up -d

# View service logs
docker compose logs -f

# Stop and remove containers and networks
docker compose down
```

## Related Pages

- CI Pipeline: [ci-pipeline.md](ci-pipeline.md)
- Health and Readiness: [../operations/health-and-readiness.md](../operations/health-and-readiness.md)
- Architecture Overview: [../architecture/overview.md](../architecture/overview.md)
