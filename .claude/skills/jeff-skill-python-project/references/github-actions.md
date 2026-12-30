# Python CI Steps

Skeleton and rules: `jeff-skill-github-actions`. Add these steps after checkout:

```yaml
- uses: astral-sh/setup-uv@<commit-sha> # <tag>
  with:
    enable-cache: true
- run: uv sync --locked # fails if uv.lock is out of date
- run: uv run ruff check .
- run: uv run ruff format --check .
- run: uv run pytest # enforces 80% coverage
```
