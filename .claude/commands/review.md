Delegate to @reviewer with these instructions:

Review the code changes between two branches.

Arguments: $ARGUMENTS

- First argument = SOURCE branch (branch being reviewed)
- Second argument = TARGET branch (branch being merged into, default: main)

Example: /review feature/my-feature develop
→ SOURCE = feature/my-feature, TARGET = develop

If no arguments provided, reply: "Usage: /review source_branch target_branch"

Execute the full review workflow and produce REVIEW_RESULT.md.
