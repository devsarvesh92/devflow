---
name: python-clean-code
description: Use when writing or reviewing Python code for readability, naming, structure, and maintainability
---

# Python Clean Code

## Overview

Code is read far more than it is written. Clean code minimizes cognitive load: good names, small functions, no surprises.

## Functions

- **Single responsibility**: does one thing, described in its name
- **≤3 parameters**: more = pass a dataclass or dict
- **Verb names**: `get_user`, `validate_email`, `encrypt_ssn`
- **No side effects**: a function that returns a value shouldn't also mutate state

```python
# ❌ Bad
def process(u, d, f=False):
    if u and d:
        u.data = d
        if f:
            db.save(u)
    return u

# ✅ Good
def update_user_data(user: User, new_data: dict) -> User:
    user.data = new_data
    return user

def save_user(user: User, session: AsyncSession) -> None:
    session.add(user)
```

## Variables

- **Noun names**: `user_count`, `encrypted_ssn`, `active_channels`
- **No abbreviations**: `channel` not `ch`, `response` not `resp`
- **No magic numbers**: extract to named constants

```python
# ❌ Bad
if age >= 18 and status == 1:

# ✅ Good
LEGAL_AGE = 18
ACTIVE_STATUS = 1

if age >= LEGAL_AGE and status == ACTIVE_STATUS:
```

## Classes

- **Noun names**: `UserService`, `TokenCache`, `AgreementBuilder`
- **Cohesive**: all methods relate to the same concept
- **No god objects**: if it has >7 methods across unrelated concerns, split it

## Control Flow

Prefer early returns and guard clauses over nested ifs:

```python
# ❌ Bad — nested
def get_user_discount(user):
    if user:
        if user.is_premium:
            if user.account_age_days > 365:
                return 0.20
            return 0.10
        return 0.05
    return 0.0

# ✅ Good — early returns
def get_user_discount(user: User | None) -> float:
    if not user:
        return 0.0
    if not user.is_premium:
        return 0.05
    if user.account_age_days > 365:
        return 0.20
    return 0.10
```

## Comprehensions

Use for simple transforms; use loops for complex logic:

```python
# ✅ Simple transform — comprehension
active_emails = [u.email for u in users if u.is_active]

# ✅ Complex logic — loop
results = []
for user in users:
    data = await fetch_profile(user.id)
    if data and data.get("verified"):
        results.append(process(data))
```

## Formatting

- **Max line length**: 88 characters (Black default)
- **No commented-out code**: delete it, git has history
- **No `# TODO` left behind**: open an issue instead
- **Blank lines**: 2 between top-level, 1 between methods

## Quick Reference

| Rule | Example |
|------|---------|
| Function = verb | `calculate_tax()` not `tax()` |
| Variable = noun | `user_count` not `cnt` |
| No magic numbers | `MAX_RETRIES = 3` |
| Guard clauses first | Return early on error conditions |
| Comprehension for simple | `[x*2 for x in nums]` |
| Loop for complex | Multi-step transform with conditions |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `def handle(x, y, z, w, flag=True)` | Split or use dataclass parameter |
| `res = do_thing()` | `user_response = fetch_user_profile()` |
| Nested 3+ levels of `if` | Extract guard clauses, early returns |
| `# old code` left in | Delete it |
| One function doing fetch + transform + save | Three functions, one each |
