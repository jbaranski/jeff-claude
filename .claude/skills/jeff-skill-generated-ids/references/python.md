# Python generator

```python
import re
import secrets
import string

ALPHABET = string.ascii_lowercase + string.digits
ID_LENGTH = 8
ID_PATTERN = re.compile(r"[a-z0-9]{8}")


def generate_id() -> str:
    return "".join(secrets.choice(ALPHABET) for _ in range(ID_LENGTH))


def is_valid_id(value: str) -> bool:
    # fullmatch, not match with "$", which also accepts a trailing newline.
    return ID_PATTERN.fullmatch(value) is not None
```
