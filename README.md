# Temporal Local Development Stack

This is a developer-focused Docker Compose setup for running a local Temporal cluster. It is intended for local development and testing, not production deployments.

## What's included

- **Temporal Server** (`temporal`) — the core Temporal server, exposed on port `7233`
- **Temporal UI** (`temporal-ui`) — the web UI for inspecting workflows, on port `8080`
- **PostgreSQL** (`postgresql`) — persistence for Temporal, on port `5432`
- **Elasticsearch** (`elasticsearch`) — optional advanced visibility, on port `9200` (only in `-es` variant)
- **Admin tools** — one-shot setup/namespace-creation containers

## Files

- `docker-compose.yaml` — PostgreSQL-backed Temporal stack.
- `docker-compose-es.yaml` — Same as above plus Elasticsearch for advanced visibility.
- `.env` — image versions and tags.
- `dynamicconfig/` — Temporal dynamic config overrides.
- `scripts/` — setup and namespace creation scripts.

## Quick start

### Plain PostgreSQL stack

```bash
docker compose up -d
```

Wait for the `temporal-create-namespace` container to complete, then:

- Temporal gRPC frontend: `localhost:7233`
- Temporal Web UI: `http://localhost:8080`
- Default namespace: `default`

### With Elasticsearch (advanced visibility)

```bash
docker compose -f docker-compose-es.yaml up -d
```

The UI and gRPC ports are the same; Elasticsearch is additionally exposed on `localhost:9200`.

## Stopping

```bash
# Stop and keep volumes
docker compose down

# Stop and remove all data (volumes)
docker compose down -v
```

## Things you may want to change as a developer

- **Image versions**: edit `.env` to pin or update `TEMPORAL_VERSION`, `TEMPORAL_UI_VERSION`, `POSTGRESQL_VERSION`, or `TEMPORAL_ADMINTOOLS_VERSION`.
- **Namespace**: update `DEFAULT_NAMESPACE` in the `temporal-create-namespace` service and adjust `scripts/create-namespace.sh` if you need more than the default namespace.
- **Ports**: if `5432`, `7233`, `8080`, or `9200` are already in use, change the host-side port mappings in the compose files.
- **Database credentials**: `POSTGRES_PASSWORD` is read from `.env` and defaults to `temporal` for local dev. Change it in `.env` before the first `docker compose up` so all services pick up the same value.
- **CORS for UI**: `TEMPORAL_CORS_ORIGINS` in the `temporal-ui` service defaults to `http://localhost:3000`. Update it to match the origin of your local web app.
- **Dynamic config**: place or edit files in `dynamicconfig/` and mount them as needed; `development-sql.yaml` is already mounted into the server container.
- **Elasticsearch memory**: the `-es` stack sets `ES_JAVA_OPTS=-Xms256m -Xmx256m`. Raise this if you are indexing large amounts of visibility data locally.

## Notes

- `latest` tags are used for Temporal images by default. For reproducible local environments, consider pinning them in `.env`.
- No persistent host volumes are configured for PostgreSQL or Elasticsearch by default; data lives inside Docker volumes and will be removed with `docker compose down -v`.
