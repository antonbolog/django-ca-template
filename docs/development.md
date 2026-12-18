# Development

The dev stack runs Django with `runserver` and mounts `./app` into the container, so code changes reload without a rebuild.

| Service | URL / port on the host |
| --- | --- |
| Django | <http://localhost:8022> |
| MySQL | `localhost:33066` |

## Commands

| Task | Compose | Make |
| --- | --- | --- |
| Build and start | `docker compose up --build` | `make up` |
| Stop | `docker compose down` | `make down` |
| Rebuild images | `docker compose build` | `make build` |
| Follow logs | `docker compose logs -f` | `make logs` |
| Apply migrations | `docker compose exec web python manage.py migrate` | `make migrate` |
| Create admin user | `docker compose exec web python manage.py createsuperuser` | `make createsuperuser` |

Make targets call the standalone `docker-compose` binary, not the `docker compose` plugin.
If `docker-compose.override.yml` exists, Make adds it automatically; the file is git-ignored and meant for local tweaks.

## Container startup

`entrypoint.sh` runs before the main command in both images:

1. Waits until `DATABASE_HOST:DATABASE_PORT` accepts connections.
2. Runs `python manage.py migrate --noinput`.
3. Executes the container command (`runserver` or `gunicorn`).

The admin user is not created automatically.

## Migrations

`.gitignore` excludes `**/migrations/*.py` except `__init__.py`, so migrations are generated per environment and not committed.
Remove that rule before adding apps whose schema must be the same across environments.

## Cleanup

`make prune` runs `docker system prune -af`, which removes unused images, containers and networks of every project on the host, not only this one.
