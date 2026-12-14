# Lexora

English vocabulary learning application and Data Engineering practice project.

## Development Environment

The Docker Compose configuration provides PostgreSQL and SeaweedFS with separate persistent volumes and healthchecks. Setup and verified smoke tests are documented in [setup.md](setup.md).

Run the following commands inside WSL/Linux, from this repository directory:

```bash
cp -n .env.example .env
nano .env
# Set non-empty POSTGRES_PASSWORD, SEAWEEDFS_ACCESS_KEY, and SEAWEEDFS_SECRET_KEY.
docker compose config -q
docker compose config --services
docker compose up -d --wait --wait-timeout 120
docker compose ps -a
docker compose exec postgres psql -U lexora_dev -d lexora -c 'SELECT current_database(), current_user;'
```

Expected results: the service list contains `postgres` and `seaweedfs`, both containers are healthy, and the SQL query returns database `lexora` and user `lexora_dev`.

SeaweedFS startup and smoke tests have been confirmed on Ubuntu under WSL. See the verification records in setup.md.

PostgreSQL 17 is an initial development choice, not a finalized project-wide version. PySpark has passed local smoke tests. SeaweedFS has passed S3 and Spark S3A write and read smoke tests. Airflow, Delta Lake, and Metabase will be added in subsequent setup steps. This configuration does not yet implement a data pipeline or the application.

## Local Configuration

The database is exposed on `127.0.0.1:5432` by default. Change `POSTGRES_PORT` in `.env` if the host port is occupied. SeaweedFS exposes S3 at `http://127.0.0.1:8333` by default, with bucket `lexora` and a persistent `seaweedfs_data` volume. Change `SEAWEEDFS_S3_PORT` if the host port is occupied. Keep `.env` local; commit only `.env.example`.

Use `docker compose stop` to stop services or `docker compose down` to remove containers while retaining database storage. Do not add `--volumes` when you need to keep the database.
