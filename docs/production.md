# Production

The prod stack builds `Dockerfile.prod` and runs Django with gunicorn on port `8000`, without SSL.
The database port is not published to the host.

## Commands

| Task | Compose | Make |
| --- | --- | --- |
| Build and start | `docker compose -f docker-compose.prod.yml up --build` | `make prod-up` |
| Start in background | `docker compose -f docker-compose.prod.yml up -d --build` | `make prod-up-detached` |
| Stop | `docker compose -f docker-compose.prod.yml down` | `make prod-down` |
| Follow logs | `docker compose -f docker-compose.prod.yml logs -f` | `make prod-logs` |
| Rebuild images | `docker compose -f docker-compose.prod.yml build` | `make prod-build` |
| Rebuild without cache | `docker compose -f docker-compose.prod.yml build --no-cache` | - |
| Apply migrations | `docker compose -f docker-compose.prod.yml exec web python manage.py migrate` | `make prod-migrate` |
| Create admin user | `docker compose -f docker-compose.prod.yml exec web python manage.py createsuperuser` | `make prod-createsuperuser` |

## Gunicorn

Worker count, timeouts and logging live in `app/gunicorn.conf.py`.
Set `PRELOAD_APP=1` in `.env` to load the app before forking workers.

## Not production-ready yet

- `DEBUG`, `SECRET_KEY` and `ALLOWED_HOSTS` are hardcoded, see [Configuration](configuration.md#hardcoded-settings).
- Static files are not served: `collectstatic` is commented out in `entrypoint.sh`.
- `nginx/nginx.conf` is a sample reverse proxy config and is not referenced by any Compose file.
- There is no SSL termination.

To serve static files, either add an Nginx service using `nginx/nginx.conf` or add WhiteNoise.
