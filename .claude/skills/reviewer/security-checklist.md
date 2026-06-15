---
name: reviewer/security-checklist
description: Security checklist for code review. Loaded by reviewer agent in Phase 2. Complete every applicable section — never skip.
---

# Security Checklist

Mark each item: ✅ pass · ❌ fail (P0) · ⚠️ needs attention (P1) · — not applicable

## Universal (all stacks)

- [ ] No secrets / API keys / tokens hard-coded or committed
- [ ] No PII or tokens in log statements (`console.log`, `logger.info`, etc.)
- [ ] User input validated before use — length, type, range, format
- [ ] All DB queries use parameterized statements — zero string interpolation
- [ ] File paths validated against traversal (`../`, `%2e%2e`, null bytes)
- [ ] New routes/endpoints have auth + authz checks
- [ ] Dependency additions checked for known CVEs (`npm audit`, `pip-audit`, `govulncheck`, `cargo audit`)

## Web / API

- [ ] CORS headers correct on new endpoints
- [ ] Rate limiting on new public-facing endpoints
- [ ] File upload: MIME type + size validated, stored outside webroot
- [ ] No SSRF — external URLs not passed directly to HTTP clients
- [ ] HTTP-only, Secure flags on new cookies

## Frontend (JS/TS)

- [ ] `dangerouslySetInnerHTML` only with sanitized content (DOMPurify or equivalent)
- [ ] No `eval()` / `new Function()` with any user-supplied string
- [ ] No sensitive data (tokens, PII) in `localStorage` / `sessionStorage`
- [ ] Third-party scripts reviewed — no unversioned CDN links
