# Kafka

## Usage

Single node Kafka running in KRaft mode (no Zookeeper required), with `kafka-ui` as the web UI.

Once running:

- Kafka UI is available at : http://localhost:8085
- Kafka bootstrap server (from the host) : `localhost:9092`
- Kafka bootstrap server (from other containers on the `kafka-network` network) : `kafka:29092`

### Settings

- No authentication (PLAINTEXT listeners) - for local development only
- Replication factors are set to `1` as there is only a single broker

## DockerHub

- Kafka : https://hub.docker.com/r/apache/kafka
- Kafka UI : https://hub.docker.com/r/provectuslabs/kafka-ui

## Sources

- https://github.com/apache/kafka/blob/trunk/docker/examples/README.md
- https://github.com/provectus/kafka-ui
- https://docs.kafka-ui.provectus.io/configuration/quick-start
