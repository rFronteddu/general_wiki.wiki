The CAP theorem states that it is impossible for a distributed software system to simultaneously provide more than two out of three of the following guarantees:
* **CONSISTENCY**: All nodes see the same data at the same time. Achieved by updating several nodes before allowing further reads. 
* **AVAILABILITY**: Every request gets a response on success/failure. Achieved by replicating the data across different servers.
* **PARITITIONING**: The system continues to work despite message loss or partial failure. A system is partition-tolerant if it can sustain any amount of network failure that doesn't result in a failure of the entire network.

We cannot build a general data store that is continually available, sequentially consistent, and tolerant to any partition failures. We can only build a system that has any two of these three properties.
* To be consistent, all nodes should see the same set of updates in the same order but in case of partition, updates in one partition may not make it to the other partitions before a client reads stale data. The only thing that can be done is to not serve request from the out-of-date partition but then the service is no longer 100% available.

* Availability + Consistency: RDBMS
* Availability + Partition Tolerance: Cassandra/CouchDB
* Partition Tolerance + Consistency: BigTable, MongoDB, HBase.