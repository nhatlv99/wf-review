---
name: reviewer/lang-js-ts
description: JavaScript and TypeScript-specific review checklist. Covers TS-specific type issues, async patterns, React/Next anti-patterns, and Node-specific patterns. Universal smells (magic values, function length, etc.) are in universal-clean-code.md.
---

# JS / TypeScript Checklist

For language-agnostic smells (magic values, function length, naming, primitive
obsession), see `universal-clean-code.md`. This file is JS/TS-specific only.

## Type safety — P1

- `any` used without comment explaining why → suggest `unknown` + narrowing
- `@ts-ignore` / `@ts-expect-error` without explanation → require inline comment
- Unsafe cast `as SomeType` where type guard is possible → use `instanceof` or discriminated union
- Missing return type on exported functions → add explicit return type
- `!` non-null assertion on value that could legitimately be null → add guard instead
- `as any` to silence errors → almost always wrong; investigate the actual mismatch

## Equality and coercion — P1

- `==` instead of `===` (except `== null` to check both null and undefined)
- `Number(x)` / `parseInt(x)` on user input without range check → can produce NaN
- `JSON.parse` without `try/catch` → input is never guaranteed valid

## Error handling — P1

- `catch (e) {}` empty or only `console.log` → re-throw or handle explicitly
- `fetch` without `.ok` check and without catching network error → add both
- `Promise` chain without `.catch()` and not inside `try/catch` → flag
- Unawaited promise in function not marked async → almost certainly a bug

## React — P1

- Array `index` as `key` prop on list that can reorder or filter → use stable ID
- Inline object/array/arrow in JSX prop that bypasses `memo` → see `performance.md`
- `useEffect` with missing deps (exhaustive-deps lint disabled) → fix or document why
- `useEffect` setting state without cleanup or condition → see `memory-and-resources.md`
- `useState` with object — partial updates don't deep-merge unlike `setState` in classes
- Data fetching pattern diverges from project convention (SWR / React Query / server component)
- `useReducer` state mutated directly instead of returning new object

## Next.js — P1

- `'use client'` component importing server-only module (`fs`, `pg`, secrets) → runtime error
- Server component importing client-only API (`window`, `document`, browser APIs)
- `getServerSideProps` / Server Action doing expensive work without caching
- Route handler missing input validation (treat as a public endpoint)

## Node-specific — P1

- Sync `fs`/`crypto` call in async request handler → use async variant
- `process.env.VAR` accessed without fallback or validation at startup → see `config-secrets.md`
- Unhandled `EventEmitter` `'error'` event → add handler or it throws
- `Buffer` allocation with user-controlled size → DoS via huge alloc

## TypeScript-specific patterns — P2

- `Record<string, any>` where a discriminated union fits
- `enum` (numeric) where `as const` object or string literal union would be safer/lighter
- `namespace` in modules (old syntax) → use module exports
- Massive intersection types instead of composition
