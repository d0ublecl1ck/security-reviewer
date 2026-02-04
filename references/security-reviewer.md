# Security Reviewer (Reference)

Use this reference for deeper security checklists and fix patterns.

## Quick scan commands (examples)

```bash
# Dependency vulnerabilities
npm audit
npm audit --audit-level=high

# Grep for common secret patterns (tune patterns per repo)
rg -n \"api[_-]?key|secret|token|password\" .

# Optional: secret scanners (when installed)
npx trufflehog filesystem . --json
```

## Threat model checklist

- Identify entry points (endpoints, webhooks, CLIs, background jobs).
- Identify trust boundaries (user input, third-party services, internal services).
- Identify assets (credentials, PII, admin actions, payments).
- Identify attacker capabilities (unauthenticated vs authenticated vs insider).

## OWASP-style checklist (high level)

- Injection (SQL/NoSQL/command/template)
- Broken authentication/session handling
- Broken access control (missing authorization checks)
- Sensitive data exposure (logs, transport, at-rest)
- SSRF (fetching user-controlled URLs)
- XSS (unsafe HTML/output)
- Security misconfiguration (debug flags, permissive CORS)
- Insecure deserialization (unsafe parsers)
- Vulnerable dependencies
- Insufficient logging/monitoring for security events

## Fix patterns (examples)

### Secrets

- Move secrets to environment variables or a secret manager.
- Avoid logging secrets and raw tokens.
- Fail fast when required secrets are missing.

### Injection

- Use parameterized queries (or safe query builders).
- Validate and normalize inputs at boundaries.
- Avoid building shell commands from user input; prefer library calls.

### SSRF

- Do not fetch arbitrary user-provided URLs.
- If fetching is required:
  - Allowlist hostnames/schemes
  - Block private IP ranges and link-local
  - Set timeouts and size limits
  - Use DNS pinning strategies when relevant

### File handling

- Use `path.normalize`/`filepath.Clean` patterns and reject traversal (`..`).
- Store uploads outside web root; validate content types; scan when required.

### Authn/Authz

- Check authorization on every sensitive route/action.
- Avoid trusting client-provided role/tenant identifiers.
- Use secure session/JWT validation (issuer/audience/expiry/signature).

## Reporting template

```text
[CRITICAL] Finding title
Where: file:line (or component)
Exploit: how an attacker could abuse this
Impact: what could happen
Fix: concrete remediation steps
Tests: what to add/adjust
Residual risk: what remains uncertain
```

