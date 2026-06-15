---
name: reviewer/score-rubric
description: Scoring rubric for code review. Loaded by reviewer agent in Phase 2. Defines 10 categories, weights, thresholds, and verdict rules.
---

# Score Rubric

Score each category 1–10. **Any category below 6 = block merge.**

## Categories and weights

| #   | Category                        | Weight | Block below   |
| --- | ------------------------------- | ------ | ------------- |
| 1   | Security                        | ×2     | 6             |
| 2   | Correctness & runtime safety    | ×2     | 6             |
| 3   | Type safety                     | ×1     | 6             |
| 4   | Error handling                  | ×1     | 6             |
| 5   | Architecture & blast radius     | ×1     | 6             |
| 6   | Performance                     | ×1     | — (note only) |
| 7   | Test coverage on impacted paths | ×1     | 6             |
| 8   | Clean code                      | ×1     | — (note only) |
| 9   | Framework conventions           | ×1     | 6             |
| 10  | Documentation                   | ×1     | — (note only) |

**Weighted score** = sum(score × weight) / 12

## Score anchors

**10** — Exemplary. Actively improves the codebase in this dimension.
**8–9** — Good. Minor gaps only; nothing that poses risk.
**6–7** — Acceptable. Has gaps but reviewable with notes.
**4–5** — Needs work. Concrete problems that must be fixed.
**1–3** — Serious issues. Multiple P0/P1 findings in this category.

## GitNexus adjustments

- **Architecture (5)**: lower by 1–2 if changes cross cluster boundaries without documented reason
- **Performance (6)**: lower by 1–2 if high-blast-radius change touches a hot path with no benchmarks
- **Security (1)**: lower to ≤4 if changed code is in auth/payment execution flow and security checklist has ❌

## Verdict rules

| Condition                              | Verdict                |
| -------------------------------------- | ---------------------- |
| Any category with P0 finding           | **BLOCK**              |
| Weighted score < 6.0                   | **BLOCK**              |
| Weighted score 6.0–7.4, no P0          | **REQUEST CHANGES**    |
| Weighted score ≥ 7.5, no P0, P1s noted | **APPROVE WITH NOTES** |
| Weighted score ≥ 8.5, no P0/P1         | **APPROVE**            |

## Score table format

```markdown
## Score

| #   | Category       | Weight | Score | Notes                                  |
| --- | -------------- | ------ | ----- | -------------------------------------- |
| 1   | Security       | ×2     | 9     | Checklist all ✅                       |
| 2   | Correctness    | ×2     | 7     | One nil-guard missing (P1-2)           |
| 3   | Type safety    | ×1     | 8     | One `any` with comment                 |
| 4   | Error handling | ×1     | 6     | Silent catch in payment path           |
| 5   | Architecture   | ×1     | 8     | Blast radius low, boundaries respected |
| 6   | Performance    | ×1     | 7     | No hot-path issues                     |
| 7   | Test coverage  | ×1     | 5     | 3 impacted callers untested            |
| 8   | Clean code     | ×1     | 8     | Minor magic value in P2                |
| 9   | Conventions    | ×1     | 9     | Follows project patterns               |
| 10  | Documentation  | ×1     | 7     | New util missing JSDoc                 |

**Weighted: 7.3 / 10 — REQUEST CHANGES**
```
