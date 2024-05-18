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

