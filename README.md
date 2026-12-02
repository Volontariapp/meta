# Volontariapp

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)](https://neo4j.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)

The umbrella repository of the **Volontariapp** platform, which connects volunteers with organizations.

---

## Meta-Project Architecture

This umbrella repository brings together the distributed Volontariapp ecosystem.
Each microservice (API, workers, post-processors), the mobile application (`nativapp`), the shared libraries (`npm-packages`), the Protobuf registry (`proto-registry`) and the architecture documentation (`docs`) is an independent GitHub repository.

This keeps versioning and CI/CD pipelines decoupled, while the orchestration CLI of this repository gives one local developer experience. The list of repositories, local units and start profiles lives in [`repos.json`](repos.json).

> **Architecture documentation (C4 model)**:
> the technical documentation, the C4 model (System Context, Containers, Async Patterns, Infrastructure) and the flow guides live in the dedicated repository **[Volontariapp/docs](https://github.com/Volontariapp/docs)**. `setup` also clones it locally into `docs/`.

---

## Architecture Documentation (C4 Model)

The reference documentation follows the **C4** model, from the widest view to the most detailed:

| Document | Scope | Description |
| :--- | :--- | :--- |
| **[C1 - System Context](https://github.com/Volontariapp/docs/blob/main/architecture/C1-System-Context.md)** | Macro view | Actors (volunteers, organizations), system boundaries and third-party integrations. |
| **[C2 - Containers](https://github.com/Volontariapp/docs/blob/main/architecture/C2-Containers.md)** | Topology | NestJS microservices (gRPC), dedicated PostgreSQL databases, Neo4j, Redis and the API gateway. |
| **[C3 - Async Patterns & Flows](https://github.com/Volontariapp/docs/blob/main/architecture/C3-Async-Patterns-And-Flows.md)** | Events and sagas | Transactional outbox, Redis Streams, BullMQ, post-processors, saga compensations and WebSocket scatter-gather. |
| **[C4 - Deployment & Infrastructure](https://github.com/Volontariapp/docs/blob/main/architecture/C4-Deployment-And-Infrastructure.md)** | GitOps and Kubernetes | Kubernetes cluster, ArgoCD, Sealed Secrets, Network Policies and the git-sync sidecar. |
| **[Monorepo Structure & NPM](https://github.com/Volontariapp/docs/blob/main/architecture/Monorepo-Structure.md)** | Contracts and domains | Code sharing through `@volontariapp/domain-*`, `@volontariapp/contracts` and `@volontariapp/contracts-nest`. |

---

## AI Agents and the MCP Server (`mesh-mcp`)

To let AI agents (Claude Code, Antigravity, Cursor) navigate and reason across all repositories without loading whole files into their context, the workspace exposes a **Model Context Protocol (MCP)** server: **[`mesh-mcp`](https://github.com/VictorAgahi/causalmesh)** (project `causalmesh`), a local binary (`~/.local/bin/mesh-mcp`) declared in [`.mcp.json`](.mcp.json) and configured by [`.agents/mesh-mcp.toml`](.agents/mesh-mcp.toml). It indexes only the `roots` declared in that file. See [`.agents/skills/volontariapp-mesh-mcp/SKILL.md`](.agents/skills/volontariapp-mesh-mcp/SKILL.md).

```mermaid
flowchart LR
    Agent["AI agent (Claude / Antigravity)"] <-->|"JSON-RPC 2.0 (stdio)"| MCP["mesh-mcp (Rust)"]
    MCP <-->|"In-memory index + Tree-sitter AST"| Codebase[("Volontariapp codebase")]
```

### The 7 Exposed Tools

1. **`smart_search(query, scope, include_body?, fuzzy?)`**: searches declared symbols (not free text) through a Tree-sitter AST index and returns them without function bodies. `scope` is required. `fuzzy: true` falls back to full-text search.
2. **`find_dependents(target, granularity?, include_tests?, limit?, offset?)`**: in-memory import graph. Finds the consumers of a symbol, contract or shared package; `granularity: "package"` lists the dependent services.
3. **`analyze_impact(target, depth?, include_tests?, limit?, offset?)`**: causal map of the event-driven architecture (transactional outbox, Redis Streams, BullMQ, post-processors, choreographed sagas, WebSocket pushes). `depth` (1 by default, max 5) follows re-emissions.
4. **`analyze_grpc(target, base?, include_tests?)`**: end-to-end map of gRPC flows (`.proto` definitions in `proto-registry`, `@GrpcMethod` controllers and clients). `base` (for example `main`) enables the wire-format check.
5. **`search_docs(query, max_sections?)`**: targeted search and extraction of sections from the `docs` repository, the repositories' `README.md` and `CLAUDE.md` files and the project skills.
6. **`visualize_mesh(format?, service?, max_services?)`**: renders the indexed topology, aggregated per service, as Mermaid, JSON or interactive HTML.
7. **`diff_mesh(base?, scope?)`**: contract-level diff of the working tree against a Git base (declarations, RPCs, HTTP routes, event producers and consumers), with the callers and dependents of every removed or changed symbol and the `.proto` wire-format check.

Tool schemas 1 to 6, verified in the server source, are in [`.agents/skills/volontariapp-mesh-mcp/SKILL.md`](.agents/skills/volontariapp-mesh-mcp/SKILL.md).

### Usage and Configuration
- **Local (stdio):** `mesh-mcp run`, started by the MCP client from `.mcp.json`. `mesh-mcp doctor` checks the environment and the configured roots.
- **Full documentation:** [causalmesh SETUP.md](https://github.com/VictorAgahi/causalmesh/blob/main/SETUP.md).

---

## Tech Stack

| Layer | Technology | Role |
|---|---|---|
| **Backend runtime** | Node.js 24.14.0 ([`.node-version`](.node-version)) | Runs the TypeScript services and the `meta` CLI. |
| **AI indexing** | Rust (1.90+) | `mesh-mcp` (causalmesh), the local MCP server. |
| **Package manager** | Yarn 4.12.0 (Berry, through corepack) | Dependency management. |
| **Backend API and microservices** | NestJS 11 | Modular microservices communicating over gRPC. |
| **Satellite runners** | NestJS standalone applications | `outbox-runners`, `workers-runners`, `post-processors-runner`. |
| **Mobile** | React Native 0.81 (Expo SDK 54) | Cross-platform mobile application (iOS and Android). |
| **Real time** | Socket.IO + Redis adapter | WebSocket gateway with scatter-gather over Redis. |
| **SQL persistence** | PostgreSQL (TypeORM) | One dedicated database per microservice. |
| **Graph** | Neo4j | Social graph of `ms-social` (follows, relationships). |
| **Event broker** | Redis Streams | Event bus fed by the transactional outbox. |
| **Job queue** | Redis (BullMQ) | Background job queues. |
| **GitOps deployment** | K3s + ArgoCD | Kubernetes, Sealed Secrets, Network Policies. |

---

## Repository Ecosystem

All repositories live in the **[Volontariapp](https://github.com/Volontariapp)** GitHub organization:

### Documentation
- [**docs**](https://github.com/Volontariapp/docs): C4 architecture documentation, ADRs and technical guides.

### Entry Points and Clients
- [**nativapp**](https://github.com/Volontariapp/nativapp): React Native mobile application (Expo).
- [**api-gateway**](https://github.com/Volontariapp/api-gateway): HTTP / REST gateway, JWT validation, internal token minting and routing to the gRPC microservices.
- [**ws-service**](https://github.com/Volontariapp/ws-service): real-time WebSocket gateway (Redis Pub/Sub, pushes to the app).

### Business Microservices (gRPC)
- [**ms-user**](https://github.com/Volontariapp/ms-user): identity, authentication, user profiles and the leaderboard.
- [**ms-event**](https://github.com/Volontariapp/ms-event): events and participations.
- [**ms-post**](https://github.com/Volontariapp/ms-post): posts and comments.
- [**ms-social**](https://github.com/Volontariapp/ms-social): social graph and relationships (Neo4j).
- [**ms-storage**](https://github.com/Volontariapp/ms-storage): media management and object storage.
- [**ms-ranking**](https://github.com/Volontariapp/ms-ranking): personalized ranking of events and posts for each user. The score is structural, with an optional semantic scorer: Jev, TypeSafe AI's model, called over HTTP by `worker-ranking` in `workers-runners` (flag `RANKING_JEV_ENABLED`, circuit breaker, structural fallback when it is off or unavailable).

### Asynchronous Infrastructure (Event-Driven)
- [**outbox-runners**](https://github.com/Volontariapp/outbox-runners): transactional outbox daemons, from PostgreSQL to Redis Streams.
- [**workers-runners**](https://github.com/Volontariapp/workers-runners): BullMQ job consumers.
- [**post-processors-runner**](https://github.com/Volontariapp/post-processors-runner): Redis Streams consumers, saga steps and notifications.

### Tooling and Deployment
- [**npm-packages**](https://github.com/Volontariapp/npm-packages): monorepo of the shared `@volontariapp/*` packages (contracts, domain logic, shared utilities).
- [**proto-registry**](https://github.com/Volontariapp/proto-registry): single source of truth for the Protocol Buffers (gRPC) contracts.
- [**deploy**](https://github.com/Volontariapp/deploy): GitOps source of truth for Kubernetes (K3s, ArgoCD).
- [**ci-tools**](https://github.com/Volontariapp/ci-tools): reusable GitHub Actions workflows and the local docker-compose infrastructure.
- [**changelog-checker**](https://github.com/Volontariapp/changelog-checker): automated version and changelog validation.
- [**traffic-simulator**](https://github.com/Volontariapp/traffic-simulator): synthetic real-time traffic generator (simulated users, live events and posts across the 20 districts of Paris) and load ramp.
- [**mcp-meta-indexer**](https://github.com/Volontariapp/mcp-meta-indexer): earlier Rust MCP server that indexed this workspace for AI agents. The workspace now uses `mesh-mcp` (see above), and `repos.json` does not clone it.

---

## Quick Start

The entry point is the `meta` CLI (Node.js, no external dependencies), driven by the [`repos.json`](repos.json) manifest. For details, per-OS troubleshooting and workflows, see [`SETUP.md`](SETUP.md).

### 1. Initial Installation

Prerequisites: Git, an authenticated GitHub CLI (`gh auth login`) and a running Docker daemon. The bootstrap installs Node.js and Yarn.

```bash
# macOS, Linux, WSL2
./setup.sh

# Windows 11 (PowerShell)
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

This clones every repository (HTTPS), installs dependencies, generates the certificates, starts the Docker infrastructure (databases, Redis, MinIO, ClamAV), runs the migrations and checks the environment. It is idempotent and stops at the first real error.

### 2. Daily Workflow

```bash
yarn meta start                      # backend-core profile (gateway + microservices), local env
yarn meta start all-no-mobile        # + outbox, post-processors, workers
yarn meta start all --env dev        # everything, including nativapp
yarn meta logs ms-user               # logs of one unit
```

### 3. Common Commands

```bash
yarn meta help                       # list every command
yarn meta repos status --fetch       # git status of every repository
yarn meta repos sync                 # fast-forward the clean repositories
yarn meta migrate --all              # run the migrations of every service
yarn meta sync-migrations --pr       # copy migrations to npm-packages, open the PR, then stop
yarn meta bump                       # one PR per consumer, after the CI release
```

---

## Project Standards

- **Clean Architecture and DDD**: strict separation between domain, application and infrastructure layers.
- **Strict TypeScript**: exhaustive typing, no `any`.
- **Stop rule (`npm-packages`, `proto-registry`)**: a change to a contract or shared package must be published by the CI before any consumer service is changed.
- **Transactional outbox and sagas**: no direct cross-service distributed writes; state propagates through the transactional outbox and choreographed events.
- **Conventional Commits**: prefixes such as `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`.

---

## License

Released under the MIT License, see [LICENSE](LICENSE).
