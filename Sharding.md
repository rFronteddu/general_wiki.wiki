Sharding or Data Partitioning is a technique to break up a big DB into many smaller parts. After a certain point, it is cheaper and more feasible to scale horizontally by adding more machines than to grow vertically by adding beefier servers.

* [Common Sharding Problems](https://github.com/rFronteddu/general_wiki/wiki/Common-Sharding-Problems)

## Partitioning Methods
### Horizontal Partitioning
Horizontal partitioning, also known as sharding or row partitioning, is a technique that splits a database table into multiple smaller tables, or partitions, based on a partition key. Each partition contains a subset of the original table's rows, but all columns are preserved. For example, a sales table could be partitioned by month, with each partition containing sales records for a specific month. 

Horizontal partitioning is often used to improve database performance, scalability, and manageability. It can be useful for handling large volumes of data with many rows, and can offer several advantages, such as:
* Faster queries: Reduced data size means queries can be faster
* Higher availability and scalability: Data distribution can improve availability and scalability 

However, horizontal partitioning can also have some drawbacks, such as:
* Increased complexity
* Higher overhead and maintenance costs
* Uneven distribution: Some partitions may contain more data than others
* More complicated order by operations: Data may need to be fetched from different partitions and sorted in the application's code 

Horizontal partitioning is different from vertical partitioning, which divides data based on columns, and hybrid partitioning, which combines both horizontal and vertical partitioning.

### Vertical Partitioning
Vertical partitioning is a database design technique that splits a table into smaller tables based on columns, rather than rows. Each subset, or partition, contains a different set of columns, which can improve data storage and retrieval efficiency. Vertical partitioning can also help reduce the amount of data that needs to be read from disk, improve query performance, and reduce contention for table locks. 

Vertical partitioning is also known as column partitioning. It can be used even when a table has already been normalized, which also involves splitting columns across tables. 

* Hard to scale if one of the features scales more than another.

### Directory Based Partitioning
Directory-based partitioning, also known as metadata-based sharding, is a method of splitting a single dataset into partitions, or shards, and storing them across multiple computers. In this method, a lookup service is placed in front of the sharded databases to maintain a mapping of data to shards. The lookup service keeps track of the current partitioning scheme and which database shard each entity is stored on. When a client application needs to find or update an entity, it first queries the lookup service to determine which shard it is located on, and then queries or updates that shard.

Directory-based partitioning offers several advantages, including:
* Flexibility: It allows for data distribution based on a variety of criteria, such as business logic and data attributes.
* Adaptability: It can meet complex distribution needs.
* Ease of management: It simplifies the process of shard management and rebalancing.
* Dynamic changes: It supports dynamic changes to data distribution rules. 

However, there are also some challenges to consider, such as:
* Partition splitting In directory-based sharding, a partition can only be split into two partitions at a time.
* Reverting to unsharded architecture: Once a database has been sharded, it can be difficult and expensive to return it to its unsharded state. This is because backups made before sharding won't include data written after partitioning. 

## Partitioning Criteria
* **Key or Hash-Based**: Apply a hash function to some key attributes of the entity we are storing; this yields the partition number. This approach must ensure a uniform allocation of data among servers. If the servers number may change, consider using Consistent Hashing.
* **List Partitioning**: Each partition is assigned a list of values, whenever we insert a new record, we add to the partition that contains the corresponding key (for example store data from Italy in the Italian partition).
* **Composite partition**: Combine any partitioning scheme to devise new ones.
