---
name: python-unit-tests
description: Use when writing, reviewing, or structuring Python unit tests with pytest
---

# Python Unit Tests

## Overview

Pytest-based unit tests following the AAA pattern (Arrange, Act, Assert). One assertion per test. Tests document expected behavior — not just coverage.

**REQUIRED SUB-SKILL:** Use `superpowers:test-driven-development` for the RED→GREEN→REFACTOR cycle.

## Naming Convention

```
test_<what>_when_<condition>_returns_<result>
```

Examples:
```python
def test_encrypt_ssn_when_valid_returns_ciphertext():
def test_get_user_when_not_found_raises_404():
def test_create_channel_when_name_empty_raises_validation_error():
```

## AAA Pattern

```python
def test_calculate_discount_when_premium_user_returns_20_percent():
    # Arrange
    user = User(tier="premium")
    cart = Cart(subtotal=100.00)

    # Act
    discount = calculate_discount(user, cart)

    # Assert
    assert discount == 20.0
```

## Fixtures

Use fixtures over setup/teardown. Scope to minimize re-creation cost.

```python
@pytest.fixture
def test_user(db_session):
    user = User(name="Alice", email="alice@example.com")
    db_session.add(user)
    db_session.commit()
    return user

def test_get_user_when_exists_returns_user(test_user, async_client):
    response = async_client.get(f"/users/{test_user.id}")
    assert response.status_code == 200
```

## Parametrize for Multiple Cases

```python
@pytest.mark.parametrize("email,expected", [
    ("valid@example.com", True),
    ("missing-at-sign", False),
    ("", False),
    ("double@@at.com", False),
])
def test_validate_email_returns_expected(email, expected):
    assert validate_email(email) == expected
```

## Mocking External Dependencies

Mock at the boundary — never mock internal logic.

```python
from unittest.mock import AsyncMock, patch

@patch("app.integrations.smt.client.httpx.AsyncClient")
async def test_submit_agreement_when_api_succeeds_returns_agreement(mock_client):
    mock_client.return_value.__aenter__.return_value.post = AsyncMock(
        return_value=Mock(status_code=200, json=lambda: {"id": "abc123"})
    )

    result = await submit_agreement(user_id=1, channel_id=1)

    assert result.external_id == "abc123"
```

## Running Tests

```bash
# All tests
uv run pytest -v

# Single file
uv run pytest tests/test_user.py -v

# Single test
uv run pytest -v -k "test_create_user_when_valid"

# By marker
uv run pytest -m "smt" -v

# Show output on failure
uv run pytest -v -s
```

## Quick Reference

| Pattern | Use When |
|---------|----------|
| `pytest.fixture` | Shared setup across tests |
| `@pytest.mark.parametrize` | Same logic, multiple input/output pairs |
| `unittest.mock.patch` | External APIs, file system, time |
| `AsyncMock` | Async functions being mocked |
| `pytest.raises` | Testing exceptions |
| `tmp_path` fixture | File system operations in tests |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Multiple assertions testing different behaviors | Split into separate tests |
| `test_user_works` | `test_create_user_when_email_duplicate_raises_409` |
| Mocking internal helpers | Mock only the external boundary |
| No fixture — rebuilding objects inline | Extract to fixture |
| Catching and suppressing exceptions in test | Let pytest catch them with `pytest.raises` |
