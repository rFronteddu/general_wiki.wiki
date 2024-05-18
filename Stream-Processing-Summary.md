In some way, stream processing is similar to batch processing but done continuously on unbounded (never ending) streams rather than on a fixed-sized input. From this perspective, message brokers and event logs serve as the streaming equivalent of a filesystem.

There are at least two types of message brokers:
* **AMQP/JMS-style message brokers**: 
    * A broker assigns individual messages to consumers, and consumers acknowledge individual messages when they have been successfully processed. 
    * Messages are deleted from the broker once they have been acknowledged.
    * Appropriate as an asynchronous form of RPC (also called Message-Passing Data-Flow), for example in a task queue, where the exact order of message processing is not important and where there is no need to go back and read old messages again after they have been processed.
* **Log-based message brokers**:
    * The broker assigns all messages in a partition to the same consumer node, and always delivers messages in the same order. 
    * Parallelism is achieved through partitioning, and consumers track their progress by checkpointing the offset of the last message they have processed. 
    * The broker retain messages on disk, so it is possible to jump back and reread old messages if necessary.

Log-based approaches have similarities to replication logs found in databases and log-structured storage engines. This approach is good for stream processing systems that consume input streams and generate derived state or derived output streams.

A stream can come from many sources, it can also be useful to think of the writes to a db as a stream:
* we can capture the changelog (history of all changes) either implicitly through change data capture or explicitly through event sourcing. Log compaction allows the stream to retain a full copy of the content of a db.

Representing dbs as streams opens up opportunities. 
* You can keep derived data systems such as search indexes, caches, and analytics systems updated by consuming the log of changes and applying them to the derived system. 
* You can build fresh views onto existing data by starting from scratch and consuming the log of changes from the beginning all the way to the present

