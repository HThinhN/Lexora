# Lexora Local Setup

This guide covers local setup on native Ubuntu and Ubuntu under WSL. The original setup was verified on Ubuntu 26.04 under WSL. Add each new component after its installation and smoke test succeed. For each component, record what it enables for Lexora, why it comes at that point, the commands and working directory, and the expected results.

## 1. Docker Engine and Docker Compose

Docker runs Lexora's local services in containers. Compose provides a repeatable way to configure and start those services, beginning with PostgreSQL.

The working setup used Ubuntu's `docker.io` and `docker-compose-v2` packages. The observed versions were Docker `29.1.3` and Docker Compose `2.40.3+ds1-0ubuntu1`. Package updates may change these versions.

### Choose where to run the commands

**Native Ubuntu (24.04 LTS or 26.04 LTS).** Open Terminal on the Ubuntu machine and continue to the Docker installation below. The installation uses Ubuntu's Docker packages. [Ubuntu 24.04 Docker Compose package](https://packages.ubuntu.com/noble-updates/docker-compose-v2)

**Ubuntu 26.04 under WSL.** This path uses the Ubuntu distribution installed on Windows. Open it from Windows PowerShell.

```powershell
wsl -d Ubuntu-26.04
```

### Install and verify Docker

Run these commands from any directory in your Ubuntu terminal. They install Docker Engine and Compose and start the Docker service for Lexora.

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2
sudo systemctl start docker
systemctl is-active docker
```

The service should report `active`. Verify that the CLI can reach the Docker daemon, Compose is installed, and Docker can run a container.

```bash
sudo docker version
sudo docker compose version
sudo docker run --rm hello-world
```

`docker version` should show **Client** and **Server**, Compose should report its version, and the test container should print `Hello from Docker!`. The first run downloads the test image if needed. The commands below use `sudo` because the development account received a Docker socket permission error when running Docker directly.

If systemd is unavailable in WSL, see the [WSL and systemd documentation](https://learn.microsoft.com/windows/wsl/systemd).

## 2. PostgreSQL

PostgreSQL is the first persistent service in Lexora's local environment. Verifying a login and recreating the container checks that the service is usable and its named volume retains data before other components depend on it.

### Configure and start

Use the same PostgreSQL steps on native Ubuntu and WSL. Run the commands from the root of your cloned `lexora/` Git repository, where `compose.yaml` is located. Replace the example path below if you cloned the repository elsewhere.

```bash
cd /home/nhthinh3/workspace/Lexora/lexora
git check-ignore .env
```

The command should print `.env`, confirming Git ignores the local credentials file. Then create it if it is missing.

```bash
if [ ! -e .env ]; then
  cp .env.example .env
fi
nano .env
```

Set `POSTGRES_PASSWORD` to a non-empty local password. Keep `POSTGRES_PORT=5432` if the port is free. If another process occupies it, set `POSTGRES_PORT=5433` or another free port. Save `.env` locally.

```bash
sudo docker compose config -q &&
  sudo docker compose up -d --wait --wait-timeout 120 postgres &&
  sudo docker compose ps postgres
```

The `postgres` service should show `healthy`. [Compose startup and wait options](https://docs.docker.com/reference/cli/docker/compose/up/)

### Verify the database and its named volume

Verify a TCP login using the password passed into the PostgreSQL container.

```bash
sudo docker compose exec -T postgres sh -ec '
  PGPASSWORD="$POSTGRES_PASSWORD" psql -h 127.0.0.1 \
    -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1 \
    -c "SELECT current_database(), current_user;"
'
```

The query should return database `lexora` and role `lexora_dev`. Then write a test row, recreate the container, and read the row again.

```bash
sudo docker compose exec -T postgres psql -U lexora_dev -d lexora -v ON_ERROR_STOP=1 \
  -c 'CREATE SCHEMA IF NOT EXISTS dev_checks;
      CREATE TABLE IF NOT EXISTS dev_checks.persistence_probe (id integer PRIMARY KEY);
      INSERT INTO dev_checks.persistence_probe VALUES (1) ON CONFLICT DO NOTHING;' &&
sudo docker compose up -d --wait --wait-timeout 120 --force-recreate postgres &&
sudo docker compose exec -T postgres psql -U lexora_dev -d lexora -v ON_ERROR_STOP=1 \
  -c 'SELECT id FROM dev_checks.persistence_probe WHERE id = 1;'
```

The final query should return `1`. The `dev_checks` schema is a setup verification fixture.

### Reconnect and stop

| Setting | Value |
| --- | --- |
| Host from Ubuntu (native or WSL) | `127.0.0.1` |
| Port from Ubuntu (native or WSL) | `POSTGRES_PORT` from `.env`, default `5432` |
| Database | `lexora` |
| User | `lexora_dev` |
| Password | `POSTGRES_PASSWORD` from the local `.env` |

Pause the service with `sudo docker compose stop postgres`. If startup fails, inspect its logs with `sudo docker compose logs --tail=100 postgres`. The `postgres_data` volume retains the database across container recreation. `docker compose down --volumes` removes that volume and its data.

## 3. PySpark in local mode

PySpark runs Lexora's Data Platform jobs. A local smoke test verifies that the project virtual environment can start Spark through Java and execute a DataFrame operation before running a job that reads project data.

The smoke test passed on Ubuntu 26.04 under WSL on 2026-12-11 with OpenJDK 17.0.21.1, Python 3.14.4, and PySpark 4.1.4. On native Ubuntu, run the same check from the repository's `data-platform/` directory after preparing its local `.venv` with PySpark and ensuring `java -version` works.

```bash
cd data-platform
java -version
./.venv/bin/python - <<'PY'
from pyspark.sql import SparkSession

spark = SparkSession.builder.master("local[2]").appName("LexoraSmokeTest").getOrCreate()
try:
    row_count = spark.range(10).count()
    print(f"Spark {spark.version} | Row count: {row_count}")
    assert row_count == 10
finally:
    spark.stop()
PY
```

The verified output was `Spark 4.1.4 | Row count: 10`. The session completed with startup warnings about hostname resolution and the native Hadoop library.

### Verify CSV and Parquet reads and writes

Use this check to verify that Spark can read sample vocabulary data, write Parquet, and read the result. Run it from `data-platform/`. The script creates its input and output in a temporary directory and removes them when it finishes.

```bash
./.venv/bin/python - <<'PY'
from pathlib import Path
from tempfile import TemporaryDirectory

from pyspark.sql import SparkSession

spark = SparkSession.builder.master("local[2]").appName("LexoraParquetSmokeTest").getOrCreate()
try:
    with TemporaryDirectory() as temp_dir:
        csv_path = Path(temp_dir) / "vocabulary.csv"
        parquet_path = Path(temp_dir) / "vocabulary.parquet"
        csv_path.write_text(
            "word,meaning\nreview,to study again\nretain,to keep\n",
            encoding="utf-8",
        )

        vocabulary = spark.read.option("header", True).csv(str(csv_path))
        vocabulary.write.parquet(str(parquet_path))

        restored = spark.read.parquet(str(parquet_path))
        restored.orderBy("word").show(truncate=False)
        assert restored.count() == 2
        print("PASS: CSV -> Parquet -> 2 rows")
finally:
    spark.stop()
PY
```

Verified on Ubuntu 26.04 under WSL on 2026-12-11 with PySpark 4.1.4. Spark read back both vocabulary rows and printed `PASS: CSV -> Parquet -> 2 rows`.
