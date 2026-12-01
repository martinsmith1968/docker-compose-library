# Cassandra 5

## Usage

Apache Cassandra 5.0 with Kassandra as the web UI.

```cmd
docker compose up -d
```

Once running:

- Kassandra is available at : http://localhost:8501 (starts once Cassandra is healthy)
- Cassandra (CQL) is available at : `localhost:9042`

Cassandra takes about a minute to accept connections - check `docker compose ps` for the `healthy` status.

### Settings

- Kassandra has no preconfigured connection - on first visit add one with host `cassandra`, port `9042` (no authentication). Profiles are saved in the `kassandra-data` volume
- Kassandra uses the DataStax Node.js driver, chosen because older web UIs (e.g. the Ruby `cassandra-web` used by the [Cassandra](../Cassandra/readme.md) stack) do not work with Cassandra 5
- Uses the same host CQL port (`9042`) as the [Cassandra](../Cassandra/readme.md) (4.0) stack, so only one of them can run at a time
- The cluster name is `local-cluster`. Cassandra refuses to start if an existing data volume was created with a different cluster name, so remove the volume (`docker compose down -v`) after changing it
- No authentication is configured

## Sources

- https://github.com/irajhedayati/kassandra
- https://hub.docker.com/r/hedayati/kassandra
