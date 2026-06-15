---
name: reviewer/database-sql
description: >
  Data-layer review — SQL injection, N+1 queries, transaction boundaries, missing
  indexes, unbounded result sets, and migration safety. Loaded by reviewer agent
  in Phase 2 ONLY when the diff touches a data layer (queries, ORM, migrations,
  GraphQL resolvers, API endpoints that aggregate). Frontend-only PRs skip this.
  Injection or money-path transaction errors are P0.
---

# Database & SQL

Most of this app is a frontend, so **apply this file only when the diff actually
touches data access** — raw SQL, an ORM/query builder, migrations, resolvers, or
a service that batches/aggregates remote calls (the N+1 patterns apply to REST/
GraphQL fan-out too, not just SQL).

---

## The checklist

Mark each: ✅ ok · ❌ problem (Finding) · — no data layer in diff

### Injection (always P0 if present)

- [ ] No string-interpolated values in any query — parameterized/bind only
- [ ] Identifiers (table/column) not taken from user input, or all-listed
- [ ] ORM raw/`$queryRaw`/`.raw()` escapes are parameterized
- [ ] Search/`LIKE` user input escaped for `%` `_` wildcards

### N+1 and fan-out

- [ ] No query inside a loop over a result set (classic N+1) — use a join,
      `IN (…)`, or a batched/`dataloader` fetch
- [ ] No `await fetch()` per item in a `.map` over API data (REST N+1 — see
      `concurrency-async.md`)
- [ ] Aggregations done in the query, not by pulling all rows into memory

### Transactions & consistency

- [ ] Multi-step writes that must succeed together are in one transaction
- [ ] Money-moving writes (debit + credit) are atomic — never two separate commits
- [ ] Rollback on error path; no partial commit left behind
- [ ] No business logic doing read-then-write without a lock/optimistic version
      where a race matters

### Result sets & performance

- [ ] List/search queries are paginated or bounded — no unbounded `SELECT *`
- [ ] `WHERE`/`ORDER BY`/`JOIN` columns are indexed (note if a new filter has no
      supporting index)
- [ ] `SELECT` lists only needed columns on hot paths (not blanket `*`)

### Migrations

- [ ] Migration is reversible (has a down/rollback) or explicitly justified
- [ ] No blocking operation on a large table without a safe strategy
      (add-column-nullable then backfill, not add-NOT-NULL-with-default in one shot)
- [ ] No destructive change (drop column/table) without a deprecation step

---

## Severity

| Condition                                          | Severity |
| -------------------------------------------------- | -------- |
| Any SQL/ORM injection vector                       | **P0**   |
| Non-atomic money-moving write (partial-commit risk) | **P0**   |
| N+1 on a hot/list path                             | **P1**   |
| Unbounded result set on user-facing query          | **P1**   |
| Missing index on a new filter/sort column          | **P2**   |
| Over-selecting columns on a hot path               | **P2**   |

---

## Worked examples

### Injection → P0

```markdown
### [P0] SQL injection via interpolated user input

**File**: `src/services/search.ts:40`
**Why**: `term` comes straight from the request and is interpolated into the SQL
string — an attacker sends `'; DROP TABLE accounts;--` and runs arbitrary SQL.
This is a critical, unconditional vulnerability.

**Now**:
```ts
const rows = await db.query(`SELECT * FROM users WHERE name = '${term}'`);
```

**Fix**:
```ts
const rows = await db.query('SELECT id, name FROM users WHERE name = $1', [term]);
```

**Note**: Also narrowed `SELECT *` to needed columns. Parameterization is the
non-negotiable part; the column narrowing is a bundled P2.
```

### N+1 → P1

```markdown
### [P1] N+1 query loads each order's items one request at a time

**File**: `src/services/orders.ts:22-26`
**Why**: For a page of 50 orders this fires 1 + 50 queries — latency grows
linearly with page size and hammers the DB under load. A single batched query
returns the same data in two round-trips.

**Now**:
```ts
const orders = await getOrders(userId);
for (const o of orders) {
  o.items = await getItems(o.id);
}
```

**Fix**:
```ts
const orders = await getOrders(userId);
const items = await getItemsForOrders(orders.map((o) => o.id)); // WHERE order_id IN (…)
const byOrder = groupBy(items, 'orderId');
orders.forEach((o) => { o.items = byOrder[o.id] ?? []; });
```

**Note**: Confirm `getItemsForOrders` uses an `IN` clause / index on `order_id`.
```

---

## Rules

- **Skip cleanly on frontend-only diffs.** If there is no data layer in the change,
  write one line: "No data-layer changes — section N/A." Do not invent findings.
- **Injection is always P0** — no severity negotiation, no "low likelihood".
- **Money writes must be atomic** — a debit and credit in separate commits is P0
  even if "it usually works".
- **N+1 applies to REST/GraphQL too** — flag per-item network fan-out, not only SQL.
- **Index suggestions are P2** unless the query is on a known hot path with a large
  table — then P1. Say which.
- **Don't demand premature indexes** on small/static tables.
