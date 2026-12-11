# Lexora

English vocabulary learning application and Data Engineering practice project.

## Development Environment

The initial Docker Compose setup provides PostgreSQL with persistent storage and a readiness healthcheck. Setup and verification instructions are in [the development environment guide](../r&d/development-environment.md).

Run the following commands inside WSL/Linux, from this repository directory:

```bash
cp -n .env.example .env
nano .env
# Set a non-empty POSTGRES_PASSWORD, save, and exit the editor.
docker compose config -q
docker compose config --services
docker compose up -d --wait --wait-timeout 120
docker compose ps -a
docker compose exec postgres psql -U lexora_dev -d lexora -c 'SELECT current_database(), current_user;'
```

Expected results: the service list contains `postgres`, the container is healthy, and the SQL query returns database `lexora` and user `lexora_dev`.

The configuration is prepared; container startup has not been verified in the authoring session because Docker is unavailable and WSL access is denied.

PostgreSQL 17 is an initial development choice, not a finalized project-wide version. Airflow, Spark, Object Storage, and Metabase will be added in subsequent setup steps. This configuration does not yet implement a data pipeline or the application.

## Local Configuration

The database is exposed on `127.0.0.1:5432` by default. Change `POSTGRES_PORT` in `.env` if the host port is occupied. Keep `.env` local; commit only `.env.example`.

Use `docker compose stop` to stop services or `docker compose down` to remove containers while retaining database storage. Do not add `--volumes` when you need to keep the database.
