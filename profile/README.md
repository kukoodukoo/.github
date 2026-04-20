# KukooDukoo

> Adaptive typing education for ages 6–12. Warm, playful, and built for the classroom.

---

## Repo Topology

```mermaid
graph TD
    subgraph Apps["Apps (not published)"]
        WEB["🌐 web\nNext.js 14 App Router\nChild · Parent · Teacher UIs\nTyping engine"]
        API["⚙️ api\ntRPC server · Prisma\nAzure Functions · AI pipeline"]
        E2E["🧪 e2e-tests\nPlaywright cross-repo suite\nStaging-env target"]
    end

    subgraph Packages["Packages (published to GitHub Packages)"]
        CONTRACTS["📦 @kukoodukoo/contracts\nTypes-only · zod schemas\ntRPC router types · mocks sub-export"]
        AUTH["🔐 @kukoodukoo/authorisation\nNextAuth · tRPC context factory\nPIN lockout enforcement"]
        CONTENT["📚 @kukoodukoo/content\nCurriculum JSON (50 levels)\nDukoo story chapters"]
    end

    subgraph Platform["Platform (configs / tooling, not published)"]
        INFRA["🏗️ infrastructure\nBicep modules\nReusable GH Actions workflows"]
        DEVX["🛠️ devx\nbin/dev-up orchestrator\nNew-engineer onboarding"]
    end

    subgraph Truth["Source of Truth"]
        ARCH["📐 architecture\nDesign canon · ADRs\nDESIGN.md · Planning docs\n(read-only by all repos)"]
    end

    WEB -->|"tRPC only (ADR-002)"| API
    WEB -->|"types"| CONTRACTS
    WEB -->|"runtime auth"| AUTH
    API -->|"types"| CONTRACTS
    API -->|"runtime auth"| AUTH
    API -->|"lesson seed"| CONTENT
    E2E -.->|"cross-repo tests"| WEB
    E2E -.->|"cross-repo tests"| API
    INFRA -->|"reusable workflows (ADR-005)"| WEB
    INFRA -->|"reusable workflows"| API
    INFRA -->|"reusable workflows"| CONTRACTS
    INFRA -->|"reusable workflows"| AUTH
    DEVX -->|"clones & boots"| WEB
    DEVX -->|"clones & boots"| API
    ARCH -.->|"CLAUDE.md reference"| WEB
    ARCH -.->|"CLAUDE.md reference"| API
```

---

## Repo Index

| Repo | Role | Package | Future team |
|------|------|---------|-------------|
| [kukoodukoo/web](https://github.com/kukoodukoo/web) | Next.js 14 App Router — child, parent, and teacher UIs; typing engine; keyboard visualiser | app (not published) | Frontend |
| [kukoodukoo/api](https://github.com/kukoodukoo/api) | tRPC server, Prisma schema + migrations, Azure Functions (nightly jobs), AI pipeline | app (not published) | Backend |
| [kukoodukoo/contracts](https://github.com/kukoodukoo/contracts) | Types-only: tRPC router types, zod schemas, shared interfaces, `@kukoodukoo/contracts/mocks` sub-export | `@kukoodukoo/contracts` | Platform |
| [kukoodukoo/authorisation](https://github.com/kukoodukoo/authorisation) | NextAuth session helpers, tRPC context factory, PIN lockout enforcement, client hook | `@kukoodukoo/authorisation` | Platform |
| [kukoodukoo/infrastructure](https://github.com/kukoodukoo/infrastructure) | Bicep modules, reusable GitHub Actions workflows, env manifests | configs (not published) | Platform |
| [kukoodukoo/content](https://github.com/kukoodukoo/content) | Curriculum JSON (50 levels), Dukoo story chapters, lesson seed data | `@kukoodukoo/content` | Curriculum |
| [kukoodukoo/devx](https://github.com/kukoodukoo/devx) | `bin/dev-up` orchestrator, `docker-compose.dev.yml`, new-engineer onboarding README | tooling (not published) | Platform |
| [kukoodukoo/e2e-tests](https://github.com/kukoodukoo/e2e-tests) | Playwright cross-repo test suite targeting staging; 5 critical-path specs ≤90s | tests (not published) | Frontend + Backend |
| [kukoodukoo/architecture](https://github.com/kukoodukoo/architecture) | Design canon, ADRs, DESIGN.md, planning docs. Read-only source of truth for all repos. Not a product repo. | — | All |

---

## Architecture in one paragraph

**`web` ↔ `api` via tRPC only** ([ADR-002](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-002-trpc-only-boundary.md)) — `web` never imports Prisma or reaches into `api` source; all types flow through `@kukoodukoo/contracts`. `@kukoodukoo/authorisation` is the single home for PIN lockout enforcement and NextAuth session wiring, consumed by both `web` and `api`. **Changesets** ([ADR-003](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-003-changesets-release-tool.md)) governs version bumps for every published package; Renovate opens consumer bump PRs automatically. **`infrastructure`** ([ADR-005](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-005-reusable-workflows-in-infra.md)) hosts all reusable CI workflows — every repo's CI is a thin caller. New engineers run `bin/dev-up` in `devx` and get a full local stack (Postgres 16, Redis 7, Cosmos emulator, Azurite, MailHog) in ≤10 min.

---

## Tech stack at a glance

| Layer | Choice |
|-------|--------|
| Frontend | Next.js 14 App Router · Tailwind CSS · Radix UI · Framer Motion · Lottie |
| API | tRPC · Node.js 20 (TypeScript) |
| ORM / DB | Prisma → Azure PostgreSQL Flexible Server |
| Profile store | Azure Cosmos DB (partitioned by `childId`) |
| Cache | Azure Cache for Redis |
| Auth | NextAuth.js + Azure AD B2C |
| Hosting | Azure Container Apps |
| CI/CD | GitHub Actions · reusable workflows in `infrastructure` · canary deploy |
| Package registry | GitHub Packages (`@kukoodukoo/*`) |
| Testing | Vitest (unit + integration) · Playwright (E2E) |
| Local stack | Bun + docker-compose via `devx/bin/dev-up` |

---

## Key ADRs

| ADR | Decision |
|-----|----------|
| [ADR-001](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-001-multirepo-topology.md) | 8-repo multirepo under `kukoodukoo` org from day 1 |
| [ADR-002](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-002-trpc-only-boundary.md) | tRPC is the only `web` ↔ `api` boundary |
| [ADR-003](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-003-changesets-release-tool.md) | Changesets for all published-package version bumps |
| [ADR-004](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-004-auth-package-runtime-home.md) | `authorisation` is the sole home for PIN lockout + session wiring |
| [ADR-005](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-005-reusable-workflows-in-infra.md) | Reusable GH Actions workflows live in `infrastructure` |
| [ADR-006](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-006-dedicated-e2e-repo.md) | Dedicated `e2e-tests` repo, jointly owned |
| [ADR-007](https://github.com/kukoodukoo/architecture/blob/main/operations/adr/adr-007-aspirational-codeowners.md) | CODEOWNERS encodes future team structure today |

---

*Built by [Sagenyx Ltd](https://sagenyx.com) · Design canon: [architecture/DESIGN.md](https://github.com/kukoodukoo/architecture/blob/main/DESIGN.md)*
