# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for security problems. Report them privately through GitHub:
**Security → Report a vulnerability** on the affected repository (private vulnerability reporting).

Include what is affected (package and version, e.g. `@fellowframework/core@1.0.0-alpha.16`), how to reproduce it,
and the impact you expect. You will get an acknowledgement, and a fix and advisory will be coordinated with you.

## Supported versions

Fellow is in alpha. Only the latest `1.0.0-alpha.N` release receives fixes.

## Scope

Tenant isolation, authentication, permissions, CSRF, the request pipeline, SSR HTML escaping, the opt-in Web
Operations Dashboard (`/__fellow/ops` and `/__fellow/ops.json` — authentication, permission enforcement, CSP and
audit logging), the module registry and Ed25519 package signatures, the MCP server (`fellow mcp`, including
read-only `fellow_schema` catalog introspection, `fellow_dev_status` and credential redaction), human approval
boundaries (`fellow approve`) and the `knowledge` endpoint are all in scope. Row-level security is the final
guarantee of tenant isolation: a way around it is a high-severity report.
