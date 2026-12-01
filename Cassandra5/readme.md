# Cassandra 5

## Usage

Apache Cassandra 5.0 with Kassandra as the web UI. Two setups are provided - a single node and a 3-node cluster:

| File                      | Setup         |
|---------------------------|---------------|
| `compose.yml`             | Single node   |
| `compose-cluster-3.yml`   | 3-node cluster |

```cmd
docker compose up -d
```

or, for the 3-node cluster:

```cmd
docker compose -f compose-cluster-3.yml up -d
```

Once running:

- Kassandra is available at : http://localhost:8501 (starts once Cassandra is healthy)
- Cassandra (CQL) is available at : `localhost:9042`

Cassandra takes about a minute to accept connections - check `docker compose ps` for the `healthy` status. The 3-node cluster starts its nodes one at a time (a joining node must not start while another is still joining), so allow around 3-4 minutes - check `docker compose -f compose-cluster-3.yml ps`.

### Settings

- Kassandra has no preconfigured connection - on first visit add one with host `cassandra`, port `9042` (no authentication). Profiles are saved in the `kassandra-data` volume
- Kassandra uses the DataStax Node.js driver, chosen because older web UIs (e.g. the Ruby `cassandra-web` used by the [Cassandra](../Cassandra/readme.md) stack) do not work with Cassandra 5
- Uses the same host CQL port (`9042`) as the [Cassandra](../Cassandra/readme.md) (4.0) stack, so only one of them can run at a time. The same applies to the single-node and 3-node setups here (both also use `8501` for Kassandra), and to the 3-node setup of the [Cassandra](../Cassandra/readme.md) stack
- The cluster name is `local-cluster`. Cassandra refuses to start if an existing data volume was created with a different cluster name, so remove the volume (`docker compose down -v`) after changing it
- No authentication is configured

### 3-node cluster

- Nodes are `cassandra1`, `cassandra2` and `cassandra3` (containers `cassandra5-node1` to `cassandra5-node3`), each on its own rack in `datacenter1`. `cassandra1` is the seed and the only node that publishes CQL on the host (`localhost:9042`)
- Add the Kassandra connection with hosts `cassandra1`, `cassandra2`, `cassandra3`, port `9042` (no authentication) and local datacenter `datacenter1`
- Uses its own compose project (`cassandra5-cluster`), containers and volumes, so it does not touch the single-node stack's data. Use `docker compose -f compose-cluster-3.yml down -v` to remove the cluster's data
- Runs three JVMs (512M heap each) - make sure Docker has enough memory allocated
- Check cluster membership with `docker exec cassandra5-node1 nodetool status` - all three nodes should be `UN`

## Sources

- https://github.com/irajhedayati/kassandra
- https://hub.docker.com/r/hedayati/kassandra
