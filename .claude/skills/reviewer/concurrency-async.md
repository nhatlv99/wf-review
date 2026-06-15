---
name: reviewer/concurrency-async
description: >
  Universal concurrency & async review — applies to any stack, not just Go/Rust.
  Loaded by reviewer agent in Phase 2. Covers race conditions, await-in-loop,
  unhandled rejections, Promise.all vs sequential, stale closures, double-submit,
  request ordering / last-write-wins, and shared mutable state. A race on a
  payment/auth path is P0; an unhandled rejection or ordering bug is P1.
---

# Concurrency & Async

Concurrency bugs are timing-dependent — they pass in review and fail in production
under load or slow networks. Reason about *interleavings*, not just the happy path:
"what if this resolves second?", "what if the user taps twice?", "what if two
effects run before the first finishes?"

---

## The checklist

Mark each: ✅ ok · ❌ bug (Finding) · — n/a

### Ordering & races

- [ ] Out-of-order async responses handled (last-write-wins via request id / abort)
- [ ] No read-modify-write on shared state across an `await` (the value can change
      while suspended — capture or re-read inside the continuation)
- [ ] Search/autocomplete cancels the previous request before firing the next
- [ ] Two effects/handlers that touch the same state can't corrupt each other

### Promises

- [ ] Every Promise has a terminal `.catch` or is inside `try/catch` (no unhandled
      rejection)
- [ ] Independent awaits run with `Promise.all`, not sequentially (perf)
- [ ] Dependent awaits stay sequential (no fake `Promise.all` on dependent calls)
- [ ] `Promise.all` failure mode considered — one rejection rejects all; use
      `Promise.allSettled` when partial success is valid
- [ ] No floating promise (`doAsync();` with no await/catch where the result matters)

### User-triggered concurrency

- [ ] Submit / pay / transfer buttons disabled or guarded against double-tap
- [ ] Idempotency for money-moving actions (request id / disable until settled)
- [ ] Debounce/throttle on rapid-fire inputs that trigger network calls

### Loops & batching

- [ ] No `await` inside a `for`/`map` loop when calls are independent (serializes
      N requests — use `Promise.all(items.map(...))`)
- [ ] Unbounded `Promise.all` over a large array is chunked (avoid 1000 parallel
      requests)

### Closures & state

- [ ] No stale closure reading old state/props inside an async callback
- [ ] `useEffect` cleanup aborts in-flight work before the next run (see
      `memory-resource-leaks.md`)

---

## Severity

| Condition                                                | Severity |
| -------------------------------------------------------- | -------- |
| Race on payment/auth/transfer path                       | **P0**   |
| Double-submit on a money-moving action                   | **P0**   |
| Out-of-order response shows wrong data (last-write lost) | **P1**   |
| Unhandled promise rejection                              | **P1**   |
| Sequential awaits that should be parallel (slow UX)      | **P2**   |

---

## Worked examples

### Stale read across await → P1

```markdown
### [P1] Read-modify-write across await loses concurrent updates

**File**: `src/store/cartStore.ts:30-34`
**Why**: `count` is read before the `await`, then written after. If a second
`addItem` runs while the first is suspended on the network call, both write
`count + 1` based on the same stale value — one increment is silently lost
(lost-update race).

**Now**:
```ts
const count = get().items.length;
await api.addItem(item);
set({ items: [...get().items, item], total: count + 1 });
```

**Fix**:
```ts
await api.addItem(item);
set((state) => ({ items: [...state.items, item], total: state.items.length + 1 }));
```

**Note**: The functional `set` re-reads state at commit time, closing the race.
Do not also add a mutex — Zustand's functional update is sufficient here.
```

### await-in-loop → P2

```markdown
#### Suggestion: Parallelize independent requests in the loop [performance]

**File**: `src/api/portfolio.ts:18-22`
**Why**: Each `getQuote` is awaited in sequence, so 10 symbols take ~10× the
latency of one request. The calls are independent — they can run concurrently.

**Now**:
```ts
const quotes = [];
for (const symbol of symbols) {
  quotes.push(await getQuote(symbol));
}
```

**Better**:
```ts
const quotes = await Promise.all(symbols.map((s) => getQuote(s)));
```

**Note**: If `symbols` can be large (> ~50), chunk it to avoid flooding the API —
otherwise leave as-is.
```

### Double-submit → P0

```markdown
### [P0] Transfer button allows double-submit — duplicate transactions

**File**: `src/screens/Transfer/Transfer.tsx:54`
**Why**: `onPress` calls `submitTransfer()` with no guard. A double-tap (common
on slow networks before the spinner appears) fires two transfers — the user is
debited twice. Money-moving actions must be idempotent or guarded.

**Now**:
```tsx
<Button onPress={() => submitTransfer(payload)} />
```

**Fix**:
```tsx
const [submitting, setSubmitting] = useState(false);
const onPress = async () => {
  if (submitting) return;
  setSubmitting(true);
  try { await submitTransfer(payload); }
  catch (e) { reportError(e); }
  finally { setSubmitting(false); }
};
<Button disabled={submitting} onPress={onPress} />
```

**Note**: Client guard is necessary but not sufficient — confirm the backend
accepts an idempotency key. If it does not, escalate to the backend team; the
client guard still ships.
```

---

## Rules

- **Reason about interleavings**, not the happy path. State the bad interleaving
  explicitly in the Why ("if B resolves before A…").
- **Money paths are P0.** Any race, double-submit, or lost-update on payment/auth/
  transfer blocks merge.
- **Parallel for independent, sequential for dependent** — flag both directions
  (needless serial = P2; fake-parallel on dependent calls = P1 correctness).
- **No floating promises** where the result matters — every async path terminates
  in await+handle or `.catch`.
- **Don't demand mutexes** in single-threaded JS — the fix is usually a functional
  state update, an abort, or a submit guard. Reserve heavier patterns for real
  shared-worker/native concurrency.
