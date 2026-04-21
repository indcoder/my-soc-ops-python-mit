# Project Guidelines

## Mandatory Development Checklist

Complete all items before considering a change done:

```bash
[ ] Lint: uv run ruff check .
[ ] Build/Sync: uv sync
[ ] Test: uv run pytest
```

## Core Commands

- Run app: uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
- Dev URL: http://localhost:8000

## Architecture

Keep boundaries clear:

- `app/models.py`: immutable domain models and enums
- `app/game_logic.py`: pure game rules and board/bingo logic
- `app/game_service.py`: session-scoped state transitions and orchestration
- `app/main.py`: FastAPI routes, session cookie wiring, and template rendering
- `app/templates/components/`: HTMX-driven partial UI updates

Extend the right layer; do not mix concerns.

## Conventions

- Models are frozen (`ConfigDict(frozen=True)`); use `model_copy(update={...})` for changes.
- Keep `app/game_logic.py` side-effect free.
- Preserve server-rendered HTMX partial updates.
- Reuse utilities in `app/static/css/app.css` before adding new classes.

## Pitfalls and Gotchas

- Session data is in-memory (`_sessions`), so reload/restart resets active games.
- The board shape is currently fixed around a 5x5 layout and free-space center assumptions.
- Do not use VS Code Simple Browser for app preview; use an external browser if preview is needed.

## Link First

Prefer links over duplicated guidance:

- Project overview: `README.md`
- Contribution policy: `CONTRIBUTING.md`
- Workshop flow: `workshop/GUIDE.md`
- Setup/context: `workshop/00-overview.md`, `workshop/01-setup.md`
- Frontend guidance: `.github/instructions/frontend-design.instructions.md`
- CSS utilities: `.github/instructions/css-utilities.instructions.md`
- Global browser rule: `.github/instructions/general.instructions.md`
