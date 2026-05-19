# Phase 1: Project Scaffold & Configuration

## Objective

Configure Django project with DRF, CORS, JWT authentication, and django-filter. Ensure all foundational packages are wired up so subsequent phases can focus on app logic.

## Scope

### Files to modify

- `config/settings.py` — add installed apps, DRF config, JWT config, CORS config

### Files to create

- None

### Specific changes

1. Add to `INSTALLED_APPS`:
   - `rest_framework`
   - `corsheaders`
   - `django_filters`
   - `rest_framework_simplejwt`

2. Add `corsheaders.middleware.CorsMiddleware` to `MIDDLEWARE` (at top)

3. Add `REST_FRAMEWORK` dict:
   - `DEFAULT_AUTHENTICATION_CLASSES`: JWT auth via `rest_framework_simplejwt.authentication.JWTAuthentication`
   - `DEFAULT_PERMISSION_CLASSES`: default `rest_framework.permissions.IsAuthenticated`
   - `DEFAULT_PAGINATION_CLASS`: `rest_framework.pagination.PageNumberPagination`
   - `PAGE_SIZE`: 10
   - `DEFAULT_FILTER_BACKENDS`: `django_filters.rest_framework.DjangoFilterBackend`, `rest_framework.filters.SearchFilter`, `rest_framework.filters.OrderingFilter`

4. Add `SIMPLE_JWT` dict:
   - `ACCESS_TOKEN_LIFETIME`: timedelta(minutes=30)
   - `REFRESH_TOKEN_LIFETIME`: timedelta(days=1)

5. Keep existing CORS setting (`CORS_ALLOW_ALL_ORIGINS = DEBUG`)

## Dependencies

- None (foundational phase)

## Acceptance Criteria

- [ ] `python manage.py check` passes with no errors
- [ ] `python manage.py check --deploy` passes (no security warnings)
- [ ] DRF browsable API renders at `/api/hello/`
- [ ] CORS headers present on responses

## Test Plan

```bash
python manage.py check
python manage.py check --deploy
```
