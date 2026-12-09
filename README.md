# TaskFlow — Flask Task Manager

A small task-management web application built with Python, Flask, SQLite, and Docker. Create tasks, add descriptions, mark tasks complete, delete tasks, and filter the task list.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
python app.py
```

Open http://localhost:5000. The SQLite database is created automatically in `data/tasks.db`.

## Build and run with Docker

```bash
docker build -t taskflow:latest .
docker run --rm -p 5000:5000 -v taskflow-data:/app/data -e SECRET_KEY='replace-this-value' taskflow:latest
```

Open http://localhost:5000. Health endpoint: http://localhost:5000/health.

## Run with Docker Compose

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f web
docker compose down
```

The named `task_data` volume preserves SQLite data when the container is recreated. `docker compose down -v` also removes that data.

## Configuration

- `SECRET_KEY`: Flask session signing key. Set a long random value outside local development.
- `DATABASE_PATH`: SQLite database file path (default `data/tasks.db`).
- `PORT`: local Flask development-server port (default `5000`; Gunicorn in the image binds to 5000).

## Container notes

The image uses Python 3.12 slim, runs Gunicorn as a non-root user, exposes port 5000, and includes a `/health` Docker health check. For an internet-facing production deployment, add CSRF protection, authentication/authorization, HTTPS, and a managed database as appropriate.

## Project structure

```text
.
├── app.py
├── templates/index.html
├── static/style.css
├── requirements.txt
├── Dockerfile
├── compose.yaml
├── .dockerignore
├── .gitignore
└── .env.example
```
