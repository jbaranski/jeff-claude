---
name: jeff-skill-python-project
description: Python standards — 3.15+, uv, ruff, pytest with 80% coverage, modern type hints, Google-style docstrings — plus on-demand references for project setup, CI and AWS Lambda. Use whenever writing, changing, testing or reviewing Python, and when creating or configuring a project.
---

# Python

## Code

- Type hints on every signature, in modern syntax: `X | None`, `list[str]`, `collections.abc`. Avoid `Any`.
- Google-style docstrings on public functions and classes, with `Raises:` where it applies.
- `pathlib.Path` for paths, dataclasses for plain data, `Enum` for fixed value sets.
- Catch specific exceptions only, never swallow them, and chain with `raise ... from err`.
- SQL takes parameters. Validate outside input before it reaches a query, shell or file path.
- `secrets`, never `random`, for anything security-relevant.

## Dependencies

Managed by uv, with `uv.lock` committed. Few and deliberate: pydantic, pandas and httpx only when explicitly requested.

## Checks

New behavior has a test, in `tests/`, with `@pytest.mark.parametrize` where cases share a shape. Before work is done, this passes, including 80% coverage:

```bash
uv run ruff check . && uv run ruff format --check . && uv run pytest
```

## References (read on demand)

| Read                                                         | When                                                             |
| ------------------------------------------------------------ | ---------------------------------------------------------------- |
| [references/setup.md](references/setup.md)                   | Creating a project, or changing `pyproject.toml` or `.gitignore` |
| [references/aws-lambda.md](references/aws-lambda.md)         | Writing or reviewing Lambda code                                 |
| [references/github-actions.md](references/github-actions.md) | Creating or changing the CI workflow                             |
