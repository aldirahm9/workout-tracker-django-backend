# Product Requirements Document: Workout Tracker API

## 1. Overview

A Django REST API backend for a personal fitness tracker. Users can define workout types (e.g., Squat, Bench Press), organize them into sessions (e.g., "Monday Push Day"), and log exercises with individual sets. The API supports user authentication, full CRUD on all resources, and search/filtering.

## 2. Goals

- Allow users to create and manage a library of workout types
- Allow users to group exercises into dated sessions (gym visits)
- Allow users to log exercises with multiple sets (strength) or duration/distance (cardio)
- Support multiple exercise types: strength training and cardio
- Provide user-scoped data access (users only see their own data)
- Secure API with JWT authentication

## 3. User Stories

| ID | Story |
|----|-------|
| US-01 | As a user, I can register an account and log in via JWT |
| US-02 | As a user, I can create, view, update, and delete workout types |
| US-03 | As a user, I can create a session for a gym visit with a name and date |
| US-04 | As a user, I can log an exercise (e.g., Bench Press) within a session and add multiple sets with reps/weight |
| US-05 | As a user, I can log a cardio exercise with duration and distance instead of sets |
| US-06 | As a user, I can view my session history with filters (date) |
| US-07 | As a user, I can view all exercises and their sets within a session |
| US-08 | As a user, I can update or delete individual sets within an exercise |
| US-09 | As a user, I can search my workout types by name or muscle group |

## 4. Models

### 4.1 Workout (Workout Type)

A template/definition of a type of workout.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| name | CharField(100) | e.g. "Bench Press", "Running" |
| description | TextField | Optional |
| muscle_group | CharField(50) | e.g. "Chest", "Legs", "Full Body" |
| workout_type | CharField(50) | e.g. "Strength", "Cardio", "Flexibility" |
| created_by | FK -> User | The user who created this workout type |
| created_at | DateTime | auto_now_add |
| updated_at | DateTime | auto_now |

### 4.2 Session

A logged gym visit grouping multiple exercises together.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| user | FK -> User | Who performed the session |
| name | CharField(100) | Optional, e.g. "Push Day", "Leg Day" |
| date | Date | When the session occurred |
| notes | TextField | Optional |
| created_at | DateTime | auto_now_add |
| updated_at | DateTime | auto_now |

### 4.3 Exercise

A specific workout performed within a session. Strength exercises have child Set records; cardio exercises store duration/distance directly.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| session | FK -> Session | Which session this belongs to |
| workout | FK -> Workout | Which workout type |
| duration_minutes | IntegerField | Optional, for cardio exercises |
| distance_km | DecimalField | Optional, for cardio exercises |
| notes | TextField | Optional |
| created_at | DateTime | auto_now_add |
| updated_at | DateTime | auto_now |

### 4.4 Set

An individual set within a strength exercise.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| exercise | FK -> Exercise | Which exercise this set belongs to |
| set_number | IntegerField | Order of this set (1, 2, 3...) |
| reps | IntegerField | Number of repetitions |
| weight | DecimalField | Weight in kg |
| notes | TextField | Optional |
| created_at | DateTime | auto_now_add |
| updated_at | DateTime | auto_now |

### 4.5 User

Django's default user model extended via `settings.AUTH_USER_MODEL`.

## 5. API Endpoints

### 5.1 Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register/ | Register new user |
| POST | /api/auth/login/ | Obtain JWT pair |
| POST | /api/auth/refresh/ | Refresh JWT token |

### 5.2 Workouts

All endpoints require JWT auth. Scoped to the authenticated user.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/workouts/ | List user's workout types (paginated, filterable) |
| POST | /api/workouts/ | Create a new workout type |
| GET | /api/workouts/{id}/ | Get workout type detail |
| PUT | /api/workouts/{id}/ | Update workout type |
| DELETE | /api/workouts/{id}/ | Delete workout type |

Query parameters: `search` (name), `muscle_group`, `workout_type`, `ordering`.

### 5.3 Sessions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/sessions/ | List user's sessions (paginated, filterable) |
| POST | /api/sessions/ | Create a new session |
| GET | /api/sessions/{id}/ | Get session detail (includes exercise count) |
| PUT | /api/sessions/{id}/ | Update session |
| DELETE | /api/sessions/{id}/ | Delete session (cascades to exercises + sets) |

Query parameters: `date`, `date__gte`, `date__lte`, `ordering`.

### 5.4 Exercises (Nested Under Sessions)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/sessions/{session_id}/exercises/ | List exercises in a session (with nested sets) |
| POST | /api/sessions/{session_id}/exercises/ | Create exercise (optionally with nested sets) |
| GET | /api/sessions/{session_id}/exercises/{id}/ | Get exercise detail with sets |
| PUT | /api/sessions/{session_id}/exercises/{id}/ | Update exercise |
| DELETE | /api/sessions/{session_id}/exercises/{id}/ | Delete exercise (cascades to sets) |

### 5.5 Sets (Nested Under Exercises)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/sessions/{session_id}/exercises/{exercise_id}/sets/ | List sets for an exercise |
| POST | /api/sessions/{session_id}/exercises/{exercise_id}/sets/ | Add a set |
| GET | /api/sessions/{session_id}/exercises/{exercise_id}/sets/{id}/ | Get set detail |
| PUT | /api/sessions/{session_id}/exercises/{exercise_id}/sets/{id}/ | Update set |
| DELETE | /api/sessions/{session_id}/exercises/{exercise_id}/sets/{id}/ | Delete set |

## 6. Data Rules & Validation

- User-scoped: all data filtered through `user = request.user`
- Session.user is inferred from `request.user` on creation
- Exercise.session must belong to the requesting user
- Exercise.set must belong to an exercise owned by the requesting user
- Workout type `"Strength"`: at least one Set required, no duration/distance on exercise
- Workout type `"Cardio"`: `duration_minutes` or `distance_km` required, no Sets allowed
- `set_number` auto-increments per exercise if not provided
- Deleting a Workout type blocks if any Exercise references it
- Deleting a Session cascades to exercises and their sets
- Deleting an Exercise cascades to its sets

## 7. Tech Stack

| Component | Choice |
|-----------|--------|
| Framework | Django 5.x + Django REST Framework |
| Database | PostgreSQL (SQLite for local dev) |
| Auth | JWT via djangorestframework-simplejwt |
| CORS | django-cors-headers |
| Filtering | django-filter |
| Python | 3.10+ |

## 8. Non-Functional Requirements

- Paginated responses with `count`, `next`, `previous`, `results` structure
- ISO 8601 date/timestamps
- JWT expiry (access: 30 min, refresh: 1 day)
- Standard HTTP status codes (200, 201, 204, 400, 401, 403, 404)
- N+1 query prevention via `select_related` / `prefetch_related`

## 9. Out of Scope (V1)

- Routine templates (pre-built exercise collections, e.g. push/pull/legs) — deferred to V2
- Social features (share workouts, follow users)
- Progress charts / analytics
- Mobile push notifications
- OAuth social login
