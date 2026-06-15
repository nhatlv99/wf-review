---
name: reviewer/observability-logging
description: >
  Reviews logging, error reporting, and observability of a change. Loaded by
  reviewer agent in Phase 2. Catches console.log in production code, silent catch
  blocks, missing error reporting, and — critically — PII/token/OTP/PAN logging.
  Logging sensitive data is a P0 security finding; a silent catch on a money path
  is P1.
---

# Observability & Logging

Two failure modes, opposite directions:

1. **Too little** — errors swallowed silently, no breadcrumb when something breaks
   in production. The on-call engineer is blind.
2. **Too much / wrong** — PII, tokens, OTPs, or card numbers written to logs or
   analytics. That is a **security incident**, not a debugging aid.

CLAUDE.md is explicit: *"No `console.log` in production — use error reporter"* and
*"No logging PII, tokens, OTP, or card numbers."*

---

## The checklist

Mark each: ✅ ok · ❌ problem (Finding) · — n/a

### Sensitive data (P0 if present)

- [ ] No token / `Authorization` header / refresh token in any log or analytics call
- [ ] No OTP, password, PIN logged
- [ ] No full card number (PAN), CVV, or full account number logged
- [ ] No PII (full name, phone, email, national id, address) in logs/analytics events
- [ ] No whole request/response object logged when it may contain the above
- [ ] Error objects scrubbed before reporting (don't ship `error.config.headers`)

### Errors are observable

- [ ] No silent catch — every `catch` either handles, rethrows, or reports
      (`catch (e) {}` and `catch (e) { console.log(e) }` are both findings)
- [ ] Errors on important paths go to the project **error reporter**, not `console`
- [ ] User-facing failures set an error state / show feedback (not just logged)
- [ ] Async rejections reported (ties to `concurrency-async.md`)

### Production cleanliness

- [ ] No leftover `console.log` / `console.debug` in production code
- [ ] No debug-only logging behind an always-true flag
- [ ] Log level appropriate (not `error` for an expected empty result)

### Useful when present

- [ ] Logs/reports carry enough context to act on (which screen, which id —
      non-PII correlation like a trace id, not raw user data)
- [ ] No noisy logging inside a hot loop / per-render

---

## Severity

| Condition                                              | Severity |
| ------------------------------------------------------ | -------- |
| Token / OTP / PAN / PII written to log or analytics    | **P0**   |
| Silent catch on payment/auth path                      | **P1**   |
| Error swallowed with no report anywhere                | **P1**   |
| `console.log` left in production code                   | **P2**   |
| Logging present but missing useful context             | Nit      |

---

## Worked examples

### Token in log → P0

```markdown
### [P0] Auth token logged — credential leak to log sink

**File**: `src/api/client.ts:48`
**Why**: The interceptor logs the full request config, which includes the
`Authorization: Bearer <token>` header. Any log aggregator (or a shared dev
console) now holds live credentials — a direct account-takeover vector. CLAUDE.md
forbids logging tokens unconditionally.

**Now**:
```ts
console.log('request', config);
```

**Fix**:
```ts
// Remove entirely, or log only safe, non-sensitive fields via the reporter:
reportDebug('request', { url: config.url, method: config.method });
```

**Note**: Do not just mask the token in place — drop the whole-config log. Audit
sibling interceptors for the same pattern.
```

### Silent catch → P1

```markdown
### [P1] Silent catch hides transfer failures from user and on-call

**File**: `src/services/transfer.ts:31`
**Why**: The `catch` swallows the error — no report, no rethrow, no user feedback.
A failed transfer looks successful to the user and produces no signal for on-call,
on a money path. CLAUDE.md: "No silent failures — every error must be logged or
handled explicitly."

**Now**:
```ts
try {
  await submitTransfer(payload);
} catch (e) {
  // ignored
}
```

**Fix**:
```ts
try {
  await submitTransfer(payload);
} catch (e) {
  reportError(e, { scope: 'transfer.submit' });
  setError('Transfer failed. Please try again.');
  throw e;
}
```

**Note**: Use the project's existing error reporter — do not introduce a new
logging dependency.
```

---

## Rules

- **Sensitive-data logging is always P0** — no "it's only in dev" exception; dev
  logs leak and code ships.
- **Silent catch is a finding by default** — `catch` must handle, report, or
  rethrow; `console.log(e)` alone is not "handling" in production.
- **Use the project's error reporter**, not `console` — grep the codebase for the
  existing reporter and reference it in the fix, don't invent one.
- **Don't demand logging everywhere** — over-logging hot paths/loops is its own
  problem; flag noise too.
- **Context, not PII** — when suggesting added context, use trace/correlation ids
  and non-PII fields, never raw user data.
