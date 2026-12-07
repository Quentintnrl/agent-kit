# Security Policy

## Reporting a vulnerability
Please do **not** open a public issue. Use GitHub's
[private vulnerability reporting](../../security/advisories/new) for this repository.

## Rules for contributors
- Never commit secrets (API keys, tokens, `.env`, Terraform state). Use `.env.example` for placeholders.
- Secrets live in GitHub Actions secrets or a secret manager, not in code.
- If a secret leaks: revoke/rotate it immediately, then clean history.
- All changes go through pull requests; CI must pass (including secret scan).
- Agents/tools must run with least privilege and must not execute untrusted input.
