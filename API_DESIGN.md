# API Design

## Base URL

All application endpoints use the `/api/v1` prefix.

Local development:

```text
http://127.0.0.1:8000/api/v1
```

## Authentication and Authorization

The API uses JWT bearer authentication.

- Users register with a username and password.
- Passwords are hashed before being stored.
- Login accepts form data containing `username` and `password`, and returns an access token.
- Protected endpoints require an `Authorization: Bearer <token>` header.
- New accounts receive the `user` role by default.
- Regular users can access and manage only their own tasks.
- Admin users can access all tasks and manage categories.
- Only an existing admin can promote another user to the admin role.

## Endpoints

The paths in the tables below are relative to the base URL.

### Authentication

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| POST | `/auth/signup` | Register a user | Public |
| POST | `/auth/login` | Log in and obtain a JWT | Public |

**Signup request:**

```json
{
  "username": "elliot",
  "password": "password123"
}
```

**Login:** Accepts form data containing `username` and `password`.

**Successful login response:**

```json
{
  "access_token": "jwt_token",
  "token_type": "bearer"
}
```

### Tasks

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| POST | `/tasks` | Create a task for the authenticated user | Required |
| GET | `/tasks` | Get the authenticated user's tasks; admins get all tasks | Required |
| GET | `/tasks/{task_id}` | Get a task by ID | Owner or admin |
| PATCH | `/tasks/{task_id}` | Partially update a task | Owner or admin |
| DELETE | `/tasks/{task_id}` | Delete a task | Owner or admin |

**Create task request:**

```json
{
  "title": "Study FastAPI",
  "description": "Complete the assignment",
  "category_id": 1
}
```

The task owner is assigned from the authenticated user. Clients cannot choose or change the task owner through the task request schema.

Regular users can only retrieve, update, and delete their own tasks. Admins can perform these operations on any task.

### Categories

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| POST | `/categories` | Create a category | Admin only |
| GET | `/categories` | Get all categories | Required |
| GET | `/categories/{category_id}` | Get a category by ID | Required |
| PUT | `/categories/{category_id}` | Update a category | Admin only |
| DELETE | `/categories/{category_id}` | Delete a category | Admin only |
| GET | `/categories/{category_id}/tasks` | Get tasks in a category | Required |

Regular users see only their own tasks when retrieving tasks in a category. Admins can see all tasks in that category.

A task can exist without a category. Setting `category_id` to `null` when updating a task removes its category association without deleting the task. When a category is deleted, its tasks are retained and their `category_id` values are set to `null`.

### Admin

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| GET | `/tasks` | Retrieve all tasks (admin users only receive all tasks; regular users receive their own) | Required; results depend on role |
| PATCH | `/users/{user_id}/admin` | Promote an existing user to admin | Admin only |

The task listing endpoint is shared by regular users and admins. The API checks the authenticated user's role to determine which tasks they can retrieve.

A regular user attempting to promote another user receives `403 Forbidden`. An admin attempting to promote a user ID that does not exist receives `404 Not Found`.

## Data Models

### User

| Field | Type | Description |
| --- | --- | --- |
| id | Integer | Primary key |
| username | String | Unique username |
| hashed_password | String | Hashed password; never returned by the user response |
| role | String | User role (`user` or `admin`) |

### Task

| Field | Type | Description |
| --- | --- | --- |
| id | Integer | Primary key |
| title | String | Required task title |
| description | String / null | Task description |
| completed | Boolean | Completion status; defaults to `false` |
| category_id | Integer / null | Optional category foreign key |
| owner_id | Integer | User foreign key |

### Category

| Field | Type | Description |
| --- | --- | --- |
| id | Integer | Primary key |
| name | String | Unique category name |
| description | String / null | Optional category description |

## HTTP Status Codes

| Status | Meaning |
| --- | --- |
| 200 | Successful request, including successful update and deletion responses |
| 201 | Resource created |
| 400 | Invalid request, duplicate username/category, or invalid category ID |
| 401 | Missing or invalid authentication credentials |
| 403 | Authenticated user does not have permission |
| 404 | Requested task, category, or user not found |
| 422 | Request validation error |

## Database Migrations

Alembic is used to manage database schema changes.

Apply migrations using:

```bash
uv run --no-sync alembic upgrade head
```

Check whether model changes require a migration:

```bash
uv run --no-sync alembic check
```
