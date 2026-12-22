# TASK MANAGER API

[![Tests](https://github.com/3-lliott/task_manager_api/actions/workflows/tests.yml/badge.svg?branch=assignment)](https://github.com/3-lliott/task_manager_api/actions/workflows/tests.yml)

A RESTful API built with FastAPI, SQLAlchemy, and SQLite for managing tasks and categories. It includes JWT authentication, password hashing, and role-based access control.

## Setup

This project uses [uv](https://docs.astral.sh/uv/) to manage Python dependencies.

1. Install uv by following the [official installation guide](https://docs.astral.sh/uv/getting-started/installation/).
2. Clone the repository and move into the project directory.
3. Create a virtual environment and install the dependencies:

```bash
uv venv
uv pip install -r requirements.txt
```

4. Activate the virtual environment:

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

5. Run the API:

```bash
uv run uvicorn main:app --reload
```

The interactive API documentation is available at `http://127.0.0.1:8000/docs`.

## Running Tests

```bash
uv run --no-sync pytest
```

## Running with Docker

To start the API and PostgreSQL using Docker Compose, configure the variables in your `.env` file using `.env.example` as a guide, then run:

```bash
docker compose up --build
```

## Authentication

1. **Sign up:** Send a POST request to `/api/v1/auth/signup` with a username and password.
2. **Log in:** Send a POST request to `/api/v1/auth/login` using your credentials to receive a JWT access token.
3. **Access protected endpoints:** Include the token in your request header:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Use the token when calling protected task endpoints. You can also click **Authorize** in Swagger UI (`/docs`) and enter your login credentials.
