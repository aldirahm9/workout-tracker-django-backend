# Workout Tracker API

> **Educational Project** — This repository is built for learning purposes, exploring Django REST Framework and AI-assisted development workflows.

Django REST Framework backend for tracking workouts, exercises, and muscle groups.

## Status

Project scaffold — configuration layer is in place. Custom apps (`users`, `workouts`, `exercises`) have not been built yet.

### What exists

- Django project configuration (`config/`) with settings, URL routing, ASGI/WSGI entry points
- Environment-based settings via `python-decouple` (supports PostgreSQL + SQLite)
- CORS configuration via `django-cors-headers`
- Placeholder apps: `apps/exercises/` and `apps/workouts/` (directories created, no source files yet)
- A hello-world health-check endpoint at `/api/hello/`

### What needs to be built

- `apps/users/` — JWT authentication, registration, profile
- `apps/workouts/` — Workout CRUD with nested exercises
- `apps/exercises/` — Exercise library with muscle group categorization and search
- DRF configuration and JWT settings in `config/settings.py`
- Models, serializers, views, and URL routing for each app

## Prerequisites

- Python 3.10+
- PostgreSQL (or SQLite for local dev)

## Setup

### 1. Create virtual environment and install dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` with your settings:

```ini
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=*

DB_ENGINE=django.db.backends.postgresql
DB_NAME=workout_tracker
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5432
```

**Using SQLite for quick local dev:**

```ini
DB_ENGINE=django.db.backends.sqlite3
DB_NAME=db.sqlite3
```

Leave `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` blank or remove them when using SQLite.

### 3. Run migrations

```bash
python manage.py migrate
```

### 4. Create a superuser (optional)

```bash
python manage.py createsuperuser
```

### 5. Run the server

```bash
python manage.py runserver
```

The API is available at `http://localhost:8000/api/`

## Available Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/hello/` | Health check (public) |

```bash
curl http://localhost:8000/api/hello/
```

Response:

```json
{"message": "Hello, World!"}
```

The admin interface is available at `/admin/`.

## Planned Architecture

Once built out, the project will contain three Django apps:

- **`apps/users/`** — Custom user model, JWT auth (register, login, refresh, profile)
- **`apps/workouts/`** — Workout CRUD with nested `WorkoutExercise` items, user-scoped
- **`apps/exercises/`** — Exercise library with muscle groups, search, and filtering

See `AGENTS.md` for coding conventions and development workflow.
