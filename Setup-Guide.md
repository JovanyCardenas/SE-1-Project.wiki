# Setup Guide

This page explains how to set up and run the project locally.

## Required Tools

Install these before running the project:

- Git
- Python
- pip
- Docker Desktop, if using Docker
- A code editor such as VS Code

## Clone The Repository

```bash
git clone https://github.com/JovanyCardenas/SE-1-Project.git
cd SE-1-Project
```

## Create A Virtual Environment

```bash
python -m venv .venv
```

Activate it.

On macOS/Linux:

```bash
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Create A `.env` File

Create a file named:

```text
.env
```

Use `.env.example` as the guide.

Example:

```env
SECRET_KEY=replace-this
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
CSRF_TRUSTED_ORIGINS=http://localhost:8000,http://127.0.0.1:8000
```

Do not commit `.env` to GitHub.

## Run Migrations

```bash
python manage.py migrate
```

## Create An Admin User

```bash
python manage.py createsuperuser
```

Follow the prompts to create a username, email, and password.

## Start The Development Server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

Admin page:

```text
http://127.0.0.1:8000/admin/
```

## Run With Docker

Build and start the project:

```bash
docker compose up --build
```

Open:

```text
http://localhost:8000/
```

Run migrations with Docker:

```bash
docker compose exec web python manage.py migrate
```

Create admin user with Docker:

```bash
docker compose exec web python manage.py createsuperuser
```

Stop Docker:

```bash
docker compose down
```

## Common Setup Problems

### Virtual Environment Is Not Active

If the terminal does not show `(.venv)`, activate it again.

```bash
source .venv/bin/activate
```

### Missing Dependencies

Run:

```bash
pip install -r requirements.txt
```

### Missing `.env`

If Django gives an error about `SECRET_KEY`, make sure `.env` exists and includes:

```env
SECRET_KEY=replace-this
```

### Database Errors

Run:

```bash
python manage.py migrate
```

### Port Already In Use

Use a different port:

```bash
python manage.py runserver 8001
```

Then open:

```text
http://127.0.0.1:8001/
```

## Confirm Everything Works

Before starting work, confirm:

- The server starts
- The home page loads
- The admin page loads
- Login/register pages load
- No errors appear in the terminal