# Cassandra

## Usage

Once running:

- `cassandra-web` is available at : http://localhost:3000 (starts once Cassandra is healthy)
- Cassandra (CQL) is available at : `localhost:9042`

Cassandra takes about a minute to accept connections - check `docker compose ps` for the `healthy` status.

### Settings

- Cassandra is pinned to `4.0` because the `cassandra-web` image's driver does not support Cassandra 5.0 (`unsupported release version "5.0.x"`)
- The cluster name is `local-cluster`. Cassandra refuses to start if an existing data volume was created with a different cluster name, so remove the volume (`docker compose down -v`) after changing it
- `cassandra-web` only accepts an IP address for its host (not a hostname), so the compose file overrides its entrypoint to resolve `cassandra` first
- No authentication is configured

## Sources

- https://medium.com/@Shamimw/running-apache-cassandra-locally-with-docker-step-by-step-guide-with-cql-python-c9e8ab3212b7
- https://medium.com/@saurabhg.engineer/how-to-run-cassandra-including-web-interface-locally-in-two-simple-steps-6c9449defb97
- https://github.com/dogukancagatay/docker-cassandra-web/blob/master/docker-compose.yml

## Other web UIs

Alternatives that could be tried if `cassandra-web` is not suitable:

- https://github.com/orzhaha/cassandra-web
- https://github.com/avalanche123/cassandra-web
- https://hub.docker.com/r/ipushc/cassandra-web
- https://hub.docker.com/r/dcagatay/cassandra-web
- https://github.com/fullstack-sargis/cassandra-ui
