# Python Project

A bare-bones Python project template.

## Directory Structure

```text
.
├── main.py
├── pyproject.toml
├── uv.lock
├── .gitignore
├── README.md
└── tests/
    └── test_main.py
```

## Quick Start

This project uses [uv](https://docs.astral.sh/uv/) for dependency and virtual environment management.

### 1. Install Dependencies
```bash
uv sync
```
This creates a `.venv/` and installs dependencies from `pyproject.toml` / `uv.lock`.

### 2. Run Main Program
```bash
uv run main.py
```

### 3. Run Tests
```bash
uv run python -m unittest discover tests
```

### Adding a Dependency
```bash
uv add <package>
```

### Lint / Format
```bash
uv run ruff check .
uv run ruff format .
```
