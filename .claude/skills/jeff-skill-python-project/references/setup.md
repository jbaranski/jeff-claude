# Python Project Setup

1. Check `uv --version`. If missing, install with `brew install uv` (macOS) or `curl -LsSf https://astral.sh/uv/install.sh | sh`.
2. Versions written here are **minimums**, because the version you remember is usually older. Look up the newest and use it; never go below the minimum. `uv python list` shows the newest stable Python, and `uv add` picks current packages.

## Contents

- Layout
- Setup
- pyproject.toml
- .gitignore

## Layout

```
project-root/
├── src/
│   └── package_name/
│       ├── __init__.py
│       └── main.py
├── tests/
│   └── test_main.py
├── pyproject.toml
├── uv.lock                 # committed
├── .python-version
└── README.md
```

`.python-version` holds the latest stable Python (`3.15` or newer).

## Setup

```bash
uv init --package project-name   # src layout with a build backend and .python-version
cd project-name
uv add --dev pytest pytest-cov ruff
mkdir tests
```

Then merge the tool configuration below into the generated `pyproject.toml`.

## pyproject.toml

```toml
[project]
name = "package-name"
version = "0.1.0"
description = "Project description"
readme = "README.md"
requires-python = ">=3.15"
dependencies = []

[dependency-groups]
dev = [
    "pytest>=9.2.0",
    "pytest-cov>=7.1.0",
    "ruff>=0.17.8",
]

# Keep the [build-system] block exactly as `uv init` generated it: uv_build, pinned to uv's own version range.
[build-system]
requires = ["uv_build>=<uv-version>,<<next-uv-minor>>"]
build-backend = "uv_build"

[tool.ruff]
line-length = 120
target-version = "py315"

[tool.ruff.lint]
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
]

[tool.pytest]
testpaths = ["tests"]
addopts = [
    "--strict-markers",
    "--strict-config",
    "--cov=src",
    "--cov-report=term-missing",
    "--cov-fail-under=80",
]

[tool.coverage.run]
source = ["src"]
```

`[tool.pytest]` is pytest 9's native TOML table: values keep their TOML types. Don't use the legacy
`[tool.pytest.ini_options]` table (it reads every value as a string), and never both in one file — pytest rejects that.

Dev tools live in `[dependency-groups]` (what `uv add --dev` writes); `uv sync` installs the `dev` group by default.

## .gitignore

```
__pycache__/
*.py[cod]
.pytest_cache/
.ruff_cache/
htmlcov/
.coverage
.venv/
dist/
build/
*.egg-info/
```
