# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities confidentially through **GitHub Private Vulnerability Reporting**:

1. Open the affected repository under `github.com/ZipSR`.
2. Navigate to **Security → Advisories → Report a vulnerability**.
3. Include affected versions/commits, impact assessment, and minimal reproduction steps.

If GitHub Private Vulnerability Reporting is unavailable or you need to reach maintainers directly regarding a security issue, email [security@zipsr.org](mailto:security@zipsr.org) (plain text preferred; do not include sensitive credentials or private data).

Maintainers will acknowledge receipt promptly and coordinate disclosure and fixes privately prior to any public advisory.

## Supported Scope

- Latest published minor versions on PyPI and default branches across `zipsr-adamw`, `zipsr-mlx`, and `zipsr-silicon`.
- Checkpoint deserialization, path validation, packaging/supply-chain integrity, and kernel/runtime safety boundaries.
