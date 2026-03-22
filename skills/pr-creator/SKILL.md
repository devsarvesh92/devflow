---
name: pr-creator
description: Use when implementation is complete on a branch and you need to create a pull request with a well-structured title, body, and metadata
---

# PR Creator

## Overview

Creates pull requests that communicate changes clearly: what was built, why, and how to verify it. Wraps `superpowers:finishing-a-development-branch` with PR-specific guidance.

**REQUIRED SUB-SKILL:** Use `superpowers:finishing-a-development-branch` to validate readiness before creating the PR.

## Pre-PR Checklist

Before running `gh pr create`, verify all pass:

- [ ] All tests pass (`make test` or equivalent)
- [ ] Lint clean (`make lint` or equivalent)
- [ ] Branch up to date with base (`git fetch && git rebase origin/main`)
- [ ] No debug code, no commented-out blocks
- [ ] Commit messages follow `conventional-commit` skill

## PR Structure

**Title** = conventional commit subject of the primary change:
```
feat(auth): add OAuth2 login with Google provider
```

**Body sections:**

```markdown
## Summary
- What was built (2-3 bullets max)
- Why it was needed

## Changes
- `path/to/file.py` — what changed and why
- `tests/test_foo.py` — what is covered

## Test Plan
- [ ] Unit tests pass
- [ ] Manual step 1: do X, expect Y
- [ ] Manual step 2: do A, expect B

## Notes (optional)
Known limitations, follow-up issues, migration steps
```

## Creating the PR

```bash
gh pr create \
  --title "feat(auth): add OAuth2 login" \
  --body "$(cat <<'EOF'
## Summary
- Adds Google OAuth2 login flow
- Replaces manual email/password for external users

## Changes
- `app/auth/oauth.py` — OAuth2 client with token exchange
- `app/routers/auth.py` — new `/auth/google` endpoint
- `tests/test_oauth.py` — covers callback and token refresh

## Test Plan
- [x] Unit tests: `make test`
- [ ] Visit `/auth/google`, expect redirect to Google
- [ ] Complete OAuth flow, expect JWT in response
EOF
)" \
  --base main \
  --assignee @me
```

## Metadata

```bash
# Link issues
gh pr create ... --body "Closes #42"

# Request reviewers
gh pr edit <number> --add-reviewer teammate1,teammate2

# Add labels
gh pr edit <number> --add-label "feature,needs-review"
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Vague title: "fix stuff" | Specific: `fix(api): handle null user in /me endpoint` |
| No test plan | Always include — even "unit tests pass" is useful |
| Giant PR (500+ lines) | Split by concern before creating |
| Draft PR without marking draft | Use `--draft` flag if not review-ready |
| Missing issue link | Add `Closes #N` to body |
