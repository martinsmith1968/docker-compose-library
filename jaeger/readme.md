# Jaeger

## Usage

Standalone Jaeger (all-in-one). Once running, the Jaeger UI is available at : http://localhost:16687

OTLP receivers for sending traces:

- gRPC : `localhost:14317`
- HTTP : `localhost:14318`

> Note:
> The host ports are offset from the Jaeger defaults (`4317`, `4318`, `16686`) so this stack can run alongside the [OpenTelemetry](../OpenTelemetry/readme.md) stack, which uses the defaults.

## Sources

- https://gate.minekube.com/guide/otel/self-hosted/jaeger
- https://github.com/jaegertracing/jaeger/blob/main/docker-compose/monitor/docker-compose.yml
