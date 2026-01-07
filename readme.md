# FastAPI + HTMX Todo App

> Simple, server-rendered todo app using FastAPI, HTMX v2, and Jinja2.

## Overview
- Server-side rendering with partial updates via HTMX.
- Inline editing, toggle complete, and delete actions.
- Client-side filtering (all/active/completed) with Alpine.js.
- In-memory storage (resets on server restart).

## Tech Stack
- FastAPI (`main.py`) with Jinja2 templates.
- HTMX v2 for partial HTML swaps.
- Alpine.js for small interactivity like filtering and toasts.
- Simple.css + local styles in `static/style.css`.

## Project Structure
- App entry: [main.py](main.py)
- Static assets: [static/](static/) (e.g., [static/style.css](static/style.css))
- Templates: [templates/index.html](templates/index.html), [templates/todos.html](templates/todos.html)

## Setup (Windows)
```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## Run (Development)
```powershell
fastapi dev main.py
```

## Run (Production-style)
```powershell
fastapi run main.py
```

## Routes
- GET `/` → render index page.
- GET `/todos` → returns `templates/todos.html` when `HX-Request` header is present; otherwise JSON list.
- POST `/todos` → create a todo; returns updated `todos.html`.
- PUT `/todos/{todo_id}` → update todo text; returns updated `todos.html`.
- POST `/todos/{todo_id}/toggle` → toggle completion; returns updated `todos.html`.
- POST `/todos/{todo_id}/delete` → delete a todo; returns updated `todos.html`.

## Notes
- Data is kept in-memory (`todos` list) and will reset on restart.
- HTMX targets the `#todos` list for partial swaps.
- Filtering is applied client-side after swaps using Alpine.js.

## License
MIT — see https://opensource.org/license/mit/
