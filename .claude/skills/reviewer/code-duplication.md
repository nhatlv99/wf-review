---
name: reviewer/code-duplication
description: >
  Detects copy-paste and logic duplication across the diff and the wider codebase.
  Loaded by reviewer agent in Phase 2. Applies the Rule of Three, distinguishes
  true duplication from coincidental similarity, and uses GitNexus to find clones
  outside the diff. Duplication is a Suggestion [duplication] unless the copies
  have already drifted out of sync — then it is a P1/P2 Finding.
---

# Code Duplication (DRY)

Duplication is dangerous because each copy must be kept in sync by hand. The cost
is paid on the *next* change, not now — so the question is always: **what breaks
when only one copy is updated?**

---

## The Rule of Three

| Occurrences | Action                                                              |
| ----------- | ------------------------------------------------------------------ |
| 1           | Leave it.                                                           |
| 2           | Note it. Do **not** abstract yet — premature abstraction is a smell. |
| 3+          | Suggest extraction. Three copies prove the pattern is real.        |

> Exception — **already drifted**: if two copies of the same logic *already differ*
> in a way that is a bug (one validates, one doesn't; one handles VND rounding,
> one doesn't), that is a **Finding now**, regardless of count.

---

## True duplication vs coincidental similarity

Do not flag code that merely *looks* alike. Extract only when the copies share a
**single reason to change**.

| Looks duplicated but is NOT                                  | Why leave it                                |
| ----------------------------------------------------------- | ------------------------------------------- |
| Two validators with identical shape, different domains      | They change for different business reasons  |
| Two `map` calls with the same structure                     | Structure ≠ logic; abstracting hurts clarity |
| Test setup repeated across `describe` blocks                | Explicit setup aids test readability        |
| Type definitions that happen to match today                 | They may diverge; coupling them is risk     |

Smell test: *if requirement X changes, do ALL copies have to change together?*
Yes → duplication. No → coincidence, leave it.

---

## Where to look (use GitNexus, not just the diff)

The diff shows duplication *within* the change. The dangerous kind is a new copy
of logic that **already exists elsewhere**.

```
query({ query: "what this new function conceptually does" })
context({ name: "newFunction" })
```

If `query()` surfaces an existing symbol that does the same thing, the new code is
a clone of it — flag it and point to the original.

---

## Worked examples

### Drifted copies → P1 Finding

```markdown
### [P1] Duplicated VND-rounding logic has already drifted

**File**: `src/utils/formatAmount.ts:8` and `src/components/Receipt/Receipt.tsx:42`
**Why**: Both round a VND amount, but `formatAmount` rounds to the nearest 1,000
while `Receipt` truncates — the same transaction renders two different totals
depending on the screen. This is a live correctness bug, not a style issue.

**Now**:
```ts
// formatAmount.ts
return Math.round(amount / 1000) * 1000;
// Receipt.tsx
return Math.floor(amount / 1000) * 1000;
```

**Fix**: Delete the inline copy in `Receipt.tsx`; import the single source:
```ts
import { formatAmount } from '@/utils/formatAmount';
```

**Note**: Blast radius — `impact()` shows `formatAmount` has 11 callers. Confirm
the rounding-up behavior is the intended one before consolidating; if Receipt's
truncation was deliberate, that is a separate product decision.
```

### Third occurrence → Suggestion

```markdown
#### Suggestion: Extract repeated auth-header builder (3rd copy added) [duplication]

**File**: `src/api/insurance.ts:14`
**Why**: This is the third place building the same `Authorization` + `X-Trace-Id`
header object — `banking.ts:11` and `fund.ts:9` have identical copies. A token
format change today requires editing three files and is easy to miss one.

**Now**:
```ts
const headers = { Authorization: `Bearer ${token}`, 'X-Trace-Id': traceId };
```

**Better**:
```ts
// src/api/buildAuthHeaders.ts
export const buildAuthHeaders = (token: string, traceId: string) => ({
  Authorization: `Bearer ${token}`,
  'X-Trace-Id': traceId,
});
```

**Note**: Three confirmed sites — meets the Rule of Three. Do not also fold in
the `Content-Type` header; it differs per endpoint.
```

---

## Rules

- **Count before you flag.** State the number of sites and name each `file:line`.
- **Rule of Three** — never suggest extraction at 2 copies unless they have drifted.
- **Drift = Finding, not Suggestion** — if copies already differ in a buggy way,
  it is P1 (correctness) or P2, not a style note.
- **Same reason to change** is the real test, not visual similarity.
- **Point to the original** — when new code clones existing code, cite the existing
  `file:line` (found via GitNexus `query()`), not just "this is duplicated".
- **Respect intentional copies** — test setup, domain-specific validators, and
  types-that-may-diverge are usually fine; do not DRY them up.
