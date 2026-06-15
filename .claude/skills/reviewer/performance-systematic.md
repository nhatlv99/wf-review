---
name: reviewer/performance-systematic
description: >
  Systematic performance review across four layers — render, algorithmic, network,
  and bundle — instead of scattered one-off notes. Loaded by reviewer agent in
  Phase 2. Each finding must state WHERE the cost occurs and WHEN it bites (per
  render / per item / per request). Performance is a P2 note unless it is on a hot
  path or scales with user data — then P1.
---

# Performance (Systematic)

Performance review fails when it is a grab-bag of "add useMemo here". Work through
**four layers in order** and, for every finding, answer: *where does the cost
occur, and how does it scale?* A cost that is O(1) and off the hot path is not a
finding. A cost that grows with list size, render frequency, or request count is.

> React-specific micro-rules (index-as-key, inline arrows, memoize) also live in
> `fe-review-standards.md`. This file adds the *method* and the non-React layers.

---

## Layer 1 — Render (React / RN)

- [ ] No new object/array/function literal in JSX props passed to memoized children
      (defeats `React.memo`) — see `improvement-rules.md` React example
- [ ] Expensive derived values wrapped in `useMemo` (and the dep array is right)
- [ ] Callbacks to children wrapped in `useCallback` only when the child is memoized
- [ ] Zustand reads use **selectors**, not the whole-store hook (`useStore((s) => s.x)`)
- [ ] No `setState` in render body / effect-without-deps causing render loops
- [ ] Long lists virtualized (`FlatList`/`FlashList`/windowing), not `.map` over 100s
- [ ] Stable `key` (entity id), never array index, in dynamic lists

## Layer 2 — Algorithmic

- [ ] No O(n²) where O(n) is easy (nested `.find`/`.includes` over the same array —
      build a `Map`/`Set` once)
- [ ] No repeated work inside a loop that is loop-invariant (hoist it out)
- [ ] No unbounded growth (caches/arrays/maps that never evict)
- [ ] Sorting/filtering large arrays not redone on every render (memoize)

## Layer 3 — Network

- [ ] No request waterfall — independent calls parallelized (`Promise.all`,
      see `concurrency-async.md`)
- [ ] No N+1 fan-out (one request per list item) — batch it
- [ ] Pagination / lazy-load for large collections; no "fetch everything"
- [ ] Caching/dedup for repeated identical requests within a screen
- [ ] Payload trimmed — not over-fetching fields the screen never uses

## Layer 4 — Bundle (web / module federation)

- [ ] Heavy or rarely-used modules code-split / lazy-imported, not in the main chunk
- [ ] No accidental import of a whole library for one helper (`import { x }`, not
      `import _ from 'lodash'`)
- [ ] No large static asset/JSON imported into a hot module
- [ ] New federated remote doesn't pull a duplicate of a shared singleton dep

---

## Severity

| Condition                                                  | Severity |
| --------------------------------------------------------- | -------- |
| Cost scales with user data on a hot path (list/Home/feed) | **P1**   |
| Whole-store Zustand subscription on a frequently-updated store | **P1** |
| Request waterfall / N+1 on a user-facing screen           | **P1**   |
| O(n²) on a bounded-but-growing array                      | **P2**   |
| Missing memo with no measured/obvious cost                | Nit / Suggestion |

> **Do not flag premature optimization.** Per CLAUDE.md/YAGNI, a missing `useMemo`
> on a cheap computation off the hot path is **not** a finding. State the concrete
> cost or drop it.

---

## Worked examples

### Whole-store subscription → P1

```markdown
### [P1] Component subscribes to entire store, re-renders on unrelated updates

**File**: `src/components/PrioritizeMMFCard/index.tsx:34`
**Why**: `appStore()` with no selector subscribes the component to every store
field — it re-renders on each `homeTab` and `abTesting` change even though it
reads neither. On Home (high update frequency) this is wasted render work on a
visible card.

**Now**:
```ts
const { userSegment } = appStore();
```

**Fix**:
```ts
const userSegment = appStore((s) => s.userSegment);
```

**Note**: Selector returns a stable primitive/reference, so the component
re-renders only when `userSegment` actually changes.
```

### O(n²) lookup → P2

```markdown
#### Suggestion: Build a Set once instead of .includes in a loop [performance]

**File**: `src/utils/reconcile.ts:18-22`
**Why**: `selectedIds.includes(tx.id)` runs for every transaction, and `.includes`
is O(n) — for a 500-item list this is 250k comparisons per pass. A `Set` lookup
is O(1), making the whole pass O(n).

**Now**:
```ts
const result = txs.filter((tx) => selectedIds.includes(tx.id));
```

**Better**:
```ts
const selected = new Set(selectedIds);
const result = txs.filter((tx) => selected.has(tx.id));
```

**Note**: Only worth it because the list can reach hundreds; for a handful of
items `.includes` is fine and this would be premature.
```

---

## Rules

- **Walk the four layers in order** — render → algorithmic → network → bundle. Note
  in the report which layers you checked so gaps are visible.
- **Quantify the cost.** Every finding states where it happens and how it scales
  ("per render", "× list length", "× request count"). No quantification → drop it.
- **Hot path or it-scales = P1; otherwise P2/Suggestion.** Name the hot path.
- **YAGNI applies to perf too** — never suggest memoization without a concrete cost.
- **Selectors are the Zustand default** in this project — flag whole-store reads on
  frequently-updated stores.
- **Measure-don't-guess caveat** — if a fix's benefit is uncertain, say so in the
  Note rather than asserting a speedup.
