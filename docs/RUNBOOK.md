# Operations & Deployment Runbook

Standard operating procedures for deployments, rollbacks, and incident mitigation across the ecosystem.

---

## 1. Instant 2-Second Rollback in Cloud Run

Because every container is tagged with an immutable Git commit SHA (`:${GITHUB_SHA}`), rolling back a problematic release does **not** require rebuilding code.

### Option A: Shift Traffic via CLI (Instant)
```bash
# List previous revisions
gcloud run revisions list --service=fin-ai-api --region=us-east1

# Route 100% of user traffic back to the previous healthy revision
gcloud run services update-traffic fin-ai-api \
  --region=us-east1 \
  --to-revisions=PREVIOUS_REVISION_NAME=100
```

### Option B: Deploy Previous Image Tag
```bash
# Deploy a known good Git SHA image
gcloud run deploy fin-ai-api \
  --image=us-east1-docker.pkg.dev/project-cbe181a6-46e7-4c7c-8e8/cloud-run-source-deploy/fin-ai-api:<GOOD_COMMIT_SHA> \
  --region=us-east1
```

---

## 2. Onboarding a New Service

When adding a new service:

1. **Claim a Port**:
   - Open [PORT_ALLOCATION.md](PORT_ALLOCATION.md) and claim an unallocated port number in the proper range.
2. **Register in Catalog**:
   - Add the service specification to [catalog/services.yaml](../catalog/services.yaml) with its archetype, compute limits, and required secrets.
3. **Configure Secrets in Infisical**:
   - Create/update the project in **Infisical Cloud (US Region)** with `dev`, `staging`, and `prod` environments (`/api`, `/gateway`, `/engine`, `/web`).
   - Grant the `github-actions-ci` Machine Identity read-only (`Viewer`) access and commit `.infisical.json` to the app repository.
4. **Wire Thin Caller Workflows**:
   - In the application repository, add `deploy-api.yml` calling `yuvadevlab/.github/.github/workflows/reusable-deploy-cloudrun.yml@main` and `promote-prod.yml` calling `reusable-promote-cloudrun.yml@main`.
   - For Vercel frontends, add `deploy-web.yml` (`reusable-deploy-vercel.yml@main`) and `promote-web.yml` (`reusable-promote-vercel.yml@main`).

---

## 3. Rotating Secrets in Infisical

1. Update the secret value in **Infisical Cloud** under the target project, environment (`staging` or `prod`), and path (`/api`, `/gateway`, `/engine`, `/web`).
2. Re-run the service's Staging deploy or manual **`promote-prod.yml`** workflow so Cloud Run receives the updated value (no image rebuild required for `promote-prod.yml`).
3. For local development, `infisical run` picks up the rotated value automatically on the next restart.
