# Infrastructure Control Plane (`devlab-infra`)

[![CI](https://github.com/yuvadevlab/devlab-infra/actions/workflows/ci.yml/badge.svg)](https://github.com/yuvadevlab/devlab-infra/actions/workflows/ci.yml)

## About

`devlab-infra` is the central infrastructure repository, service fleet catalog, and cloud topology authority for the **Yuva DevLab Ecosystem**. It keeps service definitions, local port assignments, ingress routes, and infrastructure operations guidance in one place.

It codifies:
- **Service Catalog**: Authoritative registry of all deployable HTTP APIs, WebSocket servers, and Cloud Run Jobs across the ecosystem.
- **Port Registry**: Strict port allocation preventing collisions during local development and multi-container environments.
- **Secret Management**: **Infisical Cloud (US Region)** is the runtime single source of truth (injected in CI via `Infisical/secrets-action@v1.0.18`). `gcp/secret-manager/` holds legacy/optional GCP Secret Manager catalog and disaster-recovery provisioning scripts.
- **Ingress & Routing**: Custom domain mappings, health check paths, and load balancer rules.

---

## Architecture

```
┌─────────────────────────┐          ┌─────────────────────────┐          ┌─────────────────────────┐
│      devlab-infra       │          │         .github         │          │    Application Repos    │
│  (Cloud Infrastructure) │          │  (CI/CD Pipeline Engine)│          │  (portal, fin-ai, etc.) │
│                         │          │                         │          │                         │
│ • Service Catalog       ├─────────►│ • Reusable Cloud Run    ├─────────►│ • Product Code         │
│ • Port Allocation Table │          │ • Reusable Promote Prod │          │ • Multi-stage Dockerfile│
│ • GCP DR / Provisioning │          │ • Reusable Vercel Build │          │ • Thin Caller Workflows│
└─────────────────────────┘          └─────────────────────────┘          └─────────────────────────┘
```

---

## Directory Layout

```
devlab-infra/
├── .github/
│   └── workflows/
│       └── ci.yml             # Actionlint, YAML parser & Python integrity CI
├── catalog/
│   ├── services.yaml          # Master Service Registry (services, compute limits, archetypes)
│   └── routes.yaml            # Public domains & ingress mapping
├── gcp/
│   ├── secret-manager/
│   │   └── secrets-catalog.yaml # GSM catalog (zero plain-text secrets in git)
│   └── scripts/
│       └── provision-secrets.sh # Shell automation to provision GSM secrets
├── docs/
│   ├── ARCHITECTURE.md        # Architectural guide for Cloud Run & scaling
│   ├── PORT_ALLOCATION.md     # Authoritative port registry
│   └── RUNBOOK.md             # Rollback & emergency operations runbook
├── scripts/
│   └── validate.py            # Local & CI fleet integrity validator
├── .gitignore
└── README.md
```

---

## Compute Archetypes

Every service in the fleet is categorized into one of three compute patterns in [catalog/services.yaml](catalog/services.yaml):

| Archetype | Compute Engine | Behavior | Examples |
| :--- | :--- | :--- | :--- |
| **`http-api`** | Cloud Run Service | Scales 0 ↔ N instances, concurrency 80, CPU throttled | `devlab-portal-api`, `fin-ai-api`, `quant-ai-api`, `quant-ai-engine`, `devlab-ai-studio-api` |
| **`websocket-server`** | Cloud Run Service | No CPU throttling, session affinity, 3600s timeout | `devlab-ai-studio-gateway` |
| **`background-job`** | Cloud Run Job | Runs batch/cron to completion, exits, \$0 when idle | Database migrations, scheduled batch jobs |
| **`web-frontend`** | Vercel | Next.js / Storybook static & SSR deployments | `devlab-portal-web`, `fin-ai-web`, `quant-ai-web`, `devlab-ai-studio-web`, `ui-docs`, `ui-storybook` |

---

## Operations & Runbooks

- **Instant Rollback**: See [docs/RUNBOOK.md](docs/RUNBOOK.md) for 2-second Cloud Run traffic shifting.
- **Port Allocation**: Consult [docs/PORT_ALLOCATION.md](docs/PORT_ALLOCATION.md) before spinning up new services.
- **Adding a Service**: Follow the onboarding checklist in [docs/RUNBOOK.md](docs/RUNBOOK.md).

---

## Local Validation

To validate the catalog before opening a pull request:

```bash
python3 scripts/validate.py
```

## Governance

- [Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md) · [MIT License](LICENSE)
- [Repository engineering rules](AGENTS.md)
