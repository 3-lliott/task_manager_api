# Task Manager API

[![Tests](https://github.com/3-lliott/task_manager_api/actions/workflows/tests.yml/badge.svg?branch=assignment)](https://github.com/3-lliott/task_manager_api/actions/workflows/tests.yml)

A RESTful task management API built with **FastAPI**, **SQLAlchemy**, and **PostgreSQL/SQLite**. It supports user authentication, task ownership, category management, and role-based access control.

## Features

- User registration and login with JWT bearer authentication.
- Password hashing using `pwdlib`.
- Task creation, retrieval, updating, and deletion.
- User-specific task ownership: regular users can access their own tasks, while admins can access all tasks.
- Category management with admin-only create, update, and delete operations.
- Admin endpoint for promoting an existing user to admin.
- Database schema migrations with Alembic.
- Automated tests with pytest and GitHub Actions.
- Docker Compose setup for running the API with PostgreSQL.

## Technology Stack

- Python 3.11
- FastAPI
- SQLAlchemy
- SQLite for local development; PostgreSQL for Docker Compose deployment
- Alembic
- JWT authentication
- uv for dependency installation
- Docker and Docker Compose
- pytest

## Local Setup

### Prerequisites

- Python 3.11
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

### 1. Clone the repository

```bash
git clone https://github.com/3-lliott/task_manager_api.git
cd task_manager_api
```

### 2. Create and activate a virtual environment

```bash
uv venv
```

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
uv pip install -r requirements.txt
```

### 4. Configure environment variables

Create a local `.env` file from the example:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**macOS/Linux:**

```bash
cp .env.example .env
```

Open `.env` and replace the example `SECRET_KEY` and `POSTGRES_PASSWORD` values with your own values. Do not commit your real `.env` file.

For local development, the application uses SQLite by default and creates/uses `tasks.db` in the project directory. The PostgreSQL variables are used by the Docker Compose setup.

### 5. Apply database migrations

```bash
uv run --no-sync alembic upgrade head
```

### 6. Start the API

```bash
uv run --no-sync uvicorn main:app --reload
```

The interactive API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

## Running Tests

Set a test secret and run pytest:

**Windows PowerShell:**

```powershell
$env:SECRET_KEY = "test-secret-key-for-task-manager-tests-32-characters"
uv run --no-sync pytest
```

**macOS/Linux:**

```bash
SECRET_KEY="test-secret-key-for-task-manager-tests-32-characters" uv run --no-sync pytest
```

## Running with Docker Compose

Make sure Docker Desktop is running and that your `.env` file is configured using `.env.example`. Then run:

```bash
docker compose up --build
```

Docker Compose starts the API and PostgreSQL. The application waits for the database health check and applies Alembic migrations before starting the API.

To stop the containers:

```bash
docker compose down
```

## Authentication

1. **Sign up:** Send a `POST` request to `/api/v1/auth/signup` with a username and password.
2. **Log in:** Send a `POST` request to `/api/v1/auth/login` using form data containing your username and password. A successful login returns a JWT access token.
3. **Access protected endpoints:** Include the token in the request header:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

You can also use the **Authorize** button in Swagger UI (`/docs`) to authenticate.

## API Design

See [API_DESIGN.md](API_DESIGN.md) for the endpoint reference, authentication requirements, data models, and HTTP status codes.

## Deployment

The deployed API and interactive documentation are available at:

- API documentation: https://task-manager-api-6fa8.onrender.com/docs

