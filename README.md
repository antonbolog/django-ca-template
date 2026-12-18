# Django Docker Template

Minimal Django project template running on Docker Compose with MySQL 8.0.
It ships two modes: local development with `runserver` and a lightweight production setup with `gunicorn`.

## Requirements

- Docker with Docker Compose

## Quick start

```bash
git clone https://github.com/antonbolog/django-ca-template.git
cd django-ca-template
cp .env.example .env
docker compose up --build
```

The app is available at <http://localhost:8022> and the admin at <http://localhost:8022/admin/>.

Create an admin user in a second terminal:

```bash
docker compose exec web python manage.py createsuperuser
```

Stop the stack with `docker compose down`.

## Documentation

- [Configuration](docs/configuration.md) - environment variables and what reads them.
- [Development](docs/development.md) - daily commands, Make targets, container startup.
- [Production](docs/production.md) - gunicorn mode and its current limitations.

## Project structure

```text
.
├── app/                     # Django project (myproject)
├── nginx/                   # Sample Nginx config, not wired into Compose yet
├── docs/                    # Project documentation
├── Dockerfile               # Dev image (runserver)
├── Dockerfile.prod          # Prod image (gunicorn)
├── docker-compose.yml       # Dev stack
├── docker-compose.prod.yml  # Prod stack, no SSL
├── entrypoint.sh            # Waits for the DB, applies migrations
├── Makefile                 # Shortcuts for Compose commands
└── requirements.txt
```
