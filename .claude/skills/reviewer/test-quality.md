---
name: reviewer/test-quality
description: >
  Judges the QUALITY of tests in a diff (not how to write them — that is
  test-standards.md). Loaded by reviewer agent in Phase 2. Detects assertion-free
  tests, testing implementation instead of behavior, missing coverage on impacted
  callers, weak mocks, flaky patterns, and untested edge cases. Missing tests on a
  P0-impacted path is a P1 Finding.
---

# Test Quality (Review Lens)

A passing test suite proves nothing if the tests assert nothing. The reviewer's
job is not to re-derive the test plan — it is to catch tests that give **false
confidence**, and to flag impacted code paths that ship **untested**.

> Writing tests = `test-standards.md` (tester agent). This file = *reviewing* them.
> Coverage thresholds (80% hooks/stores/utils, 70% components) come from CLAUDE.md.

---

## The checklist

Mark each: ✅ ok · ❌ problem (Finding) · — no tests in diff

### Does the test actually test?

- [ ] Every test has a meaningful assertion (not just "renders without crashing"
      for logic-bearing components)
- [ ] Assertions check **outcomes/behavior**, not internal implementation
      (no asserting on private state, call order of internal fns, or class names)
- [ ] No tautological assertions (`expect(mock).toHaveBeenCalled()` right after
      calling it manually with no logic between)
- [ ] `await` / `waitFor` used for async — no assertions that race the render

### Coverage of the change

- [ ] New exported function/hook/store has at least one test
- [ ] **Impacted callers from GitNexus `impact()` have coverage** — if a changed
      symbol has untested callers on a critical path, flag P1
- [ ] Both branches of new conditionals are tested (happy + error/empty)
- [ ] Edge cases: null/undefined, empty array, zero, large VND amount, boundary
- [ ] Error path tested (rejected promise, thrown error, 4xx/5xx)

### Mocks & isolation

- [ ] Mocks reset in `beforeEach` (no leakage between tests)
- [ ] Mocks reflect the real contract (right shape, right error type) — not a
      stub that can never match production
- [ ] No over-mocking that mocks away the very thing under test
- [ ] Realistic data (VND `1500000`, not `100`) per CLAUDE.md

### Flakiness

- [ ] No dependence on real timers / `Date.now()` without fake timers
- [ ] No fixed `setTimeout` waits (use `waitFor`/`findBy`)
- [ ] No order-dependence between tests (shared mutable module state)

---

## Severity

| Condition                                                       | Severity |
| -------------------------------------------------------------- | -------- |
| New code on payment/auth path ships with no tests              | **P1**   |
| Test asserts nothing meaningful (false green)                  | **P1**   |
| Impacted caller (from `impact()`) untested, critical path      | **P1**   |
| Only happy path tested; error/empty branch new in this PR      | **P2**   |
| Tests behavior via implementation detail (brittle, not wrong)  | **P2**   |
| Magic test data instead of realistic VND amounts               | Nit      |

---

## Worked examples

### Assertion-free test → P1

```markdown
### [P1] Test gives false confidence — asserts nothing about behavior

**File**: `src/hooks/useInterestRate.test.ts:12-16`
**Why**: The test renders the hook and only checks `result.current` is truthy —
it never verifies the *computed rate*, which is the entire purpose of the hook.
A regression that returns the wrong rate would still pass green.

**Now**:
```ts
it('computes rate', () => {
  const { result } = renderHook(() => useInterestRate(1500000, 12));
  expect(result.current).toBeTruthy();
});
```

**Fix**:
```ts
it('computes monthly interest for a 12-month term', () => {
  const { result } = renderHook(() => useInterestRate(1500000, 12));
  expect(result.current.monthly).toBe(12500); // assert the actual value
});
```

**Note**: Value `12500` is illustrative — derive the expected number from the
spec/business rule, not from running the code.
```

### Testing implementation → P2

```markdown
#### Suggestion: Assert rendered output, not internal state [testability]

**File**: `src/components/Toggle/Toggle.test.tsx:22`
**Why**: The test reaches into `instance.state.isOn` — it breaks on any internal
refactor even when behavior is unchanged, and it can't run against a hooks
rewrite. Asserting what the user sees is stable across refactors.

**Now**:
```tsx
expect(component.instance().state.isOn).toBe(true);
```

**Better**:
```tsx
expect(screen.getByRole('switch')).toBeChecked();
```
```

### Untested impacted caller → P1

```markdown
### [P1] Changed util has untested callers on the balance path

**File**: `src/utils/formatAmount.ts:8` (callers untested)
**Why**: This PR changes `formatAmount`'s rounding. GitNexus `impact()` shows 11
upstream callers; `BalanceCard` and `TransferConfirm` (both on the money path)
have no tests, so the rounding change ships unverified on user-facing totals.

**Now**: No test files touch `BalanceCard` / `TransferConfirm`.

**Fix**: Add a test asserting the displayed total for each, using a realistic
amount (e.g. `1500000`) so the rounding behavior is pinned.

**Note**: Blast radius from `impact()` — full caller list:
[BalanceCard, TransferConfirm, Receipt, …]. Prioritize the two on the money path.
```

---

## Rules

- **Coverage % is not enough** — a high-coverage suite of assertion-free tests is
  worse than honest gaps. Read the assertions.
- **Tie gaps to `impact()`** — don't ask for "more tests" generically; name the
  specific impacted, untested caller and why it matters.
- **Behavior over implementation** — flag tests coupled to internals as P2, but
  never demand a rewrite of a working test unless it's actually brittle.
- **Reviewer does not write tests** — describe the missing case; the tester agent
  implements it.
- **Respect the existing pattern** — if the project asserts a certain way
  consistently, judge against that, not a textbook ideal.
