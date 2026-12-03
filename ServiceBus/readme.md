# ServiceBus

Azure Service Bus emulator (plus its SQL Server backing store) with a web UI for browsing and testing queues and topics.

## Usage

Once running:

- Web UI : http://localhost:8102
- AMQP : `localhost:5672`
- Management endpoint : `localhost:5300`

Connection string for your applications:

```
Endpoint=sb://localhost;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=SAS_KEY_VALUE;UseDevelopmentEmulator=true;
```

### Settings

- Queues, topics and subscriptions are defined in [Config.json](Config.json). Edit it and restart the `servicebus` container to apply changes.
- `SQL_PASSWORD` : SQL Server `sa` password (must meet SQL Server complexity rules)
- `SERVICEBUS_UI_PORT` : host port for the UI (default `8102`)
- The UI uses `ASB_ENTITY_DISCOVERY=Administration`, so it reads entities from the emulator's management port and never touches SQL.

### Notes

- The emulator limits are 50 queues and topics per namespace, and 50 subscriptions per topic.
- The UI image is published to Docker Hub by the project's own workflow : https://hub.docker.com/r/andrewjpoole/aspireasbemulatorui

## Sources

- https://learn.microsoft.com/azure/service-bus-messaging/test-locally-with-service-bus-emulator
- https://forkinthecode.net/2025/12/19/azure-service-bus-emulator-ui-for-aspire.html
- https://github.com/andrewjpoole/aspire-asb-emulator-ui
