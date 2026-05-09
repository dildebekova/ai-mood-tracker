# AuraSpring — AI agent instructions

This is the **primary context** for any automated assistants (Cursor Agent, Claude, Codex, and similar). Use it when modifying the codebase; overlapping guidance appears in `.cursor/rules/` (`*.mdc`) and in the `.cursorfile` pointer at the repository root.

## Product

Web app focused on emotional well-being in spring: mood tracking, dashboard, resources, and a supportive **Gemini** chatbot (supportive tone, **not** medical advice).

## Stack

| Area | Technologies |
|------|----------------|
| Backend | Flask, Flask-SQLAlchemy |
| Data | SQLite (`sqlite:///auraspring.db`), models in `app.py` |
| Templates | Jinja2 under `templates/`, shared shell `base.html` |
| Styles/UI | Tailwind (`tailwind.config.js`), static assets in `static/` |
| AI | `google.generativeai`, model `gemini-1.5-flash`, response piped through `markdown` |
| Deploy | `Procfile` (typical Render setup) |

## Repository layout

```
app.py                 # Flask app, User / MoodEntry models, routes
templates/*.html       # pages; is_home / not_dashboard flags for navigation
static/                # SVG and front-end assets
```

## Environment variables

| Variable | Purpose |
|----------|---------|
| `SECRET_KEY` | Flask session secret (set explicitly in production) |
| `GEMINI_API_KEY` | Google AI key for `/chat` |

Never commit real secrets; locally use `.env` (ignored by git when listed in `.gitignore`).

## Routes (overview)

- `/`, `/about`, `/contact` — public pages.
- `/signup`, `/login`, `/logout` — session via `session['user_id']`.
- `/dashboard`, `/moodtracker`, `/ai_chatbot`, `/resources_library` — authenticated app area (redirect to `/login` if no session).
- `POST /chat` — JSON `{ "message": "..." }`, response `{ "reply": "<html>..." }`.

## Rules for agents when changing code

1. **Minimal diff**: touch only what the task requires; avoid opportunistic refactors.
2. **Match existing style**: same Flask/Jinja/Tailwind patterns and `render_template` variables.
3. **Security and AI ethics**: system prompt in `app.py` (`SYSTEM_PROMPT`) keeps support-only, no-medical-advice framing; preserve that principle when editing chat behavior.
4. **Database**: new models — manage schema via `db` / `create_all` as appropriate; for production scaling, SQLite limits apply (README notes optional PostgreSQL).

## Smoke run

```bash
python -m pip install -r requirements.txt
python app.py
```

## Cursor integration

Machine-readable project rules live in `.cursor/rules/` (`*.mdc`, with `alwaysApply` or `globs`). Root `.cursorfile` points to this document and to those rules.

## Vibe coding (AI-assisted development)

This repo is set up for **fast iteration with AI tools** (Cursor, Copilot, etc.):

| Artifact | Role |
|----------|------|
| `AGENTS.md` | Human + agent “source of truth” for stack, auth, routes, env, and change rules |
| `AGENT.md` | Short pointer to `AGENTS.md` |
| `.cursorfile` | Where Cursor-specific rules and docs live |
| `.cursor/rules/*.mdc` | Always-on or glob-scoped rules the IDE injects into the agent |
| `requirements.txt` | Reproducible `pip install` (matches README) |

When asking an agent to change the app, paste or reference **`AGENTS.md`** so behavior (sessions, `/chat` shape, Gemini ethics) stays consistent.

## Auth note

After login, **`/dashboard`**, **`/moodtracker`**, **`/ai_chatbot`**, and **`/resources_library`** require a session; unauthenticated users are redirected to **`/login`**. Public: `/`, `/about`, `/contact`, `/signup`, `/login`.
