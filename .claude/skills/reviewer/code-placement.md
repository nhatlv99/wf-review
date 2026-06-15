---
name: reviewer/code-placement
description: >
  Guides the reviewer on how to determine correct file/function placement
  by reading the actual codebase structure via GitNexus — not by assuming
  a convention. Loaded by reviewer agent in Phase 2 alongside the lang skill.
  Used when reviewing whether new code is placed in the right folder/layer.
---

# Code Placement Rules

Never assume a folder convention. Always derive it from the codebase first.

---

## Step 1 — Map the codebase via GitNexus

Run these before reviewing any placement decision:

```
context({ name: "__project__" })
```

Records: cluster names, folder boundaries, layer separation.

```
context({ name: "__structure__" })
```

Records: which folders own which responsibilities.

For each **new file** introduced in the diff:

```
context({ name: "NewComponent" })
context({ name: "newUtilFunction" })
```

Asks: which cluster does this symbol naturally belong to? Who calls it?
Who does it call?

For each **existing similar symbol** to understand where it lives:

```
impact({ target: "SimilarExistingFunction", direction: "downstream" })
```

Finds: which layer/folder similar code currently lives in.

---

## Step 2 — Derive the actual convention

After running GitNexus, answer these questions from the results:

| Question                           | How to answer                             |
| ---------------------------------- | ----------------------------------------- |
| What are the top-level clusters?   | From `context(__project__)` cluster list  |
| What folder owns UI rendering?     | Find where existing components live       |
| What folder owns business logic?   | Find where existing services/hooks live   |
| What folder owns data fetching?    | Find where existing API calls live        |
| What folder owns shared utilities? | Find where existing utils/helpers live    |
| What folder owns types?            | Find where existing interfaces/types live |

Write a short summary before flagging anything:

```
Derived structure from GitNexus:
- UI layer:        src/components/ (presentational) · src/app/ (Next.js pages)
- Business logic:  src/features/{feature}/hooks/ · src/features/{feature}/store/
- Data fetching:   src/features/{feature}/api/ · src/services/
- Shared utils:    src/lib/ · src/utils/
- Types:           src/types/ · co-located in src/features/{feature}/types.ts
- Constants:       src/constants/ · co-located near usage
```

---

## Step 3 — Check placement of changed/new code

For each new file or moved file in the diff, check against the derived structure:

### What belongs where (TypeScript / React / Next.js)

Derive from codebase first, then use this as a reference frame:

| Code type                                               | Likely home                                 | Wrong placement signal            |
| ------------------------------------------------------- | ------------------------------------------- | --------------------------------- |
| Presentational component (no logic, only renders props) | `components/` or `features/{f}/components/` | Logic inside, or in `utils/`      |
| Smart component (owns state, calls hooks)               | `features/{feature}/`                       | In generic `components/`          |
| Custom hook (reusable stateful logic)                   | `features/{feature}/hooks/` or `hooks/`     | Inside a component file           |
| API call / data fetching                                | `features/{feature}/api/` or `services/`    | Inside a component or hook        |
| Business logic (pure functions, transforms)             | `features/{feature}/utils/` or `lib/`       | Inside a component                |
| Shared utility (no domain knowledge)                    | `lib/` or `utils/`                          | Inside a feature folder           |
| TypeScript types / interfaces                           | Co-located with usage or `types/`           | Scattered across unrelated files  |
| Constants / config values                               | `constants/` or co-located                  | Magic values inline in components |
| Next.js page / route handler                            | `app/` or `pages/`                          | Anywhere else                     |
| Server action (Next.js)                                 | `app/` alongside the page, or `actions/`    | Mixed into client components      |

### Red flags to flag as P2

Flag placement issues as **P2** unless they cause a runtime or security
problem (e.g. server-only code imported into a client component → P1).

````markdown
### [P2] Business logic placed inside presentational component

**File**: `src/components/UserCard.tsx:18-34`
**Why**: `calculateDiscount()` contains domain logic — it transforms
raw pricing data and applies business rules. GitNexus shows all similar
transforms live in `src/features/pricing/utils/`. Placing it here
couples the component to business rules, making both harder to test
and reuse independently.

**Now**:

```tsx
// Inside UserCard.tsx
function calculateDiscount(price: number, tier: string) {
  // 15 lines of business logic
}
```
````

**Fix**:

```tsx
// Move to: src/features/pricing/utils/calculateDiscount.ts
// Import in UserCard:
import { calculateDiscount } from '@/features/pricing/utils/calculateDiscount';
```

**Note**: Do not refactor the function itself — only move it. Verify
import path matches the alias defined in tsconfig.json (`@/`).

````

---

## Step 4 — Cross-boundary imports

Flag when a file imports across a boundary it should not cross.

### Boundaries to check (derive from GitNexus cluster map)

| Import direction | Allowed? | Why |
|-----------------|----------|-----|
| `components/` → `features/{f}/` | ✅ | Components consume feature logic |
| `features/{f}/` → `components/` | ⚠️ | Only for shared UI primitives |
| `features/{f}/` → `features/{g}/` | ❌ usually | Cross-feature coupling — flag P2 |
| `lib/` or `utils/` → `features/` | ❌ | Shared utils must not depend on features |
| Client component → server-only module | ❌ P1 | Runtime error in Next.js |
| `app/` page → deep feature internals | ⚠️ | Should go through feature's public API |

Cross-feature import finding format:

```markdown
### [P2] Cross-feature import couples two independent domains

**File**: `src/features/checkout/hooks/useCheckout.ts:3`
**Why**: `useCheckout` imports `useUserTier` directly from
`src/features/membership/hooks/` — GitNexus shows these are separate
clusters with no documented dependency. If membership changes its
internal API, checkout breaks silently.

**Now**:
```ts
import { useUserTier } from '@/features/membership/hooks/useUserTier';
````

**Fix**: Expose what checkout needs through membership's public API:

```ts
// src/features/membership/index.ts  ← membership's public surface
export { useUserTier } from './hooks/useUserTier';

// Then in checkout:
import { useUserTier } from '@/features/membership';
```

**Note**: Only add the export — do not refactor membership internals
in this PR.

```

---

## Rules

- **Never flag placement without running GitNexus first** — what looks
  wrong may be intentional in this codebase
- **Derive before judging** — always write the derived structure summary
  before any placement finding
- **P2 by default** — wrong placement is almost never a blocker unless
  it causes a runtime error (server/client boundary) or security issue
- **One move at a time** — suggest moving only the code in the diff,
  never suggest a broader reorganization in the same finding
- **Respect co-location** — if the project consistently co-locates types,
  utils, and tests next to their feature, don't flag that as wrong
- **Flag the import, not just the file** — a misplaced file often has
  downstream import consequences; note both
```
