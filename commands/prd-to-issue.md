---
description: "Convert a PRD into GitHub issues as vertical slices, executable via ralph"
argument-hint: "[path/to/PRD.md or GitHub issue/PR URL]"
---

Convert the provided PRD into GitHub issues structured as vertical slices.

## Steps

1. **Locate the PRD**
   - If a file path was provided: read it with the Read tool
   - If a GitHub URL was provided: fetch it with `gh issue view <number>` or `gh pr view <number>`
   - If no argument given: ask the user for the PRD location

2. **Explore the codebase** (optional but recommended)
   - Read relevant models, routes, and services to understand existing patterns
   - Identify files that will likely be touched by this work
   - Note any existing conventions to follow

3. **Draft vertical slices**
   - Each slice = one end-to-end deployable feature (not a layer like "add DB model")
   - A slice includes: data model + service logic + API endpoint + tests
   - Order slices by dependency (what must exist before what)
   - Each slice should be implementable independently by a single agent

4. **Present slices for approval**
   - List all proposed issues with title, description, and dependencies
   - Ask: "Does this breakdown look right? Any changes before I create the issues?"

5. **Create GitHub issues** (only after user approves)
   - Create in dependency order so issue numbers are logical
   - Use the template below for each issue body

## Issue Template

```markdown
**PRD Reference:** [link to PRD or section]

**What to build:**
[Clear description of the end-to-end slice — what a user can do when this is done]

**Acceptance criteria:**
- [ ] criterion 1
- [ ] criterion 2
- [ ] Tests cover the happy path and key error cases

**Blocked by:** #issue-number (remove if none)
```

## Creating Issues

```bash
gh issue create \
  --title "feat(scope): description" \
  --body "$(cat <<'EOF'
**PRD Reference:** ...

**What to build:**
...

**Acceptance criteria:**
- [ ] ...

**Blocked by:** #N
EOF
)"
```

After all issues are created, output a summary list with issue numbers and titles so the user can verify and hand off to ralph-agent.
