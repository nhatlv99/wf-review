# wf-review — Self-contained Code Review Workflow

Extracted review-agent workflow from `financial-hub-app/.claude`.

## Contents

```
.claude/
├── agents/
│   └── reviewer.md              # Senior reviewer agent (model: opus, tools: Read/Grep/Glob/Bash + mcp__gitnexus)
├── commands/
│   ├── review.md                # /review <source> <target> → delegates to @reviewer
│   └── new-review.md            # standalone review + refactor command
└── skills/
    ├── fe-review-standards.md   # FE review standards, security checklist, scoring rubric
    ├── reviewer/                # 16 dimension skills loaded by the agent in Phase 2
    │   ├── security-checklist.md
    │   ├── score-rubric.md
    │   ├── lang-js-ts.md
    │   ├── memory-resource-leaks.md
    │   ├── concurrency-async.md
    │   ├── api-design-compat.md
    │   ├── code-duplication.md
    │   ├── code-smells.md
    │   ├── performance-systematic.md
    │   ├── test-quality.md
    │   ├── observability-logging.md
    │   ├── documentation-quality.md
    │   ├── accessibility-a11y.md
    │   ├── database-sql.md
    │   ├── code-placement.md
    │   └── improvement-rules.md
    └── gitnexus/                # GitNexus MCP usage skills (sync/query/impact)
        ├── gitnexus-cli/SKILL.md
        ├── gitnexus-debugging/SKILL.md
        ├── gitnexus-exploring/SKILL.md
        ├── gitnexus-guide/SKILL.md
        ├── gitnexus-impact-analysis/SKILL.md
        └── gitnexus-refactoring/SKILL.md
```

## External dependency: GitNexus MCP

The `reviewer` agent uses `mcp__gitnexus` tools (sync, context, detect_changes, impact).
This MCP server is configured **globally** in `~/.claude.json`:

```json
"gitnexus": { "type": "stdio", "command": "gitnexus", "args": ["mcp"], "env": {} }
```

If running this workflow in isolation, add an `.mcp.json` at the project root with the
same block (or rely on the global config). The reviewer degrades gracefully if sync
fails — it notes it and continues with manual scrutiny.

## Usage

```
/review feature/my-feature main
/new-review feature/my-feature develop
```

Output: `REVIEW_RESULT.md` in the project root.
