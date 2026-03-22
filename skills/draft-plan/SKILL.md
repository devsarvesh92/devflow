---
name: draft-plan
description: Use when the user wants to plan a feature, task, or system before implementation — interview first, explore codebase, then produce a clear plan
---

# Draft Plan

## Overview

Interview the user and explore the codebase to reach shared understanding before writing a single line of code. Surface hidden constraints, resolve open questions, and produce a plan everyone can execute from.

## Core Principle

Ask relentlessly before touching code. Every ambiguity in the plan becomes a bug or rework in implementation.

## Process

```dot
digraph draft_plan {
    "Receive task description" [shape=doublecircle];
    "Can codebase answer this?" [shape=diamond];
    "Explore codebase first" [shape=box];
    "Ask user" [shape=box];
    "All questions answered?" [shape=diamond];
    "Write plan" [shape=box];
    "Present for approval" [shape=box];
    "Approved?" [shape=diamond];
    "Begin implementation" [shape=doublecircle];

    "Receive task description" -> "Can codebase answer this?";
    "Can codebase answer this?" -> "Explore codebase first" [label="yes"];
    "Can codebase answer this?" -> "Ask user" [label="no"];
    "Explore codebase first" -> "All questions answered?";
    "Ask user" -> "All questions answered?";
    "All questions answered?" -> "Write plan" [label="yes"];
    "All questions answered?" -> "Can codebase answer this?" [label="no"];
    "Write plan" -> "Present for approval";
    "Present for approval" -> "Approved?" ;
    "Approved?" -> "Begin implementation" [label="yes"];
    "Approved?" -> "Can codebase answer this?" [label="no — revise"];
}
```

## Interview Questions

Walk each decision tree branch. For every question, provide a recommended answer with reasoning so the user can agree, disagree, or refine.

**Scope questions:**
- What is the exact outcome a user should experience when this is done?
- What is explicitly out of scope?
- Are there related features that must stay working?

**Technical questions:**
- Does this touch the database schema? If so, is a migration needed?
- Are there external APIs or services involved?
- Are there performance constraints (latency, throughput)?
- Is there an existing pattern in the codebase for this?

**Testing questions:**
- What does "done" look like for tests? Unit only, or integration too?
- Are there edge cases that must be explicitly covered?

**Dependency questions:**
- Does this block or depend on other work?
- Are there shared resources (DB tables, services) that could conflict?

## Codebase Exploration

Before asking the user about something the code can answer:

```
- Read relevant models, routes, services
- Check for existing patterns (grep for similar endpoints/functions)
- Look at existing tests to understand coverage gaps
- Check config/env for available settings
```

Then ask only what the code cannot answer.

## Plan Output Format

```markdown
# Plan: [Feature Name]

## Goal
One sentence: what will be true when this is done.

## Scope
- In: [specific items]
- Out: [explicit exclusions]

## Approach
Step-by-step technical breakdown. Each step = one commit (roughly).

## Open Questions Resolved
| Question | Decision | Reasoning |
|----------|----------|-----------|
| Use existing auth? | Yes | KMS service already injectable |

## Risks / Constraints
- [Any known risks]

## Acceptance Criteria
- [ ] criterion 1
- [ ] criterion 2
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Starting to code before plan approved | Full stop — get approval first |
| Asking questions the codebase answers | Read code first |
| Vague goal: "improve the auth" | Specific: "users can log in with Google OAuth2" |
| No explicit out-of-scope | Always state what is NOT being built |
| Plan with no acceptance criteria | Every plan ends with checkable criteria |
