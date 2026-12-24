# Contributing to devlab-infra

Thank you for helping maintain the Yuva DevLab infrastructure catalog. Contributions should keep service, port, route, and secret references consistent and avoid exposing operational credentials.

## Code of Conduct

Keep all project interactions professional, respectful, and inclusive.

## Local Validation

The validator requires Python 3 and PyYAML:

```bash
python3 -m pip install PyYAML
python3 scripts/validate.py
```

For changes to the secret-provisioning shell script, also run:

```bash
bash -n gcp/scripts/provision-secrets.sh
```

The CI workflow additionally checks YAML syntax and GitHub Actions workflows.

## Making Changes

- Use a descriptive branch such as `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, or `docs/<topic>`.
- Use Conventional Commit messages, for example `docs(catalog): clarify service onboarding`.
- When adding or changing a service, keep `catalog/services.yaml`, `catalog/routes.yaml`, port allocations, and relevant runbooks consistent.
- Do not add plaintext secrets, credentials, private keys, or sensitive infrastructure state.
- Do not run provisioning or production operations as part of validation.

Before submitting a pull request, run the checks above and explain any catalog, routing, port, or operational impact.

## Questions

For contribution questions, contact [yuva.devlab@gmail.com](mailto:yuva.devlab@gmail.com).
