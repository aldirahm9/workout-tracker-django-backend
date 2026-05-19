# Workout Tracker - AI Development Workflow

## Project Overview

Django REST API backend for a workout tracker. Built with Django, Django REST Framework, and PostgreSQL. JWT authentication, user-scoped workouts, and an exercise library with search.

## Tech Stack

- **Framework**: Django 5.x + Django REST Framework
- **Database**: PostgreSQL (SQLite for local dev)
- **Auth**: JWT via `djangorestframework-simplejwt`
- **Python**: 3.10+

## Project Structure

```
├── config/                  # Django settings & routing
├── apps/                    # Django apps (flat structure)
│   ├── users/               # Auth, registration, profiles
│   ├── workouts/            # Workouts & workout exercises
│   └── exercises/           # Exercise library, muscle groups
├── manage.py
├── requirements.txt
└── .env.example
```

## Coding Conventions

### Python / Django
- Use snake_case for functions, variables, and file names
- Use PascalCase for class names (models, serializers, views)
- Always use `settings.AUTH_USER_MODEL` instead of importing User directly
- Use `get_user_model()` in runtime code (serializers, views)
- Prefer `select_related()` and `prefetch_related()` to avoid N+1 queries
- Table names are explicit: `class Meta: db_table = "plural_name"`

### Imports
- Standard library first
- Third-party imports second
- Local imports last
- One blank line between groups

### Models
- Use explicit `db_table` in Meta
- Timestamps: `created_at` (auto_now_add), `updated_at` (auto_now)
- Foreign keys: use `related_name` always
- Use `null=True, blank=True` for optional fields

### Serializers
- Keep serializers thin, push logic to models or services
- Use `source=` for read-only nested fields instead of depth
- Override `create()`/`update()` only when handling nested writes

### Views
- Use DRF generic views (`ListCreateAPIView`, `RetrieveUpdateDestroyAPIView`)
- User-scoped data: filter queryset by `self.request.user`
- Custom permissions via `BasePermission` subclasses
- Use `django-filter` for filtering, `OrderingFilter` for ordering

### URLs
- Namespaced under app name (e.g., `workout-list-create`)
- Trailing slashes on all routes
- RESTful: collection at base, detail at `<pk>/`

### Error Handling
- Use DRF's built-in validation errors
- Return appropriate HTTP status codes (400, 401, 403, 404)
- Never expose internal tracebacks in production

## Workflow for Changes

When implementing or making changes, always follow this process:

1. **Create a new branch** from `main` with a descriptive name (e.g., `feature/add-edit-command`, `fix/priority-sorting`)
2. **Create a plan file** (`task/planned/TASK-XXX-PLAN-NAME.md`) in the `task/planned/` directory outlining the approach, steps, and expected outcomes
3. **Make the changes** following the plan and project conventions
4. **Push the branch** to origin
5. **Create a PR** targeting the `main` branch:

```bash
gh pr create \
  --base main \
  --head <branch-name> \
  --title "<PR title>" \
  --body "<PR description>"
```

- Include a summary of changes, related tasks, and any breaking changes in the PR description

### 6. Merge the PR

Always merge with **squash**:

```bash
gh pr merge <number> --squash --subject "<imperative-mood summary>"
```

The merge commit subject line must be in imperative mood, concise, and describe the entire PR's changes (e.g., "Add exercise search and filtering").

## Git Workflow

- Commit messages: imperative mood, concise ("Add exercise search filter")
- Small, focused commits — one logical change per commit
- Do not commit secrets, `.env` files, or `db.sqlite3`
- Run `python manage.py check` before committing

## Adding a New App

1. Create directory: `apps/new_app/{migrations,tests}/`
2. Create `__init__.py` in app and subdirectories
3. Create `apps.py`, `models.py`, `serializers.py`, `views.py`, `urls.py`
4. Add to `INSTALLED_APPS` in `config/settings.py`
5. Include URLs in `config/urls.py`
6. Run `python manage.py makemigrations`

## Testing

```bash
python manage.py test apps.users
python manage.py test apps.workouts
python manage.py test apps.exercises
python manage.py test  # all
```

- Use Django's `TestCase` for model tests
- Use DRF's `APITestCase` for API endpoint tests
- Test happy path, validation errors, and permission denial

## API Guidelines

- All endpoints except exercise list/detail and auth require JWT
- Paginated responses: `count`, `next`, `previous`, `results`
- Date fields: ISO 8601 format (`2026-05-07`)
- Timestamps: UTC with `Z` suffix
- Authentication header: `Authorization: Bearer <token>`

## Running Commands

```bash
# Activate venv
source venv/bin/activate

# Run server (must bind to 0.0.0.0 for external access)
python manage.py runserver 0.0.0.0:8000

# Migrations
python manage.py makemigrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Check project
python manage.py check
python manage.py showmigrations
```
