---
name: reviewer/documentation-quality
description: >
  Reviews documentation quality of a change — JSDoc on non-obvious public APIs,
  comments that explain WHY not WHAT, accurate/non-stale comments, and updated docs
  for contract changes. Loaded by reviewer agent in Phase 2. Documentation findings
  are P2/Suggestion by default; a stale comment that actively misleads on a critical
  path can be P1.
---

# Documentation Quality

Good documentation explains **why**, not **what** — the code already shows what.
The project rule is strict against noise: *"No comments for self-explanatory code —
code should speak for itself."* So the reviewer optimizes for **the right comments,
not more comments**: remove redundant ones, demand explanation only where intent
is genuinely non-obvious.

---

## The checklist

Mark each: ✅ ok · ❌ problem · — n/a

### Comments explain intent

- [ ] Non-obvious logic (a workaround, a magic constant's origin, a business rule,
      a perf hack) has a *why* comment
- [ ] No redundant comments restating the code (`// increment i` over `i++`)
- [ ] No commented-out code left behind (delete it — git has history)
- [ ] No stale comment contradicting the code it sits above

### Public surface

- [ ] Exported function/hook/util with non-trivial behavior has a JSDoc line
      (purpose, important params, return) — not for one-line obvious helpers
- [ ] A non-obvious param/return (units, nullable, side effect) is documented
- [ ] Workarounds reference the cause (ticket id, upstream bug, platform quirk)

### Docs stay in sync

- [ ] Contract change (API field, prop, deeplink param) updates any doc that
      describes it (`.claude/doc/`, README, type doc-comments)
- [ ] New env var / config / feature flag is documented where the others are
- [ ] Removed/renamed symbol's references in docs are updated

---

## Severity

| Condition                                                   | Severity |
| ----------------------------------------------------------- | -------- |
| Stale comment that misleads on a critical (money/auth) path | **P1**   |
| Public API with non-obvious behavior and no doc             | **P2** / Suggestion |
| Workaround with no explanation of why                       | **P2**   |
| Commented-out code shipped                                  | **P2**   |
| Redundant comment restating code                            | Nit (suggest removal) |
| Missing JSDoc on an obvious one-liner                       | — (do not flag) |

---

## Worked examples

### Why-comment missing on a workaround → P2

```markdown
#### Suggestion: Document why the 350ms delay exists [readability]

**File**: `src/screens/Splash/Splash.tsx:22`
**Why**: A bare `setTimeout(..., 350)` reads as an arbitrary magic delay — the
next maintainer can't tell if it's safe to remove. A one-line *why* (the cause,
ideally a ticket) turns a mystery into a decision.

**Now**:
```ts
setTimeout(navigateHome, 350);
```

**Better**:
```ts
// Wait for the native splash to fully dismiss before navigating, otherwise
// the first screen flashes blank on Android (PCFFS-12345).
setTimeout(navigateHome, 350);
```

**Note**: Also consider extracting `350` to `src/constants/` per the no-magic-
value rule — but the comment is the higher-value change.
```

### Stale comment on a money path → P1

```markdown
### [P1] Stale comment contradicts the fee logic it documents

**File**: `src/services/fee.ts:14`
**Why**: The comment says "fee is 0.5%" but the code now applies 1%. On a money
path, a maintainer trusting the comment will reason about the wrong number and may
"fix" the code back to a bug. A misleading comment is worse than none.

**Now**:
```ts
// Transfer fee is 0.5% of amount
return amount * 0.01;
```

**Fix**:
```ts
// Transfer fee is 1% of amount (raised from 0.5% — PCFFS-20870)
return amount * 0.01;
```

**Note**: Confirm 1% is the intended current rate before updating the comment; if
0.5% was correct, the *code* is the bug — escalate as a separate P0 correctness
finding.
```

---

## Rules

- **Why over what** — flag comments that restate code (suggest deletion) and the
  absence of *why* on genuinely non-obvious code. Don't ask for both.
- **Respect "no noise" rule** — never demand JSDoc on self-explanatory one-liners;
  that violates the project's own style.
- **Stale > missing in severity** — a wrong comment can be P1 on a critical path; a
  merely-absent doc is P2 at most.
- **Delete commented-out code** — always P2 to remove; git is the history.
- **Contract changes must update docs** — tie this to `api-design-compat.md`: if a
  field/param/flag changed, the doc describing it is part of the diff's scope.
- **Don't write the docs for them** — describe what needs documenting; the author/
  developer agent writes it.
