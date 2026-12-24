# devlab-infra Repository Guidelines

## Change Safety

- Never commit, push, or open a pull request without explicit user instruction.
- Never include plaintext secrets, credentials, private keys, or sensitive infrastructure state.
- Do not run provisioning or production operations unless explicitly requested.

## Catalog Integrity

- Treat `catalog/services.yaml` and `catalog/routes.yaml` as authoritative registries.
- Keep service IDs, allocated ports, secret references, route targets, and operational documentation consistent.
- Preserve valid service archetypes and unique port assignments.
- Run `python3 scripts/validate.py` after catalog or route changes.

## Operational Documentation

- Keep architecture, port allocation, and runbook documentation aligned with infrastructure changes.
- Document safe validation steps separately from provisioning and production operations.
