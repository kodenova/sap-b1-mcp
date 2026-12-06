# Security policy

## Supported versions

Only the latest release of `@kodenova/sap-b1-mcp` gets security fixes.

## Design notes

- The server is read-only. It never writes to SAP Business One.
- Saved queries run only if an administrator adds them to the config file.
- Every list tool has a row limit.
- Keep Service Layer credentials in environment variables, never in the repository.

## Reporting a vulnerability

Please do not open a public issue for a security problem.
Use GitHub's private vulnerability reporting on this repository
(Security tab → "Report a vulnerability"), or email hello@kodenova.com.

We aim to reply within 5 working days.
