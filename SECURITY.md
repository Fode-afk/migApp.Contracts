# Security Policy

## Supported Versions

Security updates are provided for the latest version available on the `main` branch.

Older versions may not receive security fixes.

## Reporting a Vulnerability

If you discover a security vulnerability related to this repository, please report it privately.

**Do not disclose security vulnerabilities through public GitHub Issues or Pull Requests.**

Use GitHub Private Vulnerability Reporting:

1. Open the repository's **Security** tab.
2. Select **Report a vulnerability**.
3. Provide the details of the vulnerability.

If private vulnerability reporting is unavailable, contact the repository maintainer privately through GitHub.

## What to Include

Please include as much relevant information as possible:

- Description of the vulnerability.
- Affected contract files, services, or API versions.
- Potential security impact.
- Steps to reproduce the issue, if applicable.
- Suggested mitigation or remediation, if known.

## Scope

This policy covers security issues related to the shared Protocol Buffers and gRPC API contracts maintained in this repository.

Examples include:

- Contract definitions that expose sensitive information unnecessarily.
- Unsafe or misleading API contract design that may lead to security vulnerabilities in consuming services.
- Accidental disclosure of credentials, tokens, or other sensitive information in repository files.

Security issues in consuming services should be reported to the maintainers of the respective repositories.

## Response

The repository maintainer will review vulnerability reports and determine the appropriate remediation.

Depending on the severity and scope, remediation may involve:

- Updating an existing contract.
- Introducing a new API version.
- Publishing a corrected release.
- Notifying maintainers of affected consuming services.

Please allow reasonable time for investigation and remediation before making any vulnerability details public.
