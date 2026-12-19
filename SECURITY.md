# Security Policy

## Reporting
Do not publish exploit details, credentials, customer data or sensitive infrastructure information in a public issue. Until a private reporting channel is configured, contact the repository owner through a trusted private channel. A dedicated security contact and response SLA must be established before production launch.

## Security scope
Authentication, authorization, organisation isolation, synchronization, local data, file uploads, device integrations, APIs, dependencies and deployment configuration.

## Rules
- Never commit secrets or real customer data.
- Use least privilege for accounts, tokens and service processes.
- Validate untrusted input.
- Enforce authorization on the server.
- Review and patch dependencies.
- Encrypt transport and protect backups.
- Audit sensitive operations.
- Do not expose infrastructure details to unauthorized users.

Test only systems for which explicit authorization exists.