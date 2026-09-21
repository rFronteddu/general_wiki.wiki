“Update device state in PostgreSQL, then publish an alert. What if the process crashes after the DB commit but before publishing?”

1. Do not try to make PostgreSQL + Kafka/MQTT/RabbitMQ one atomic transaction.
2. Instead, write both the business change and an “event to publish” into PostgreSQL in the same DB transaction.
3. Then a separate worker publishes the event.

```SQL
CREATE TABLE device_state (
    device_id       VARCHAR(255) PRIMARY KEY,
    status          VARCHAR(50) NOT NULL,
    sequence_number BIGINT NOT NULL
);

CREATE TABLE outbox_event (
    id              UUID PRIMARY KEY,
    aggregate_id    VARCHAR(255) NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    payload         JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at    TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unpublished
    ON outbox_event(created_at)
    WHERE published_at IS NULL;
```

```java
@Service
public class DeviceService {

    private final DeviceStateRepository deviceRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public DeviceService(
            DeviceStateRepository deviceRepository,
            OutboxRepository outboxRepository,
            ObjectMapper objectMapper) {
        this.deviceRepository = deviceRepository;
        this.outboxRepository = outboxRepository;
        this.objectMapper = objectMapper;
    }

    @Transactional
    public void markDeviceOffline(String deviceId, long sequence) {

        DeviceState state =
                deviceRepository.findByIdForUpdate(deviceId);

        if (sequence <= state.getSequenceNumber()) {
            return;
        }

        state.setStatus("OFFLINE");
        state.setSequenceNumber(sequence);

        deviceRepository.save(state);

        DeviceOfflineEvent event =
                new DeviceOfflineEvent(deviceId, sequence);

        OutboxEvent outbox = new OutboxEvent(
                UUID.randomUUID(),
                deviceId,
                "DEVICE_OFFLINE",
                serialize(event)
        );

        outboxRepository.save(outbox);
    }

    private String serialize(Object event) {
        try {
            return objectMapper.writeValueAsString(event);
        } catch (JsonProcessingException e) {
            throw new RuntimeException(e);
        }
    }
}
```

Conceptually PostgreSQL sees:
```sql
BEGIN;

UPDATE device_state
SET status = 'OFFLINE',
    sequence_number = 123
WHERE device_id = 'device-A';

INSERT INTO outbox_event (
    id,
    aggregate_id,
    event_type,
    payload
)
VALUES (
    '...',
    'device-A',
    'DEVICE_OFFLINE',
    '{"deviceId":"device-A","sequence":123}'
);

COMMIT;
```

Then you need an outbox publisher.

For example:
```java
@Component
public class OutboxPublisher {

    private final OutboxRepository repository;
    private final MessageBroker broker;

    public OutboxPublisher(
            OutboxRepository repository,
            MessageBroker broker) {
        this.repository = repository;
        this.broker = broker;
    }

    @Scheduled(fixedDelay = 1000)
    public void publishPendingEvents() {

        List<OutboxEvent> events =
                repository.findUnpublishedEvents(100);

        for (OutboxEvent event : events) {
            try {
                broker.publish(
                        event.getEventType(),
                        event.getPayload()
                );

                repository.markPublished(event.getId());

            } catch (Exception e) {
                // Leave unpublished.
                // Retry on the next run.
            }
        }
    }
}
```

The consumer must be idempotent, it can maintain:
```sql
CREATE TABLE processed_event (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
and do:
```sql
BEGIN;

INSERT INTO processed_event(event_id)
VALUES ('...')
ON CONFLICT DO NOTHING;

-- If the insert happened:
-- process the event

COMMIT;
```

For multiple publisher instances, there is another issue. You don't want:
- Publisher A → reads event 123
- Publisher B → reads event 123
- both publish it

PostgreSQL has a particularly useful mechanism for this:
```
SELECT *
FROM outbox_event
WHERE published_at IS NULL
ORDER BY created_at
LIMIT 100
FOR UPDATE SKIP LOCKED;
```

SKIP LOCKED allows multiple workers to divide the work among themselves.