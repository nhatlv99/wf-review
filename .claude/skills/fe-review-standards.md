---
name: fe-review-standards
description: Frontend code review standards, security checklist, project structure conventions, scoring rubric, and REVIEW_RESULT.md output format
---

## Project Structure

```
src/
├── __mocks__/          # Mock data cho testing
├── api/                # API calls, endpoints, axios instances
├── App/                # App entry, providers, root component
├── assets/             # Images, fonts, static files
├── components/         # Reusable UI components (PascalCase folders)
├── constants/          # App constants, enums, config values
├── helpers/            # Helper functions (format, transform, typeGuards)
├── hocs/               # Higher-Order Components
├── hooks/              # Custom React hooks (useXxx.ts)
├── lib/                # Third-party library configs/wrappers
├── res/                # Resources (i18n, themes)
├── screens/            # Screen/Page components
├── services/           # Business logic, external services
├── shared/             # Shared utilities across modules
├── store/              # State management (Redux/Zustand)
├── styles/             # Global styles, theme config
├── types/              # TypeScript type definitions (*.types.ts)
├── utils/              # Utility functions
```

## File Naming Conventions

| Type      | Pattern                  | Example                      |
| --------- | ------------------------ | ---------------------------- |
| Component | PascalCase               | Button.tsx, UserCard.tsx     |
| Hook      | camelCase + use prefix   | useAuth.ts, useForm.ts       |
| Utility   | camelCase                | formatDate.ts, validation.ts |
| Type      | camelCase + .types       | user.types.ts, api.types.ts  |
| Style     | PascalCase + .styles     | Button.styles.ts             |
| Constant  | camelCase or UPPER_SNAKE | config.ts, API_ENDPOINTS.ts  |
| Test      | same name + .test/.spec  | Button.test.tsx              |

## Component Structure Pattern

```tsx
// components/Button/index.tsx — barrel export
export { Button } from './Button';
export type { ButtonProps } from './Button.types';

// components/Button/Button.tsx — implementation
// components/Button/Button.types.ts — TypeScript interfaces
// components/Button/Button.styles.ts — styles object
```

## File Placement Rules

| Loại code          | Đặt ở           |
| ------------------ | --------------- |
| Reusable component | src/components/ |
| Screen/Page        | src/screens/    |
| Custom hook        | src/hooks/      |
| API calls          | src/api/        |
| Business logic     | src/services/   |
| Types              | src/types/      |
| Constants          | src/constants/  |
| Utilities          | src/utils/      |
| Helpers            | src/helpers/    |
| HOCs               | src/hocs/       |
| State              | src/store/      |

Import alias: @/_ maps to src/_

---

## Review Categories

### P0: Critical (Block Merge)

**Runtime Crashes** — null/undefined access without guard, empty array indexing, destructure from undefined.
Fix: guard clause (`if (!user?.profile) return <FallbackUI />`) or type guard in src/helpers/.

**Memory Leaks** — useEffect without cleanup, event listeners not removed, AbortController not used for fetch.
Fix: extract to src/hooks/ (useAsyncEffect, useEventListener pattern with ref + cleanup).

**Infinite Renders** — setState in render body, object/array literals in deps, unstable callback refs.
Fix: useMemo for derived state, serialize deps, useCallback for stable refs.

**Security Issues** — see Security Checklist below.

### P1: Important (Should Fix)

**TypeScript** — `any` types, @ts-ignore, unsafe `as unknown as Type` casts.
Fix: proper interfaces in src/types/, generic ApiResponse<T> pattern.

**Error Handling** — fetch without try/catch, silent catch (console.log only), no user-facing error state.
Fix: ApiError class, apiClient wrapper with errorReporter, proper error boundaries.

**React Anti-patterns** — index as key, inline object in JSX props, inline arrow in JSX props.
Fix: stable key (item.id), styles in .styles.ts file, useCallback.

### P2: Suggestions (Clean Code)

**Constants** — magic numbers/strings inline.
Fix: extract to src/constants/ with `as const`.

**Component size** — 300+ lines in one file.
Fix: split into sub-components in screens/X/components/ folder.

**Hook extraction** — complex logic mixed in component.
Fix: extract to src/hooks/useXxx.ts.

---

## Security Checklist (P0 — mandatory scan)

Principle: all data from user, URL, query, postMessage, API response is UNTRUSTED until validated/sanitized. Client bundle is ALWAYS readable — no real secrets in REACT*APP*\* vars.

| Hạng mục         | Cần kiểm tra                                                                                                                     |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Secrets          | No hardcoded API key, JWT, private key, webhook secret, internal URL with auth. No real .env committed.                          |
| Client env       | REACT*APP*\* only for public identifiers; secrets must stay in backend or native secure storage.                                 |
| XSS              | No dangerouslySetInnerHTML / innerHTML / template HTML with unsanitized input; no eval, new Function, setTimeout(string).        |
| URL & navigation | No window.location / open() / href from user without domain/path allowlist (open redirect, javascript:).                         |
| postMessage      | Always check event.origin (allowlist); never forward message directly into sensitive DOM/state.                                  |
| Auth & token     | No refresh token / long-lived session in localStorage if XSS risk — prefer httpOnly cookie + SameSite. No logging token/OTP/PAN. |
| CSRF             | Cookie session needs CSRF token or SameSite=Lax/Strict + safe API pattern.                                                       |
| Logging          | console.log / analytics / error reporter must not send PII, full card number, password, raw Authorization.                       |
| Dependencies     | PR adding package: note reason; check known CVE (npm audit / advisory).                                                          |
| File upload      | Limit type/size; don't trust client MIME; no blob: preview URL from unknown source.                                              |

Additional security notes:

- CSP/headers: check if MR loosens CSP or loads script from uncontrolled domain
- Third-party SDK: no secret in client init; check debug/logger options for data leak
- Regex from user: warn ReDoS if long pattern / nested quantifiers on unbounded input
- Crypto on FE: only Web Crypto / standard libs; no custom crypto without deep review

---

## Pragmatic Engineering Principles

### YAGNI

- Create reusable components only after duplication appears (3+ places)
- Extract hooks only when logic is complex AND reused
- Don't create "future-proof" abstractions
- Don't over-engineer for hypothetical scenarios

### Switch-Case vs Type Guards

- Switch-case preferred: single usage, performant, readable, idiomatic TS
- Type guards preferred: 2+ usage locations, complex narrowing logic

---

## Scoring Rubric (10 categories)

| Category              | 10/10 means                                         |
| --------------------- | --------------------------------------------------- |
| Architecture          | Clear layer separation (API→Store→Hooks→Components) |
| Type Safety           | Zero any, no @ts-ignore, proper generics            |
| Security              | All checklist items Pass, no exposed secrets        |
| Code Organization     | Files in correct folders, barrel exports            |
| Component Reusability | <5% duplication, SRP, clear component APIs          |
| Error Handling        | Try-catch-finally, cleanup, graceful fallbacks      |
| Naming Convention     | 100% compliance with naming table above             |
| Performance           | No memory leaks, minimal re-renders, proper memoize |
| Code Pragmatism       | YAGNI, simplest solution, no over-engineering       |
| Documentation         | JSDoc for complex functions, README for features    |

Score interpretation: 10=Perfect, 9=Excellent, 8=Good, 7=Acceptable, 6=Needs work, <6=Block merge.
Weighted Average = sum of all categories / 10.

---

## Output Format: REVIEW_RESULT.md

The review output file MUST follow this exact structure:

```
# Code Review Result

> **Branch:** `{source}` → `{target}`
> **Reviewer:** Senior FE Engineer (AI-assisted)
> **Date:** {YYYY-MM-DD}

## Summary

| Priority           | Count | Status |
|--------------------|-------|--------|
| P0 Critical        | {n}   | ✅/⚠️  |
| P1 Important       | {n}   | ✅/⚠️  |
| P2 Suggestions     | {n}   | ✅     |

**Verdict:** ✅ Approved | ⚠️ Changes Requested | 🚫 Blocked

## Security Review (mandatory)

| Item                           | Pass/Fail/N/A | Note |
|--------------------------------|---------------|------|
| Secrets / .env / bundle        |               |      |
| XSS (innerHTML, href, eval)    |               |      |
| Open redirect / URL from user  |               |      |
| postMessage / iframe           |               |      |
| Auth / token / storage         |               |      |
| Logging / error / PII          |               |      |
| Dependencies / supply chain    |               |      |

## Strengths Analysis (Scoring)

| Category              | Score  | Assessment |
|-----------------------|--------|------------|
| (10 categories)       | {n}/10 | {notes}    |

**Weighted Average: {X.X}/10**

## P0: Critical Issues
(each with: File, Line, Type, Status, Current Code, Problem, Refactored Code, Pragmatic Note)

## P1: Important Issues
(each with: location, description, refactored code)

## P2: Suggestions
(table: File, Line, Suggestion, Target Location, Priority)

## Code Quality Metrics
(table: P0 count, P1 count, Type Safety %, Duplication %, Memory Leaks, Build Status)

## Final Recommendation
**STATUS:** {verdict} | Score: {X.X}/10
```

P0 security findings BLOCK merge until resolved or explicitly exception-documented.
