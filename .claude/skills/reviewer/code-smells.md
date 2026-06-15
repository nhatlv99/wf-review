---
name: reviewer/code-smells
description: >
  Fowler's code smell catalog adapted for React/TypeScript review. Loaded by
  reviewer agent in Phase 2. Each smell has a detection signal, a severity, and
  a worked Now/Better example. A smell is a Suggestion ([readability]/[duplication]/
  [testability]) unless it causes a bug — then it is a Finding. Never flag a smell
  the project has documented as intentional.
---

# Code Smells (Fowler) — React / TypeScript

A smell is a *surface symptom* that usually points to a deeper design problem.
It is **not automatically a bug**. Default output type:

- Smell with no current bug → **Suggestion** (use the reason tags from
  `improvement-rules.md`)
- Smell that already causes a bug (crash, wrong result, leak) → **Finding** at the
  matching severity

> Respect project choices. If `CLAUDE.md`, an ADR, or a lint-disable comment marks
> a pattern as intentional, do not flag it.

---

## Detection table

Scan the diff for each. The "Signal" column is what you grep/read for.

| #   | Smell                       | Signal in the diff                                          | Default | Tag             |
| --- | --------------------------- | ---------------------------------------------------------- | ------- | --------------- |
| 1   | Long Function / Component   | One function > ~50 lines, or a component with > 3 `useEffect` | Suggest | `[readability]` |
| 2   | Large Class / God Hook      | Store/hook owning > ~7 unrelated state slices               | Suggest | `[testability]` |
| 3   | Long Parameter List         | > 4 positional params (esp. booleans)                      | Suggest | `[readability]` |
| 4   | Feature Envy                | Method uses another object's data more than its own         | Suggest | `[readability]` |
| 5   | Data Clumps                 | Same 3+ fields passed together everywhere                   | Suggest | `[duplication]` |
| 6   | Primitive Obsession         | `string`/`number` where a union/enum/branded type fits      | Suggest | `[reliability]` |
| 7   | Boolean Trap                | `doThing(true, false)` — unreadable at call site           | Suggest | `[readability]` |
| 8   | Shotgun Surgery             | One change forces edits across many unrelated files         | Suggest | `[duplication]` |
| 9   | Divergent Change            | One file changed for many unrelated reasons                 | Suggest | `[readability]` |
| 10  | Message Chains              | `a.b().c().d().e()` — deep coupling to shape                | Suggest | `[reliability]` |
| 11  | Flag Argument               | Param only selects which branch runs                        | Suggest | `[readability]` |
| 12  | Speculative Generality      | Abstraction/param/prop with no current caller (YAGNI)       | Suggest | `[readability]` |
| 13  | Dead Code                   | Unreachable branch, unused export, commented-out block      | **P2**  | —               |
| 14  | Comments as Deodorant       | Comment explaining *what* confusing code does               | Suggest | `[readability]` |
| 15  | Magic Number / String       | Inline literal with business meaning                        | **P2**  | —               |
| 16  | Nested Conditionals         | > 3 levels of `if`/ternary nesting                          | Suggest | `[readability]` |
| 17  | Mutable Shared State        | Module-level `let` mutated by multiple callers              | **P1**  | —               |

---

## Worked examples

### Boolean Trap → named options

```markdown
#### Suggestion: Replace boolean flags with an options object [readability]

**File**: `src/components/Modal/Modal.tsx:12`
**Why**: `openModal(true, false, true)` is unreadable at the call site — a
reader must open the signature to know which boolean is which. An options
object makes each flag self-documenting and lets callers omit defaults.

**Now**:
```ts
openModal(true, false, true);
```

**Better**:
```ts
openModal({ dismissible: true, fullScreen: false, animated: true });
```
```

### Primitive Obsession → union type

```markdown
#### Suggestion: Replace status string with a union type [reliability]

**File**: `src/store/orderStore.ts:18`
**Why**: `status: string` accepts any value — a typo like `"pendng"` compiles
and silently breaks the status switch at runtime. A union closes the set at
compile time.

**Now**:
```ts
status: string; // "pending" | "paid" | "failed"
```

**Better**:
```ts
type OrderStatus = 'pending' | 'paid' | 'failed';
status: OrderStatus;
```
```

### Long Component → extract hook

```markdown
#### Suggestion: Extract data-fetching logic into a custom hook [testability]

**File**: `src/screens/Dashboard/Dashboard.tsx:24-78`
**Why**: The component mixes three concerns (fetch, transform, render) across
54 lines with 3 `useEffect`s — none can be unit-tested without rendering the
whole screen. Extracting `useDashboardData()` makes the data logic mockable
and the component a thin renderer.

**Now**:
```tsx
function Dashboard() {
  const [data, setData] = useState(null);
  useEffect(() => { /* fetch */ }, []);
  useEffect(() => { /* transform */ }, [data]);
  useEffect(() => { /* analytics */ }, [data]);
  return <View>{/* render */}</View>;
}
```

**Better**:
```tsx
// src/hooks/useDashboardData.ts → owns fetch + transform + cleanup
function Dashboard() {
  const data = useDashboardData();
  return <View>{/* render */}</View>;
}
```

**Note**: Extract only — do not change the fetch/transform behavior in this PR.
```

---

## Rules

- **Smell ≠ bug.** Default to Suggestion. Promote to a Finding only when you can
  name the concrete bug it causes (crash, wrong value, leak, race).
- **One smell per suggestion.** Do not bundle "long + nested + magic numbers"
  into one entry — each gets its own line so the author can accept individually.
- **Cite the count.** For Shotgun Surgery / Data Clumps / Duplication, state how
  many sites are affected (use GitNexus `impact()` if it crosses files).
- **YAGNI guards Speculative Generality** — if there is no current second caller,
  the abstraction is the smell, not the duplication.
- **Never invent a refactor target** the codebase doesn't already support — derive
  the destination from `code-placement.md`.
