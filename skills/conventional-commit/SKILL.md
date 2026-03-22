---
name: conventional-commit
description: Use when writing git commit messages, staging changes, or reviewing commit history for compliance with conventional commit format
---

# Conventional Commit

## Overview

Commit messages follow a structured format enabling automated changelogs, semantic versioning, and clear history. Format: `<type>[scope]: <description>`.

## Format

```
<type>[optional scope]: <description>

[optional body]

[optional footers]
```

## Type Quick Reference

| Type | When to Use | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(auth): add OAuth2 login` |
| `fix` | Bug fix | `fix(api): handle null user response` |
| `docs` | Documentation only | `docs: update API reference` |
| `style` | Formatting, no logic change | `style: apply Black formatting` |
| `refactor` | Code change, no feature/fix | `refactor(user): extract validation logic` |
| `perf` | Performance improvement | `perf(db): add index on user.email` |
| `test` | Adding/fixing tests | `test(auth): cover token expiry case` |
| `chore` | Maintenance, tooling | `chore: update dependencies` |
| `ci` | CI/CD config changes | `ci: add lint step to pipeline` |
| `build` | Build system changes | `build: switch to uv from pip` |

## Rules

- **Imperative mood**: "add feature" not "added feature" or "adds feature"
- **No period** at end of subject line
- **72 character limit** on subject line
- **Lowercase type and scope**
- **Blank line** between subject and body

## Breaking Changes

Two ways to indicate breaking changes:

```
feat(api)!: rename user endpoint to accounts

BREAKING CHANGE: /users endpoint removed, use /accounts instead
```

Either `!` suffix OR `BREAKING CHANGE:` footer (or both).

## Body and Footers

```
fix(auth): handle expired token on refresh

Token expiry was not checked before calling refresh endpoint,
causing 401 loops. Now validates TTL before attempting refresh.

Closes #142
Co-authored-by: Jane <jane@example.com>
```

## Common Mistakes

| Mistake | Correct |
|---------|---------|
| `added user login` | `feat(auth): add user login` |
| `fix: Fixed the bug with passwords.` | `fix(auth): handle bcrypt hash mismatch` |
| `feat: update stuff` | `feat(user): add profile photo upload` |
| `FEAT: Add login` | `feat(auth): add login` |
| `fix: very long subject line that goes way past the 72 character limit for commit messages` | Split to subject + body |
| Past tense: "removed", "changed" | Present: "remove", "change" |
| Vague: "fix bugs", "updates" | Specific: what changed and why |

## Atomic Commits

One logical change per commit. Never bundle:
- Feature + refactor
- Two unrelated fixes
- Formatting + logic changes

If you can't describe it in one subject line, split the commit.
