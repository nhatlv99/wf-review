---
name: reviewer/accessibility-a11y
description: >
  Frontend accessibility review for React Native and React (web). Loaded by
  reviewer agent in Phase 2 ONLY for UI diffs (components/screens). Covers
  screen-reader labels/roles, touch target size, focus & keyboard, color-contrast
  and color-only signaling, dynamic font scaling, and form field labeling.
  Inaccessible interactive controls are P2 by default, P1 on a core money/auth flow.
---

# Accessibility (a11y) — RN + Web

This app ships both React Native and React (web via module federation), so a11y
has two dialects:

- **React Native**: `accessibilityLabel`, `accessibilityRole`, `accessibilityHint`,
  `accessibilityState`, `accessible`, hit slop / min touch size.
- **Web**: semantic HTML first, then ARIA (`role`, `aria-label`, `aria-labelledby`,
  `aria-live`), keyboard handlers, visible focus.

Apply this file **only to UI changes**. Non-UI diffs: "No UI changes — section N/A."

---

## The checklist

Mark each: ✅ ok · ❌ problem · — n/a

### Screen-reader semantics

- [ ] Every interactive control has an accessible name
      (RN `accessibilityLabel` / web `aria-label` or visible text / `<label>`)
- [ ] Icon-only buttons have a label (an icon alone announces nothing)
- [ ] Correct role (RN `accessibilityRole="button"` / web `<button>` not `<div onClick>`)
- [ ] State exposed: disabled/selected/checked/expanded
      (RN `accessibilityState` / web `aria-disabled`/`aria-selected`/`aria-expanded`)
- [ ] Images conveying info have alt text; decorative images marked decorative
      (web `alt=""` / RN `accessibilityElementsHidden` / `importantForAccessibility="no"`)
- [ ] Dynamic updates announced where it matters (web `aria-live`, RN
      `AccessibilityInfo.announceForAccessibility`) — e.g. error/success after submit

### Touch / keyboard

- [ ] Touch targets ≥ ~44×44pt (RN: size or `hitSlop`)
- [ ] Web: control is keyboard-reachable (native element or `tabIndex={0}` + key handler)
- [ ] Web: `onClick` on a non-button also handles `Enter`/`Space`, or use `<button>`
- [ ] Web: visible focus indicator not removed (`outline: none` without a replacement)
- [ ] Logical focus order; focus moved to opened modal/sheet and restored on close

### Visual

- [ ] Information not conveyed by color alone (error state has icon/text, not just red)
- [ ] Text contrast meets ~4.5:1 (3:1 for large text) — flag obviously low-contrast
- [ ] Layout tolerates dynamic font scaling (RN `allowFontScaling` not blanket-false;
      no fixed-height text containers that clip when the OS font size increases)

### Forms

- [ ] Each input has an associated label (web `<label htmlFor>` / RN label + `accessibilityLabel`)
- [ ] Error messages programmatically tied to the field (web `aria-describedby`)
- [ ] Required state announced, not just a visual asterisk

---

## Severity

| Condition                                                       | Severity |
| -------------------------------------------------------------- | -------- |
| Core flow (login, transfer, payment) control unusable by SR/keyboard | **P1** |
| Interactive control with no accessible name                    | **P2**   |
| `<div onClick>` / non-semantic interactive element (web)       | **P2**   |
| Color-only error/status signaling                              | **P2**   |
| Touch target below minimum                                     | **P2**   |
| Focus outline removed with no replacement                      | **P2**   |
| Low contrast (clearly below ratio)                             | **P2**   |

> A11y findings are **P2 by default** — they don't crash the app. They escalate to
> **P1 only on a core money/auth flow**, where an unusable control blocks a user
> with a disability from a critical task.

---

## Worked examples

### Icon button with no label (RN) → P2

```markdown
### [P2] Icon-only button has no accessible name (RN)

**File**: `src/components/Header/Header.tsx:30`
**Why**: The close button renders only an icon with no `accessibilityLabel` —
VoiceOver/TalkBack announce it as "button" with no purpose, so a screen-reader
user can't tell what it does. Icon-only controls must name themselves.

**Now**:
```tsx
<Pressable onPress={onClose}>
  <Icon name="close" />
</Pressable>
```

**Fix**:
```tsx
<Pressable
  onPress={onClose}
  accessibilityRole="button"
  accessibilityLabel="Close"
>
  <Icon name="close" />
</Pressable>
```

**Note**: Label text should be localized via the project's i18n, not hardcoded
English — use the existing translation key pattern.
```

### Non-semantic clickable (web) → P2

```markdown
### [P2] Clickable div is not keyboard- or screen-reader-accessible (web)

**File**: `src/components/Card/Card.tsx:18`
**Why**: A `<div onClick>` is not focusable, gives no role, and ignores
`Enter`/`Space` — keyboard and screen-reader users can't activate it. A native
`<button>` fixes all three with no extra handlers.

**Now**:
```tsx
<div onClick={onSelect}>{children}</div>
```

**Fix**:
```tsx
<button type="button" onClick={onSelect} className={styles.card}>
  {children}
</button>
```

**Note**: If a `<button>` breaks layout, keep the element but add
`role="button"`, `tabIndex={0}`, and an `onKeyDown` for Enter/Space — the native
element is preferred.
```

### Color-only error → P2

```markdown
### [P2] Validation error signaled by color alone

**File**: `src/components/AmountInput/AmountInput.tsx:40`
**Why**: An invalid amount only turns the border red — users with color blindness
(or a screen reader) get no signal. Pair color with an icon + text and tie it to
the field.

**Now**:
```tsx
<TextInput style={[styles.input, hasError && styles.errorBorder]} />
```

**Fix**:
```tsx
<TextInput
  style={[styles.input, hasError && styles.errorBorder]}
  accessibilityInvalid={hasError}
/>
{hasError && <Text accessibilityLiveRegion="polite">Amount exceeds balance</Text>}
```
```

---

## Rules

- **UI diffs only.** Skip cleanly on non-UI changes with one explicit N/A line.
- **Semantic element first, ARIA second** (web) — prefer `<button>`/`<label>` over
  `div`+ARIA; on RN prefer correct `accessibilityRole` over hints.
- **P2 by default, P1 on core money/auth flows** — say which flow when escalating.
- **Localize labels** — never suggest a hardcoded English string; use the project's
  i18n keys.
- **Don't over-flag decorative UI** — purely decorative images/icons should be
  *hidden* from a11y, not labeled; flag missing-hide as well as missing-label.
- **No guessing contrast ratios** — only flag contrast that is clearly low; if
  uncertain, note "verify contrast" rather than asserting a failure.
