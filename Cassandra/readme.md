# Cassandra

## Usage

Apache Cassandra 4.0 with `cassandra-web` as the web UI. Two setups are provided - a single node and a 3-node cluster:

| File                      | Setup          |
|---------------------------|----------------|
| `compose.yml`             | Single node    |
| `compose-cluster-3.yml`   | 3-node cluster |

```cmd
docker compose up -d
```

or, for the 3-node cluster:

```cmd
docker compose -f compose-cluster-3.yml up -d
```

Once running:

- `cassandra-web` is available at : http://localhost:3000 (starts once Cassandra is healthy)
- Cassandra (CQL) is available at : `localhost:9042`

Cassandra takes about a minute to accept connections - check `docker compose ps` for the `healthy` status. The 3-node cluster starts its nodes one at a time (a joining node must not start while another is still joining), so allow around 3-4 minutes - check `docker compose -f compose-cluster-3.yml ps`.

### Settings

- Cassandra is pinned to `4.0` because the `cassandra-web` image's driver does not support Cassandra 5.0 (`unsupported release version "5.0.x"`)
- The cluster name is `local-cluster`. Cassandra refuses to start if an existing data volume was created with a different cluster name, so remove the volume (`docker compose down -v`) after changing it
- `cassandra-web` only accepts an IP address for its host (not a hostname), so the compose file overrides its entrypoint to resolve `cassandra` first
- No authentication is configured
- Uses the same host ports (`9042`, `3000`) as the single-node and 3-node setups, and as the [Cassandra5](../Cassandra5/readme.md) stack, so only one of them can run at a time

### 3-node cluster

- Nodes are `cassandra1`, `cassandra2` and `cassandra3` (containers `cassandra-node1` to `cassandra-node3`), each on its own rack in `datacenter1`. `cassandra1` is the seed and the only node that publishes CQL on the host (`localhost:9042`)
- `cassandra-web` is given all three nodes (the compose file resolves each hostname to an IP for it)
- Uses its own compose project (`cassandra-cluster`), containers and volumes, so it does not touch the single-node stack's data. Use `docker compose -f compose-cluster-3.yml down -v` to remove the cluster's data
- Runs three JVMs (512M heap each) - make sure Docker has enough memory allocated
- Check cluster membership with `docker exec cassandra-node1 nodetool status` - all three nodes should be `UN`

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
