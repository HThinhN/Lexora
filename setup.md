# Lexora Local Setup

This guide covers local setup on native Ubuntu and Ubuntu under WSL. The original setup was verified on Ubuntu 26.04 under WSL. Add each new component after its installation and smoke test succeed. For each component, record what it enables for Lexora, why it comes at that point, the commands and working directory, and the expected results.

## 0. Prepare a new Ubuntu machine

### Choose where to run the commands

**Native Ubuntu (24.04 LTS or 26.04 LTS).** Open Terminal directly on the Ubuntu machine.

**Ubuntu 26.04 under WSL.** Open the Ubuntu distribution from Windows PowerShell.

```powershell
wsl -d Ubuntu-26.04
```

Run the remaining commands in the Ubuntu terminal.

### Install prerequisites

Git retrieves the Lexora repository, Python and its virtual environment support the Data Platform, and OpenJDK 17 provides the Java runtime required by PySpark.

```bash
sudo apt update
sudo apt install git openssl python3 python3-venv openjdk-17-jdk
git --version
python3 --version
java -version
```

The verified WSL environment uses Python 3.14.4 and Java 17. PySpark 4.1 supports Python 3.10 and above. Native Ubuntu can use the Python 3 version provided by its own package repository.

[PySpark installation documentation](https://spark.apache.org/docs/4.1.0/api/python/getting_started/install.html)

### Clone the repository

The repository contains the shared Compose configuration, source code, environment template, and this guide. For a new checkout, run:

```bash
mkdir -p ~/workspace/Lexora
cd ~/workspace/Lexora
git clone https://github.com/HThinhN/Lexora.git lexora
cd lexora
```

Use the branch that contains the current setup changes. During environment setup, this is `TECHR-22` until its changes are merged into the target development branch.

```bash
# If the setup changes are still on TECHR-22:
git switch TECHR-22
```

For an existing checkout, open the repository and update the intended branch instead of cloning again. Confirm that `compose.yaml`, `.env.example`, and `setup.md` are available before continuing.

### Data on each machine

Each machine has its own local `.env`, virtual environment, and Docker named volumes. Git synchronizes tracked configuration and code.

| Environment | Data usage |
| --- | --- |
| Company machine (WSL) | Synthetic PostgreSQL records, vocabulary samples, and learning events for development and testing. |
| Personal machine (native Ubuntu) | Real Lexora data for personal use and synthetic fixtures for smoke tests. |

Keep the two environments independent. Run smoke tests against dedicated test schemas or object prefixes. Do not copy personal PostgreSQL or SeaweedFS data to the company machine.

## 1. Docker Engine and Docker Compose

Docker runs Lexora's local services in containers. Compose provides a repeatable way to configure and start those services, beginning with PostgreSQL.

The working setup used Ubuntu's `docker.io` and `docker-compose-v2` packages. The observed versions were Docker `29.1.3` and Docker Compose `2.40.3+ds1-0ubuntu1`. Package updates may change these versions. [Ubuntu 24.04 Docker Compose package](https://packages.ubuntu.com/noble-updates/docker-compose-v2)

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
cd ~/workspace/Lexora/lexora
git check-ignore .env
```

The command should print `.env`, confirming Git ignores the local credentials file. Then create it if it is missing.

```bash
if [ ! -e .env ]; then
  cp .env.example .env
fi
nano .env
```

Set `POSTGRES_PASSWORD` to a non-empty local password. Compose also requires `SEAWEEDFS_ACCESS_KEY` and `SEAWEEDFS_SECRET_KEY` to be non-empty, including when starting PostgreSQL by itself. Add these variables to existing `.env` files if they are missing. Use a local access key such as `lexora_dev` and a unique secret. Keep `POSTGRES_PORT=5432` if the port is free. If another process occupies it, set `POSTGRES_PORT=5433` or another free port. Save `.env` locally.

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

The smoke test passed on Ubuntu 26.04 under WSL on 2026-12-11 with OpenJDK 17.0.21.1, Python 3.14.4, and PySpark 4.1.4.

### Create the Data Platform virtual environment

Run the following commands from the root of the cloned repository. Install the verified PySpark version in a project-local virtual environment.

```bash
mkdir -p data-platform
cd data-platform
python3 -m venv .venv
./.venv/bin/python -m pip install pyspark==4.1.4
./.venv/bin/python -m pip show pyspark
```

The package version should be `4.1.4`.

### Verify Spark execution

Run the smoke test from the `data-platform/` directory on native Ubuntu or WSL.

```bash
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

## 4. SeaweedFS object storage

SeaweedFS provides the S3-compatible object storage used by Lexora's Data Platform. The development environment uses image `chrislusf/seaweedfs:4.41` in single-node mini mode. The `seaweedfs_data` named volume stores data under `/data` across container recreation.

### Configure and start

Run the following commands from the `lexora/` repository root on native Ubuntu or WSL. For new installations, copy `.env.example` to `.env` and set the database and SeaweedFS credentials. Add missing settings to existing `.env` files. Use a unique local secret, which can be generated with `openssl rand -hex 32`.

```bash
cd ~/workspace/Lexora/lexora
sudo docker compose config -q
sudo docker compose up -d --wait --wait-timeout 180 seaweedfs
sudo docker compose ps seaweedfs
sudo docker compose logs --tail=50 seaweedfs
```

The mini process starts its master, volume server, filer and S3 gateway. The startup log should report that the components are ready and the `lexora` bucket exists.

| Setting | Value |
| --- | --- |
| S3 endpoint on the Ubuntu host | `http://127.0.0.1:8333` (default) |
| Filer UI on the Ubuntu host | `http://127.0.0.1:8888` (default), configurable with `SEAWEEDFS_FILER_PORT` in `.env` |
| S3 endpoint within the Compose network | `http://seaweedfs:8333` |
| Bucket | `lexora` |
| Host port | `SEAWEEDFS_S3_PORT` from `.env` |
| Access key | `SEAWEEDFS_ACCESS_KEY` from `.env` |
| Secret key | `SEAWEEDFS_SECRET_KEY` from `.env` |
| Named volume | `seaweedfs_data` |

### Verify S3 access

Install the Python S3 client into the Data Platform virtual environment. Run the smoke test from the repository root with the default S3 port.

```bash
./data-platform/.venv/bin/python -m pip install boto3==1.44.23
./data-platform/.venv/bin/python - <<'PY'
import subprocess

import boto3
from botocore.config import Config

def get_container_env(name):
    return subprocess.check_output(
        ["sudo", "docker", "compose", "exec", "-T",
         "seaweedfs", "printenv", name],
        text=True,
    ).strip()

s3 = boto3.client(
    "s3",
    endpoint_url="http://127.0.0.1:8333",
    aws_access_key_id=get_container_env("AWS_ACCESS_KEY_ID"),
    aws_secret_access_key=get_container_env("AWS_SECRET_ACCESS_KEY"),
    region_name="us-east-1",
    config=Config(s3={"addressing_style": "path"}),
)

bucket = "lexora"
key = "dev_checks/seaweedfs-smoke.txt"
content = b"Hello Lexora"

s3.put_object(Bucket=bucket, Key=key, Body=content)
result = s3.get_object(Bucket=bucket, Key=key)
assert result["Body"].read() == content
print("PASS: SeaweedFS S3 write and read")
PY
```

Startup was confirmed by the SeaweedFS logs on Ubuntu under WSL on 2026-12-14. The logs showed that the `lexora` bucket was created and that all enabled components were ready. The user subsequently confirmed the S3 write and read smoke test passed with boto3 1.44.23.

[SeaweedFS project documentation](https://github.com/seaweedfs/seaweedfs#quick-start-with-weed-mini)

[SeaweedFS 4.41 Docker image](https://hub.docker.com/layers/chrislusf/seaweedfs/4.41/images/sha256-c8203da9b2c82c2ec1f218273cf39f4786171a0e956bb0d2eafc2b1eeaf5ed5f)

### Verify object persistence and Spark S3A access

After the S3 smoke test has written the test object, recreate only the SeaweedFS container. Run the following commands from the repository root.

```bash
sudo docker compose up -d --wait --wait-timeout 180 \
  --force-recreate --no-deps seaweedfs
```

The next test reads the existing S3 test object and uses Spark to write and read Parquet under a dedicated test prefix. PySpark 4.1.4 includes Hadoop Client 3.4.2, so use the matching `hadoop-aws:3.4.2` connector. Spark downloads the connector and its dependencies from Maven on the first run. The test uses the default S3 host port.

```bash
./data-platform/.venv/bin/python - <<'PY'
import os
import subprocess

import boto3
from botocore.config import Config
from pyspark.sql import SparkSession

for name in ("AWS_ACCESS_KEY_ID", "AWS_SECRET_ACCESS_KEY"):
    os.environ[name] = subprocess.check_output(
        ["sudo", "docker", "compose", "exec", "-T",
         "seaweedfs", "printenv", name],
        text=True,
    ).strip()

endpoint = "http://127.0.0.1:8333"

s3 = boto3.client(
    "s3",
    endpoint_url=endpoint,
    region_name="us-east-1",
    config=Config(s3={"addressing_style": "path"}),
)

result = s3.get_object(
    Bucket="lexora",
    Key="dev_checks/seaweedfs-smoke.txt",
)
assert result["Body"].read() == b"Hello Lexora"
print("PASS: SeaweedFS data persistence")

spark = (
    SparkSession.builder
    .master("local[2]")
    .appName("LexoraS3ASmokeTest")
    .config("spark.jars.packages", "org.apache.hadoop:hadoop-aws:3.4.2")
    .config("spark.hadoop.fs.s3a.endpoint", endpoint)
    .config("spark.hadoop.fs.s3a.endpoint.region", "us-east-1")
    .config("spark.hadoop.fs.s3a.path.style.access", "true")
    .config("spark.hadoop.fs.s3a.connection.ssl.enabled", "false")
    .config(
        "spark.hadoop.fs.s3a.aws.credentials.provider",
        "software.amazon.awssdk.auth.credentials.EnvironmentVariableCredentialsProvider",
    )
    .getOrCreate()
)

try:
    path = "s3a://lexora/dev_checks/spark-parquet"

    spark.range(10).write.mode("overwrite").parquet(path)

    restored = spark.read.parquet(path)
    assert restored.count() == 10

    print("PASS: Spark -> SeaweedFS -> 10 rows")
finally:
    spark.stop()
PY
```

On 2026-12-14, the user confirmed the final output `PASS: Spark -> SeaweedFS -> 10 rows`. The script verifies the existing S3 object before starting Spark.

[Hadoop S3A third-party object store configuration](https://hadoop.apache.org/docs/current/hadoop-aws/tools/hadoop-aws/third_party_stores.html)
