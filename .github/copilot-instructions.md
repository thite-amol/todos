# Copilot Instructions for FastAPI Todo CRUD Demo

You are assisting with a FastAPI + SQLite Todo CRUD application.

## Project Goals

- Build a clean FastAPI backend for Todo CRUD operations.
- Use SQLite for local persistence.
- Use Pydantic for request and response validation.
- Use pytest for automated tests.
- Use pre-commit tools for code quality.
- Generate clean, reviewable GitHub pull requests linked to Jira tickets.

## Architecture Rules

- Keep route handlers thin.
- Put API routes under `app/api`.
- Put Pydantic schemas under `app/schemas`.
- Put database models under `app/models`.
- Put database/session setup under `app/db`.
- Put business logic under `app/services`.
- Put persistence logic under `app/repositories`.
- Put tests under `tests`.

## FastAPI Rules

- Use `APIRouter`.
- Use explicit response models.
- Raise `HTTPException(status_code=404, detail="Todo not found")` for missing todos.
- Validate input using Pydantic.
- Do not put SQL/database logic directly in route handlers.

## Todo Domain Rules

Todo fields:

- id
- title
- description
- is_completed
- priority
- created_at
- updated_at

Allowed priority values:

- low
- medium
- high

Validation:

- title is required.
- title must not be blank.
- priority defaults to medium.
- is_completed defaults to false.

## Testing Rules

- Use pytest.
- Add tests for success and failure scenarios.
- Use isolated SQLite database for tests.
- Do not make tests dependent on execution order.

## Code Quality Rules

Generated code should pass:

- ruff (lint + format — replaces black and isort)
- mypy
- pytest
- pre-commit (`pre-commit run --all-files`)

## Coding Standards

The `.github/instructions/` folder is the **single source of truth** for all coding standards.
Always load and follow the relevant instruction files before writing code:

| File | Applies to |
|---|---|
| `python.instructions.md` | All `*.py` files |
| `docstring.instructions.md` | All `*.py` docstrings |
| `fastapi.instructions.md` | `router.py`, `schemas.py`, `dependencies.py`, `main.py`, `service.py` |
| `tests.instructions.md` | `tests/**/*.py` |
| `doc.instructions.md` | README, PR descriptions, changelogs |

## Development Workflow

Use `.github/prompts/workflow.prompt.md` to run the full cycle:

```
Jira ticket → plan (planner agent) → implement (fastapi-implementer agent)
    → pytest → pre-commit run --all-files → PR (prepare-pr prompt)
```

### Jira Integration
- Open tickets using the Atlassian Jira VS Code extension.
- Use `analyze-jira-ticket` prompt for planning, `implement-todo-ticket` prompt for implementation.
- Reference the ticket ID in every commit message: `TODO-<id>: <description>`.

### Pre-commit
Run `pre-commit run --all-files` before every commit.
If it fails, use the `fix-precommit` prompt with the error output.

### Pull Requests
Use the `prepare-pr` prompt to generate PR content.
Branch naming: `TODO-<id>-<short-slug>`.

## GitHub Pull Request Rules

When preparing PR content, include:

- Jira ticket ID
- Summary
- Implementation details
- Test evidence
- Risk
- Rollback plan
- Reviewer checklist
