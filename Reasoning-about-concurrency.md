When given a concurrency problem, walk through this sequence:

State the invariant.

"For a given device, persisted sequence must never move backward."

Identify the race.

"Multiple workers can read the same current state and then overwrite one another."

Choose the serialization boundary.

"The device ID is the natural concurrency key."

Choose the primitive.

Simple update:

UPDATE ... WHERE sequence < incoming_sequence

More complicated decision:

SELECT ... FOR UPDATE
Handle duplicates.

"Processing is idempotent based on sequence/event ID."

Handle failures.

"A failed or ambiguous request can be retried safely."

Handle scale.

"Different devices can update concurrently; events can be partitioned by device ID."

Discuss contention.

"A single very hot device remains serialized because the correctness requirement itself imposes ordering."

Consider downstream side effects.

"Use an outbox rather than coupling the DB transaction directly to Kafka/email/etc."