![CI/CD](https://github.com/membrana2030/kittygram_final/actions/workflows/main.yml/badge.svg)

# Kittygram: containerized deployment with CI/CD

A course project from the Yandex Practicum Python backend program. Kittygram is a small social app for
cat photos: users sign up, post their cats with a name, birth year and coat color, and browse other users' cats.

The Django REST backend, the React frontend and the checks in `tests/` were provided by the course
(their UI text and test messages are in Russian). **My part was the infrastructure:** containerizing the app,
the Nginx gateway, the production Compose file and the CI/CD pipeline that tested, built, published and
deployed it to a cloud server.

## What I built

- **Dockerfiles** for the backend (Gunicorn), the frontend (build stage that copies static files) and the Nginx gateway.
- **Docker Compose** for local runs and a separate `docker-compose.production.yml` that pulls images from Docker Hub.
- **Nginx gateway** that serves the React build and static/media files and proxies `/api/` and `/admin/` to the backend.
- **GitHub Actions pipeline** ([main.yml](.github/workflows/main.yml)) on every push to `main`:
  1. backend: flake8 and Django tests against a PostgreSQL service container;
  2. frontend: Jest tests;
  3. build and push three images to Docker Hub;
  4. deploy: copy the Compose file over SSH, pull, restart, run migrations and collect static files;
  5. Telegram notification on success.
- Secrets (Docker Hub, SSH key, Telegram token) live in GitHub Actions secrets; configuration comes from `.env`.

The production server was a course VM and is no longer running.

## Stack

Python, Django REST Framework, PostgreSQL, React, Nginx, Gunicorn, Docker, Docker Compose, GitHub Actions.

## Run locally

```bash
git clone https://github.com/membrana2030/kittygram_final.git
cd kittygram_final
cp .env.example .env        # then edit the values
docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic
```

The app is served by the gateway at http://localhost:9000.
