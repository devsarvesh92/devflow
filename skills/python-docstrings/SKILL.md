---
name: python-docstrings
description: Use when writing or reviewing Python docstrings for functions, classes, and modules
---

# Python Docstrings

## Overview

Google-style docstrings (compatible with sphinxcontrib-napoleon). Document public API; skip obvious implementations.

## Template

```python
def function_name(param1: type, param2: type) -> return_type:
    """One-line summary in imperative mood.

    Extended description if needed. Explains WHY, not what
    the code does (the code shows what).

    Args:
        param1 (type): Description. Multi-line descriptions
            indent by 4 spaces.
        param2 (type): Description.

    Returns:
        type: Description of return value.

    Raises:
        ValueError: When param1 is negative.
        HTTPException: When external service is unavailable.

    Examples:
        >>> result = function_name("hello", 42)
        >>> print(result)
        "hello-42"

    Yields:
        type: Description (only for generators).
    """
```

## Sections

| Section | When to Include |
|---------|-----------------|
| `Args` | Function has parameters |
| `Returns` | Function returns a non-obvious value |
| `Raises` | Function raises exceptions |
| `Examples` | Usage isn't obvious from signature |
| `Yields` | Generator function |
| `Attributes` | Class attributes (in class docstring) |
| `Note` | Important caveats or warnings |

## Class Docstrings

```python
class TokenCache:
    """Thread-safe in-memory cache for authentication tokens.

    Stores tokens with TTL expiration and auto-refreshes before
    expiry to avoid mid-request token failures.

    Attributes:
        ttl_buffer_seconds (int): Seconds before expiry to
            trigger refresh. Defaults to 60.
        _cache (dict): Internal token storage (not public API).

    Example:
        cache = TokenCache(ttl_buffer_seconds=30)
        token = await cache.get_or_refresh(fetch_fn)
    """

    def __init__(self, ttl_buffer_seconds: int = 60):
        # Skip __init__ docstring if class docstring covers it
        self.ttl_buffer_seconds = ttl_buffer_seconds
        self._cache: dict = {}
```

## What to Document

**Always document:**
- Public functions and methods
- Public classes
- Module-level docstring (one line is fine)
- Non-obvious parameters (e.g., flags with side effects)
- All raised exceptions

**Skip or keep brief:**
- `__init__` when class docstring covers construction
- Private methods (`_helper`) — inline comment is fine
- Obvious properties: `@property def id(self) -> int: return self._id`

## Format Rules

- First line: imperative mood, no period, fits on one line
- Blank line between summary and extended description
- Section headers followed by line of dashes? No — Google style uses `:` suffix only
- Multi-line arg descriptions indent 4 spaces from `param_name`
- Types in parentheses: `param (str | None):` not `param: Optional[str]`

## Real Example

```python
async def encrypt_ssn(ssn: str, kms_client: KMSService) -> str:
    """Encrypt a Social Security Number using AWS KMS.

    Encrypts the SSN and returns a base64-encoded ciphertext
    suitable for database storage. Never logs the plaintext value.

    Args:
        ssn (str): Nine-digit SSN, with or without dashes.
            Must match pattern: XXX-XX-XXXX or XXXXXXXXX.
        kms_client (KMSService): Initialized KMS service with
            a configured key ID.

    Returns:
        str: Base64-encoded KMS ciphertext.

    Raises:
        ValueError: If SSN format is invalid.
        KMSEncryptionError: If KMS key is unavailable or
            the caller lacks encrypt permissions.

    Examples:
        >>> ciphertext = await encrypt_ssn("123-45-6789", kms)
        >>> assert ciphertext.startswith("AQIC")
    """
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Docstring restates the code | Explain WHY, not what |
| Missing `Raises` for known exceptions | Document all raised exceptions |
| `param (Optional[str])` | `param (str \| None)` |
| No docstring on public API | Always document public functions/classes |
| Multi-line summary | One line only; use extended description for details |
