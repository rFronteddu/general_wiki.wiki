Sharding or Data Partitioning is a technique to break up a big databse into many smaller parts. After a certain point, it is cheaper and more feasible to scale horizontally by adding more machines than to grow vertically by adding beefier servers.

## Partitioning Methods
### Horizontal Partitioning
* Put different rows into different tables. For example, things that start with A go in one place, things that start with b in another etc. Another example is range based partitioning where entries with a zip smaller than 10000 go one place and bigger in another.
* The sharding value has to be chosen carefully otherwise the partitioning leads to unbalanced servers (zip would be unbalanced for example because highly dense places would have more entries than lowly populated areas).

* [Common Sharding Problems](https://github.com/rFronteddu/general_wiki/wiki/Common-Sharding-Problems)

### Vertical Partitioning
* Divide data based on a feature. For example, data related to users in one place, friends in another and so on.
* Hard to scale if one of the features scales more than another (e.g. one server cannot handle img queries for 140 million users).
* Directory based Partitioning: Loosely coupled approach to work around previous issues. We query a directory that holds the mapping between each tuple key to its DB server. We can perform tasks like adding servers to the DB pool or changing our partitioning scheme without having an impact on the application.

### Partitioning Criteria
* **Key or Hash-Based**: Apply a hash function to some key attributes of the entity we are storing; this yields the partition number. This approach must ensure a uniform allocation of data among servers. If the servers number may change, consider using Consistent Hashing.
* **List Partitioning**: Each partition is assigned a list of values, whenever we insert a new record, we add to the partition that contains the corresponding key (for example store data from Italy in the Italian partition).
* **Composite partition**: Combine any partitioning scheme to devise new ones.
