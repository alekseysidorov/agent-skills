---
name: commit-workflow
description: Inspect repository history and working changes to prepare focused, accurately described commits without rewriting shared history.
---

# Commit workflow

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
when the repository requires it. Follow the repository's additional title and
workflow rules; they may be stricter than the specification.

## Message format

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

- A type is required. `feat` means a new feature; `fix` means a bug fix. Other
  types are allowed and may be defined by the repository.
- A scope is optional and names the affected area.
- The description follows the type/scope prefix and briefly summarizes the
  change.
- A body is optional and starts after a blank line. Footers, when present, start
  after a blank line and use trailer syntax such as `Refs: #123`.
- Mark a breaking change with `!` before the colon or a `BREAKING CHANGE:`
  footer. The footer token must be uppercase.
- The specification sets no numeric title or body line-length limit and does not
  require imperative wording. Follow local rules for those conventions.

## Commit workflow

- Inspect the working tree, diff, recent history, and repository instructions
  before staging. Preserve unrelated changes and stage only the intended slice.
- Keep each commit focused and reviewable. Review the staged diff before
  committing.
- Do not amend, rebase, or force-push published history unless explicitly asked.
- Create commits and push only when authorized by the user or repository
  workflow.

## When conventions are unclear

Inspect recent commits and repository documentation. Prefer the established
local convention over inventing a new one. If the intended commit boundary or
history operation is ambiguous, ask before staging or rewriting history.

## Optional merge recommendation

Before a pull request is merged into the target branch, you may recommend
squash-and-merge when it fits the repository's history and would leave a clear
feature-oriented mainline. If recommending it, suggest a final commit message
that describes the whole pull request and follows local rules. This is a
recommendation, not a default policy or authorization. Do not select the merge
method, squash the pull request, or complete the merge unless the user
explicitly asks.
