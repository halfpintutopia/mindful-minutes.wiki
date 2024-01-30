# Docker

## Common Commands

```shell
docker compose build
```

```shell
docker compose up -d
```

```shell
docker compose up -d --build
```

```shell
docker compose exec <name> python manage.py makemigrations
```

```shell
docker compose exec <name> python manage.py migrate
```

```shell
docker compose exec <name> pytest -p no:warnings
```

```shell
docker compose exec <name> pytest -p no:warnings --cov=.
```

```shell
docker compose exec <name> flake8 .
```

```shell
docker compose exec <name> black --exclude=migrations --check .
```

```shell
docker compose exec <name> isort . --check-only
```

```shell
docker compose exec <name> black --exclude=migrations .
```

```shell
docker compose exec <name> isort . 
```

```shell
docker compose stop
```

```shell
docker compose down
```

```shell
docker compose build --no-cache
```

```shell
docker rmi ${docker images -q}
```

```shell
docker compose exec <db-name> psql -d <database> -U <app-name>
```