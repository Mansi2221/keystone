# Contributing to Keystone

Thank you for your interest in contributing! This guide covers the development
workflow, testing requirements, and coding standards.

## Prerequisites

- Python 3.12+
- Docker and Docker Compose (for Postgres and Cerbos)
- [uv](https://docs.astral.sh/uv/) package manager

## Setup

```bash
cp .env.example .env          # configure environment
docker compose up -d postgres cerbos
uv sync --extra dev
PROFILE=local python -m company.seed
```

## Development Workflow

1. **Create a branch** from `main` for your change.
2. **Write tests** for new functionality -- the CI gate requires all tests to
   pass before merge.
3. **Run the full check suite locally** before pushing:

```bash
make lint          # ruff check + ruff format --check
make test-unit     # fast unit tests, no DB needed
make test          # full suite including integration tests
```

## Coding Standards

- **Formatter / linter**: ruff (config in `pyproject.toml`). Run `make format`
  to auto-fix.
- **Type annotations**: all new code should include type hints. The project uses
  `mypy --strict`.
- **Line length**: 130 characters.
- **Imports**: sorted by ruff's isort rules (stdlib, third-party, local).

## Testing

| Command              | What it runs                        |
|----------------------|-------------------------------------|
| `make test-unit`     | Unit tests (no external services)   |
| `make test-integration` | Integration tests (needs Postgres) |
| `make test`          | All tests                           |

Security tests live in `tests/` with the `@pytest.mark.security` marker.

## Security Considerations

Keystone enforces permissions in code, not in prompts. When adding or modifying
tool calls:

- **Policy checks** go in `agent/guards.py` (`check_tool_permission`).
- **RLS policies** go in `company/rls.py`.
- **Canary registration** happens in the generators under `company/generators/`.
- Never allow the LLM to set or override the principal.

If you discover a vulnerability, please follow the process in
[SECURITY.md](SECURITY.md) instead of opening a public issue.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/) style:

```
feat: add bulk employee search to HR MCP server
fix: prevent cache key collision across users
docs: update ablation results table
```

## Pull Requests

- Reference any related issue in the PR description.
- Ensure CI passes (lint, unit tests, Cerbos policy tests, security tests).
- Keep PRs focused -- one logical change per PR.

## Reporting Issues

Open a GitHub issue with:
- Steps to reproduce
- Expected vs actual behavior
- Python version and OS
