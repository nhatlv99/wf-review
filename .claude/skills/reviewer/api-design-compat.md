---
name: reviewer/api-design-compat
description: >
  Reviews public-surface and backward-compatibility risk — exported function/hook/
  component signature changes, prop renames/removals, store shape changes, API
  response contract changes, and event/deeplink contracts. Loaded by reviewer agent
  in Phase 2. Uses GitNexus impact() to find every caller before judging a breaking
  change. A breaking change with live callers and no migration is P0.
---

# API Design & Backward Compatibility

The "API" here is every **public surface** other code depends on: exported
functions, hooks, components and their props, Zustand store shapes, API request/
response contracts, and cross-module event/postMessage/deeplink formats. In a
micro-frontend (module federation) app, a remote's exported surface is consumed by
hosts you may not see in this diff — so **`impact()` is mandatory** before judging.

> CLAUDE.md: *"Backward compatible — never break existing flows, especially
> payment-critical paths."* That makes silent breaking changes a blocker, not a style note.

---

## What counts as a breaking change

| Surface             | Breaking change                                                  |
| ------------------- | --------------------------------------------------------------- |
| Function / hook     | Remove/reorder/retype a param; make optional param required; change return shape |
| Component           | Remove/rename a prop; make optional prop required; change a callback signature |
| Zustand store       | Rename/remove a field; change a field's type; change a setter signature |
| API contract        | Remove/rename a response field; tighten a request validation; change status semantics |
| Event / deeplink    | Change message shape, event name, or deeplink param keys         |
| Enum / union        | Remove a member that callers switch on                          |
| Exported type       | Remove/narrow a field other modules consume                     |

A change is **safe (additive)** when it only *adds* optional params, optional
props, new fields, or new union members — existing callers keep compiling and
behaving.

---

## Procedure — never judge without the caller list

For every changed exported symbol in the diff:

```
impact({ target: "symbol", direction: "upstream", minConfidence: 0.8 })
context({ name: "symbol" })
```

Then classify:

| Result                                                  | Severity |
| ------------------------------------------------------ | -------- |
| Breaking change + ≥1 live caller + no migration         | **P0**   |
| Breaking change on auth/payment/transfer surface        | **P0**   |
| Breaking change + callers exist but all updated in diff  | **P1** (verify each) |
| Breaking change on a federated/remote export            | **P1+** (host may be out-of-repo — flag explicitly) |
| Additive change                                         | OK (note it's additive) |
| Required→optional, new optional param                   | OK (additive) |

---

## Worked example

```markdown
### [P0] Hook return shape change breaks all consumers

**File**: `src/hooks/useUserSegments.ts:12`
**Why**: The hook used to return `{ isInSegment }`; this PR returns a bare
boolean. GitNexus `impact()` shows 6 upstream callers that destructure
`{ isInSegment }` — all 6 now read `undefined` and silently treat every user as
out-of-segment, changing what cards render on Home. None are updated in this diff.

**Now**:
```ts
return isInSegment; // was: return { isInSegment };
```

**Fix**: Either keep the object shape, or update all 6 callers in this PR:
```ts
return { isInSegment };
```

**Note**: Blast radius — `impact()` callers: `HomeInsuranceCard`,
`NonDepositBanner`, `PackageContent`, `MMFCard`, `SegmentGate`, `useHomeLayout`.
Two are on the Home render path. If the new shape is intended, all six must be
migrated and tested in the same PR — a split migration breaks Home in between.
```

---

## API contract & versioning notes

- **Tightening request validation is breaking** — an input that used to be
  accepted now 400s. Flag it; existing clients in the wild may still send it.
- **Removing/renaming a response field is breaking** even if "nobody uses it" —
  prove it with `impact()`/`query()` before assuming.
- **Deeplink/event param keys are a contract** — renaming `zpa`→`zaloPayApp`
  breaks any external link already issued. Treat like an API field.
- **Prefer additive + deprecate** over rename-in-place: add the new field/param,
  keep the old working, mark it deprecated, remove in a later release.

---

## Rules

- **No breaking-change verdict without `impact()`.** The caller list is the
  evidence — paste it in the Note.
- **Federated/remote exports escalate.** If the changed export is a module-
  federation remote, hosts may live outside this repo — flag that the blast radius
  is *underestimated*, never "no callers found = safe".
- **Additive is fine** — explicitly say so; do not invent compat findings for
  purely additive changes (that's YAGNI in reverse).
- **Split migrations are P0** — if callers must change with the symbol but only
  some are updated, the in-between state is broken; require all-in-one-PR or a
  compat shim.
- **Payment/auth surfaces** get the strictest reading — backward compatibility
  there is non-negotiable per CLAUDE.md.
