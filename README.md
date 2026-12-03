# docker-compose-examples

A collection of useful Docker Compose files

## Services

### Observability

- [Grafana](Grafana/readme.md)
- [Jaeger](jaeger/readme.md)
- [OpenTelemetry](OpenTelemetry/readme.md)

### Data Storage

- [Cassandra](Cassandra/readme.md)
- [Cassandra5](Cassandra5/readme.md)
- [MariaDB](MariaDB/readme.md)
- [MongoDB](MongoDB/readme.md)
- [MSSQLServer](MSSQLServer/readme.md)
- [Postgres](Postgres/readme.md)
- [Redis](Redis/readme.md)

### Queues

- [Kafka](Kafka/readme.md)
- [RabbitMQ](RabbitMQ/readme.md)
- [ServiceBus](ServiceBus/readme.md)

## Local Ports

Every web UI uses a unique host port, so the stacks can run side by side. Ports are as published by each folder's `compose.yml`.

### Web UIs

| Port  | UI                              | Stack                           |
|-------|---------------------------------|---------------------------------|
| 3000  | cassandra-web                   | [Cassandra](Cassandra/readme.md) (single node or 3-node cluster, one at a time) |
| 3030  | Grafana                         | [Grafana](Grafana/readme.md) |
| 3031  | Grafana                         | [OpenTelemetry](OpenTelemetry/readme.md) |
| 5050  | pgAdmin                         | [Postgres](Postgres/readme.md) |
| 5540  | RedisInsight                    | [Redis](Redis/readme.md) |
| 8080  | phpMyAdmin                      | [MariaDB](MariaDB/readme.md) |
| 8085  | Kafka UI                        | [Kafka](Kafka/readme.md) |
| 8102  | Service Bus Emulator UI         | [ServiceBus](ServiceBus/readme.md) |
| 8433  | Adminer                         | [MSSQLServer](MSSQLServer/readme.md) |
| 8501  | Kassandra                       | [Cassandra5](Cassandra5/readme.md) (single node or 3-node cluster, one at a time) |
| 8888  | mongo-express                   | [MongoDB](MongoDB/readme.md) |
| 9090  | Prometheus                      | [OpenTelemetry](OpenTelemetry/readme.md) |
| 15672 | RabbitMQ Management             | [RabbitMQ](RabbitMQ/readme.md) |
| 16686 | Jaeger                          | [OpenTelemetry](OpenTelemetry/readme.md) |
| 16687 | Jaeger                          | [jaeger](jaeger/readme.md) (standalone) |

### Service Ports

| Port         | Service                                  | Stack |
|--------------|------------------------------------------|-------|
| 1433         | SQL Server                               | MSSQLServer |
| 3306         | MariaDB (default port)                   | MariaDB |
| 4317 / 4318  | OTLP gRPC / HTTP (OpenTelemetry Collector) | OpenTelemetry |
| 5432         | PostgreSQL                               | Postgres |
| 5300         | Service Bus emulator management          | [ServiceBus](ServiceBus/readme.md) |
| 5672         | RabbitMQ (AMQP) / Service Bus emulator (AMQP) | RabbitMQ, [ServiceBus](ServiceBus/readme.md) (only one at a time) |
| 6379         | Redis (also 31379)                       | Redis |
| 8889         | Collector Prometheus metrics endpoint    | OpenTelemetry |
| 9042         | Cassandra (CQL)                          | Cassandra, Cassandra5 (single node or 3-node cluster; only one stack at a time) |
| 9092         | Kafka (host listener, for clients on your machine) | Kafka |
| 14268        | Jaeger collector (direct spans)          | OpenTelemetry |
| 14317 / 14318 | OTLP gRPC / HTTP (Jaeger)               | [jaeger](jaeger/readme.md) (standalone) |
| 27017        | MongoDB (default port)                   | MongoDB |

> Note: the default ports (`1433`, `3306`, `5432`, `6379`, `9042`, `27017`, etc.) will clash with any locally installed instance of the same service. Stop the local service or change the host side of the mapping in the stack's `compose.yml`.

> Note: the `OpenTelemetry` and standalone `jaeger` stacks both run Jaeger, so they use different host ports (`4317`/`4318`/`16686` vs `14317`/`14318`/`16687`).

## See Also

### Reference

- https://github.com/Haxxnet/Compose-Examples
- https://github.com/docker/awesome-compose
- https://github.com/Websoft9/docker-library

### Guides

- https://www.coreycleary.me/simplifying-local-dev-setup-with-docker-compose
- https://www.jimmybogard.com/containers-what-are-they-good-for-local-dependencies/
- https://github.com/dockersamples?q=&type=all&language=&sort=stargazers
- https://github.com/pm7y/DockerExamples
