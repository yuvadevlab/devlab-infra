# Infrastructure & Deployment Architecture

Global infrastructure, deployment pipelines, and scaling topology for the Yuva DevLab ecosystem.

---

## 1. Architectural Philosophy

Yuva DevLab follows a **3-Tier Separation of Concerns**:

```
[Tier 1: devlab-infra]         [Tier 2: .github]             [Tier 3: App Repos]
Cloud State & Catalog         CI/CD Pipeline Engine         Product Source Code
├── Service Catalog           ├── reusable-deploy-cloudrun  ├── fin-ai
├── Port Registry             ├── reusable-promote-cloudrun ├── quant-ai
│                             │                             ├── devlab-portal
└── GCP Provisioning / DR     └── reusable-{deploy,promote}-vercel └── devlab-ai-studio
```

1. **`devlab-infra` (The Cloud State)**:
   - Owns the declarative service catalog, port allocations, runbooks, and GCP provisioning/DR scripts.
   - It answers: *"What services exist and what are their resource allocations?"*

2. **`.github` (The CI/CD Engine)**:
   - Owns the reusable workflows (BuildKit, GHA caching, WIF auth, Cloud Run deploy).
   - It answers: *"How does code move safely from a Git commit to a running container?"*

3. **Application Repositories (The Code)**:
   - Own product features, tests, and Dockerfiles.
   - They contain **zero imperative deployment scripts**, only lightweight declarative workflow calls.

---

## 2. Compute Archetypes

Every service in the ecosystem maps to one of three compute archetypes:

### Archetype 1: Stateless HTTP APIs (`http-api`)
- **Examples**: `devlab-portal-api`, `fin-ai-api`, `quant-ai-api`, `quant-ai-engine`, `devlab-ai-studio-api`
- **Platform**: Google Cloud Run Service
- **Characteristics**:
  - Scales 0 ↔ N instances based on request concurrency (default: 80).
  - CPU is throttled when not processing requests to minimize cost.
  - `--cpu-boost` is enabled for 2x CPU during cold boot.
  - Production (`main`) runs with `min-instances: 1` for zero cold starts.

### Archetype 2: Realtime Streaming & WebSockets (`websocket-server`)
- **Examples**: `devlab-ai-studio-gateway`
- **Platform**: Google Cloud Run Service (Long-lived mode)
- **Characteristics**:
  - `--cpu-throttling` is disabled (CPU is always allocated).
  - `--session-affinity` is enabled so sequential SSE/WebSocket connections stay pinned.
  - Request timeout is extended up to 3600 seconds.

### Archetype 3: Batch Crawlers, Scrapers & Jobs (`background-job`)
- **Examples**: Database migrations, scheduled batch jobs
- **Platform**: Google Cloud Run Jobs (NOT Services)
- **Characteristics**:
  - Run to completion and terminate immediately.
  - Incur \$0 cost when idle.
  - Triggered on a cadence via Cloud Scheduler (e.g. `0 */3 * * *`).

---

## 3. Secret Management via Infisical Cloud

Raw database strings and cryptographic keys are **never** committed to Git or duplicated across GitHub repositories.

1. Runtime secrets (`dev`, `staging`, `prod`) are stored centrally in **Infisical Cloud (US Region)** under `/api`, `/gateway`, `/engine`, and `/web`.
2. Local dev uses `.infisical.json` + `infisical run --env=dev --path=/api -- ...`.
3. CI/CD workflows in `yuvadevlab/.github` fetch `staging`/`prod` secrets at deploy time via `Infisical/secrets-action@v1.0.18` using Universal Auth (`INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET`).
4. Rotating a secret in Infisical takes effect on the next deploy/promotion without changing any repository config.
5. `gcp/secret-manager/` is retained only for optional GCP-native keys or disaster-recovery provisioning.
