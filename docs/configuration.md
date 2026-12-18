# Configuration

Both Compose stacks read environment variables from `.env` in the repository root.
Start from the tracked template:

```bash
cp .env.example .env
```

`.env` is git-ignored; never commit it.

## Variables

| Variable | Read by | Purpose |
| --- | --- | --- |
| `MYSQL_DATABASE` | `db` container | Database created on first start |
| `MYSQL_USER` | `db` container | Application DB user |
| `MYSQL_PASSWORD` | `db` container | Application DB user password |
| `MYSQL_ROOT_PASSWORD` | `db` container | MySQL root password |
| `DATABASE_NAME` | `settings.py` | Django DB name |
| `DATABASE_USER` | `settings.py` | Django DB user |
| `DATABASE_PASSWORD` | `settings.py` | Django DB password |
| `DATABASE_HOST` | `settings.py`, `entrypoint.sh` | DB host, `db` inside Compose |
| `DATABASE_PORT` | `settings.py`, `entrypoint.sh` | DB port, `3306` inside Compose |
| `PRELOAD_APP` | `gunicorn.conf.py` | Set to `1` to enable gunicorn `preload_app` |

The `DATABASE_*` values must match the `MYSQL_*` values, because MySQL creates the user and Django connects with it.
The MySQL container applies `MYSQL_*` only when its data volume is empty; after changing them, recreate the volume with `docker compose down -v`, which deletes the local database.

## Hardcoded settings

`app/myproject/settings.py` does not read these from the environment yet:

- `SECRET_KEY` - the generated development key.
- `DEBUG` - always `True`.
- `ALLOWED_HOSTS` - empty, so with `DEBUG = True` Django accepts only `localhost`, `127.0.0.1` and `[::1]`.

Move them to environment variables before deploying anywhere public.
