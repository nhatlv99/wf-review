---
name: reviewer/improvement-rules
description: >
  Defines the exact format for findings (P0/P1/P2) and improvement suggestions
  in code review output. Loaded by reviewer agent in Phase 2. Governs how to
  write WHY explanations, YAGNI notes, blast radius references, before/after
  code, and reason tags. Every finding and suggestion must follow these templates.
---

# Finding and Suggestion Rules

Two distinct output types. Use the right template for each.

---

## Part 1 — Findings (P0 / P1 / P2)

A finding is a **problem that must or should be fixed**. It has a severity,
a root cause, and a concrete fix.

### Finding format — mandatory, no exceptions

> **READABILITY RULE — non-negotiable.** Every field below is its own block,
> separated by a **blank line**. Markdown collapses single newlines, so fields
> written on consecutive lines render as one mashed paragraph. NEVER do that.
> Use the exact field labels `**File:**`, `**Why:**`, `**Now**`, `**Fix**`,
> `**Note:**` — do not invent `Root cause:` / `Current code:` variants.

````markdown
### 🟡 P1-1 · {Short imperative title}

- **File:** `path/to/file.ext:42`
- **Why:** {Root cause sentence} — {consequence if not fixed}.

**Now**

```{lang}
// exact problematic code from the diff
```

**Fix**

```{lang}
// corrected code that follows project conventions
```

> **Note:** {One of: YAGNI caveat · blast radius context · scope limit · why
> the fix is intentionally minimal}
````

Severity badge in the header: `🔴 P0` · `🟡 P1` · `🟢 P2`. Number findings per
severity (`P1-1`, `P1-2`, `P2-1`…) so the Required-actions list can reference them.

#### ❌ Wrong — fields run together (renders as one unreadable blob)

```markdown
**P1-1 — useTopFund swallows errors**
`src/hooks/useTopFund.ts:26-28`
Root cause: empty catch. Consequence: silent failure.
Current code:
...
Fix:
...
Note: scoped to this hook.
```

This is exactly the layout to avoid: no `###` header, no blank lines between
fields, improvised `Root cause:`/`Current code:` labels. Always use the
canonical block format above.

### Rules for each field

**Title** — imperative, specific, under 10 words.
Good: `Unguarded null access on user.address.city`
Bad: `Fix null issue` / `Improve error handling`

**File** — always `path/to/file:line`. If the problem spans lines: `file:12-28`.
Never omit the line number.

**Why** — two parts joined by `—`:
1. Root cause: what is structurally wrong and why it happens
2. Consequence: what breaks, when, and for whom

Good: `fetch() result used without .ok check — a 4xx/5xx response silently
returns undefined data, causing a crash on the next line in production.`

Bad: `This can cause errors.` / `Missing error handling.`

**Now** — copy the exact lines from the diff. Do not paraphrase or simplify.
Show enough context (±2 lines) for the author to locate it instantly.

**Fix** — the corrected version following project conventions.
Keep scope identical to the problem — do not refactor surrounding code.
If the fix requires a decision (e.g. which error type to throw), note it
in the **Note** field instead of inventing a choice.

**Note** — always include one of:
- YAGNI: `Fix is intentionally minimal — don't add retry logic unless
  the team decides to handle it centrally.`
- Blast radius: `impact() found 7 callers — all pass through this path.
  Verify each after fixing: [list from impact()]`
- Scope: `Only fix the null guard here; the broader data-fetching pattern
  is a separate P2 concern.`
- Clean confirmation: `No further changes needed beyond this line.`

### Blast radius findings

When a P0 or P1 comes from GitNexus `impact()` results, add the caller list:

```markdown
### [P0] Breaking change: processPayment signature drops required `currency` param

**File**: `src/services/payment.ts:34`
**Why**: `currency` was a required second argument — removing it returns
`undefined` in all 9 callers, silently corrupting every transaction amount.

**Now**:
```ts
export function processPayment(amount: number) {
````

**Fix**:

```ts
export function processPayment(amount: number, currency: string) {
```

**Note**: Blast radius — impact() found 9 upstream callers:
`CheckoutFlow`, `RetryHandler`, `WebhookProcessor`, `AdminRefund`,
`SubscriptionRenewal`, `MobileCheckout`, `B2BInvoice`, `TestHarness`, `E2EFixture`.
All must be verified after this fix. `TestHarness` and `E2EFixture` have no
production coverage — treat as untested P1.

````

### Priority rules

**P0 — Block merge.** Document all P0s completely before writing any P1.
On PRs with 3+ P0s, skip P2 entirely — author fixes blockers first.

**P1 — Should fix before merge.** If author disagrees, they must document
the accepted risk in a PR comment. Do not soften P1s to P2 to avoid conflict.

**P2 — Note for author, will not block.** Keep P2 findings brief — one
paragraph max. If you catch yourself writing a long P2, ask whether it's
actually a P1 or should be a Suggestion instead.

---

## Part 2 — Improvement Suggestions

A suggestion is **not a bug**. It is a better way to write code that is
already correct. Suggestions go in a separate `## Suggestions` section,
never mixed into Findings.

### Suggestion format

```markdown
#### Suggestion: {Short title} [{reason-tag}]

**File**: `path/to/file.ext:10-28`
**Why**: {The specific benefit — one sentence with a concrete reason,
not "this is cleaner".}

**Now**:
```{lang}
// current correct code
````

**Better**:

```{lang}
// improved version
```

**Note**: {Optional — YAGNI caveat or scope limit if the improvement could
be over-applied. Omit if not needed.}

````

### Reason tags — use exactly one per suggestion

| Tag | Use when the fix… | Evidence to cite |
|-----|--------------------|-----------------|
| `[readability]` | Reduces the cognitive steps to understand intent | Name the specific friction removed |
| `[reliability]` | Eliminates a class of future breakage | Name the specific edge case closed |
| `[performance]` | Measurably reduces time or memory | State where the gain occurs |
| `[testability]` | Removes a hidden dependency or side effect | Name what becomes mockable/isolatable |
| `[idiomatic]` | Aligns with documented language/framework best practice | Cite the standard (e.g. "Go 1.13 errors", "React docs on keys") |
| `[duplication]` | Removes logic that must be kept in sync across N sites | State how many sites and the sync risk |

**Do not invent a tag.** If none of the six fit, the suggestion is probably
stylistic — drop it.

### Rules for suggestions

1. **Show before/after** — always exact code, never pseudocode
2. **One reason tag** — if two tags feel right, pick the more important one
3. **Cite the evidence** — the Why must name the specific benefit, not
   describe it abstractly. "Reduces scan time from 3 steps to 1" beats
   "makes it easier to read"
4. **Same scope as the original** — do not expand the fix to surrounding code
5. **Respect project choices** — if the project disabled a lint rule or
   documented a pattern as intentional, do not suggest reversing it
6. **YAGNI** — do not suggest abstractions "for future flexibility". If there
   is no current use case, do not suggest the abstraction

### Worked examples

#### JS/TS [readability]

```markdown
#### Suggestion: Replace four-part null-guard chain with optional chaining [readability]

**File**: `src/utils/user.ts:14-17`
**Why**: The ternary chain requires 4 left-to-right scans to find the
returned value; optional chaining surfaces it in 1.

**Now**:
```ts
const city = user && user.address && user.address.city
  ? user.address.city
  : null;
````

**Better**:

```ts
const city = user?.address?.city ?? null;
```

````

#### Go [idiomatic]

```markdown
#### Suggestion: Use errors.As instead of type assertion for error inspection [idiomatic]

**File**: `internal/handler/order.go:88`
**Why**: Type assertion silently fails when the error is wrapped with
`fmt.Errorf("...: %w", err)`; `errors.As` unwraps the chain correctly —
this is the Go standard since 1.13 (https://pkg.go.dev/errors#As).

**Now**:
```go
if e, ok := err.(*NotFoundError); ok {
    // ...
}
````

**Better**:

```go
var notFound *NotFoundError
if errors.As(err, &notFound) {
    // ...
}
```

````

#### Python [reliability]

```markdown
#### Suggestion: Replace mutable default argument with None sentinel [reliability]

**File**: `src/services/cart.py:23`
**Why**: Python evaluates default arguments once at definition time —
the same list object is shared across all calls, so values accumulate
silently between invocations. The None sentinel closes this class of bug
entirely.

**Now**:
```python
def add_items(items=[]):
    items.append(new_item)
    return items
````

**Better**:

```python
def add_items(items=None):
    if items is None:
        items = []
    items.append(new_item)
    return items
```

````

#### Java [testability]

```markdown
#### Suggestion: Inject Clock instead of calling Instant.now() directly [testability]

**File**: `src/main/java/com/app/service/OrderService.java:55`
**Why**: `Instant.now()` is a hidden static dependency — unit tests cannot
control time without PowerMock or similar. An injected `Clock` makes the
dependency explicit, mockable with `Clock.fixed(...)`, and removes the
need for any mocking framework.

**Now**:
```java
Order order = new Order(Instant.now());
````

**Better**:

```java
// Inject: OrderService(Clock clock) { this.clock = clock; }
Order order = new Order(clock.instant());
```

**Note**: Only change the construction site and constructor signature —
do not refactor callers in this PR.

````

#### React [reliability]

```markdown
#### Suggestion: Extract stable callback ref instead of inline arrow in JSX [reliability]

**File**: `src/components/ItemList.tsx:31`
**Why**: The inline arrow creates a new function reference on every render,
defeating React.memo on `<Item>` and causing every item to re-render when
the parent state changes — even when item data is unchanged.

**Now**:
```tsx
<Item key={item.id} onClick={() => handleSelect(item.id)} />
````

**Better**:

```tsx
const handleSelectItem = useCallback((id: string) => handleSelect(id), [handleSelect]);

<Item key={item.id} onClick={handleSelectItem} />;
```

**Note**: Only apply if `<Item>` is wrapped in `React.memo`; otherwise
the inline arrow has no measurable cost and this suggestion is premature.

```

```
