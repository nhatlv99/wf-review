---
name: reviewer/memory-resource-leaks
description: >
  Concrete checklist for memory and resource leaks in React / React Native / TS.
  Loaded by reviewer agent in Phase 2. Covers useEffect cleanup, event listeners,
  timers, subscriptions, observers, AbortController, and setState-after-unmount.
  A missing cleanup that runs on a mounting/unmounting path is a P1 Finding; a
  leak on a hot or long-lived screen is P0.
---

# Memory & Resource Leaks

Every resource acquired in a component or hook must be released when it unmounts
or its dependencies change. The CLAUDE.md rule is absolute:

> **Every `useEffect` must have cleanup. Every async op must have error handling.**

A leak rarely crashes immediately — it degrades the app over a session
(growing memory, duplicate listeners firing N times, "setState on unmounted
component" warnings). On React Native, leaks survive navigation and accumulate.

---

## The checklist — every item, every diff

Mark each: ✅ ok · ❌ missing (Finding) · — not present in diff

### useEffect

- [ ] Every `useEffect` that subscribes/opens/schedules returns a cleanup function
- [ ] Cleanup actually undoes what the effect did (symmetric add/remove)
- [ ] Dependency array is correct — no stale closures, no missing deps
- [ ] No `async` directly on the effect callback (`useEffect(async () => …)` —
      breaks cleanup; use an inner async fn + AbortController)

### Event listeners

- [ ] `addEventListener` paired with `removeEventListener` (same fn reference)
- [ ] RN: `DeviceEventEmitter` / `AppState` / `Keyboard` / `Linking` subscriptions
      stored and `.remove()`d in cleanup
- [ ] `postMessage` handlers removed on unmount (and check `event.origin`)

### Timers & animation

- [ ] `setTimeout` / `setInterval` cleared with `clearTimeout` / `clearInterval`
- [ ] `requestAnimationFrame` cancelled with `cancelAnimationFrame`
- [ ] RN `Animated` loops stopped; `InteractionManager` handles cancelled

### Observers & subscriptions

- [ ] `IntersectionObserver` / `ResizeObserver` / `MutationObserver` `.disconnect()`ed
- [ ] Zustand/RxJS/event-bus subscriptions unsubscribed
- [ ] WebSocket / EventSource closed

### Async & fetch

- [ ] In-flight `fetch`/axios aborted via `AbortController` on unmount/dep-change
- [ ] No `setState` after `await` without an `isMounted`/`signal.aborted` guard
- [ ] Promise chains have `.catch` (no unhandled rejection on a torn-down component)

---

## Severity

| Condition                                                       | Severity |
| -------------------------------------------------------------- | -------- |
| Leak on a long-lived / hot screen (Home, list with scroll)     | **P0**   |
| Listener/timer/subscription added with no cleanup              | **P1**   |
| `setState` after async with no unmount guard                   | **P1**   |
| Cleanup present but asymmetric (removes wrong thing)           | **P1**   |
| Missing dep causing stale closure (no leak, but wrong value)  | **P2**   |

---

## Worked examples

### Listener without cleanup → P1

```markdown
### [P1] Keyboard listener added without removal leaks across navigation

**File**: `src/screens/Transfer/Transfer.tsx:28`
**Why**: `Keyboard.addListener` returns a subscription that is never removed —
every time the user enters and leaves this screen a new listener accumulates,
so the `keyboardDidShow` handler fires N times after N visits, mis-positioning
the input and growing memory.

**Now**:
```tsx
useEffect(() => {
  Keyboard.addListener('keyboardDidShow', onShow);
}, []);
```

**Fix**:
```tsx
useEffect(() => {
  const sub = Keyboard.addListener('keyboardDidShow', onShow);
  return () => sub.remove();
}, []);
```

**Note**: Only add the cleanup — `onShow` itself is unchanged.
```

### setState after await → P1

```markdown
### [P1] setState after await runs on unmounted component

**File**: `src/hooks/useBalance.ts:14-19`
**Why**: If the user navigates away before `fetchBalance()` resolves, `setBalance`
fires on an unmounted component — React logs a warning and, with an AbortController
missing, the network request also keeps running. Per CLAUDE.md every async op needs
an abort path.

**Now**:
```ts
useEffect(() => {
  fetchBalance().then(setBalance);
}, []);
```

**Fix**:
```ts
useEffect(() => {
  const controller = new AbortController();
  fetchBalance({ signal: controller.signal })
    .then((b) => { if (!controller.signal.aborted) setBalance(b); })
    .catch((e) => { if (!controller.signal.aborted) reportError(e); });
  return () => controller.abort();
}, []);
```

**Note**: `fetchBalance` must forward `signal` to axios/fetch. If it does not,
that is a prerequisite change — flag it but keep the guard here.
```

---

## Rules

- **No silent skip.** If a `useEffect` in the diff has no cleanup, you must either
  flag it or explicitly note why none is needed (pure computation, no subscription).
- **Symmetric pairs.** For every acquire in the diff, point to its release. If the
  release is elsewhere, cite that `file:line`.
- **Hot screens escalate.** A leak on Home/list/long-lived screens is P0 — name the
  screen and why it is long-lived.
- **AbortController is the project default** for fetch cleanup (per CLAUDE.md) —
  suggest it, not an `isMounted` boolean, unless the API can't take a signal.
- **Don't over-flag.** A `useEffect` that only reads/derives state needs no cleanup;
  do not demand one.
