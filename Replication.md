Replication can serve several purposes:
* **High Availability:** Keeping the system running, even when one machine (or several machines, or an
entire datacenter) goes down
* **Disconnected operation:** Allowing an application to continue working when there is a network interruption
* **Latency:** Placing data geographically close to users, so that users can interact with it faster
* **Scalability:** Being able to handle a higher volume of reads than a single machine could handle, by performing reads on replicas

A simple goal that turns out to be a remarkably tricky problem. At a minimum, we need to deal with unavailable nodes and network interruptions.

There are several approaches to replication including:
* **Single-leader Replication:** Clients send all writes to a single node (the leader), which sends a stream of data change events to the other replicas (followers). Reads can be performed on any replica, but reads from followers might be stale.

