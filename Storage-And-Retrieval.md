# Storage And Retrieval
## Introduction
How we can store the data that we’re given, and how we can find it again when we’re asked for it? In particular, there is a big difference between storage engines that are optimized for transactional workloads and those that are optimized for analytics.

We will first examine two families of storage engines: log-structured storage engines, and page-oriented storage engines such as B-trees.

* Many databases internally use a log, which is an append-only data file. Imagine a text file where each line contains a key-value pair, separated by a comma. Every call to db_set appends to the end of the file, so if you update a key several times, the old versions of the value are not overwritten—you need to look at the last occurrence of a key in a file to find the latest value.

```
db_set 42 '{"name":"San Francisco","attractions":["Exploratorium"]}'
$ db_get 42
{"name":"San Francisco","attractions":["Exploratorium"]}
$ cat database
123456,{"name":"London","attractions":["Big Ben","London Eye"]}
42,{"name":"San Francisco","attractions":["Golden Gate Bridge"]}
42,{"name":"San Francisco","attractions":["Exploratorium"]}
```

* db_set function has good performance because appending to a file is generally very efficient. 
* On the other hand, our db_get function has terrible performance if you have a large number of records in your database. Every time you want to look up a key, db_get has to scan the entire database file from beginning to end, looking for occurrences of the key. In algorithmic terms, the cost of a lookup is O(n): if you double the number of records n in your database, a lookup takes twice as long. That’s not good.
* In order to efficiently find the value for a particular key in the database, we need a different data structure: an index.
* In this chapter we will look at a range of indexing structures and see how they compare; the general idea behind them is to keep some additional metadata on the side, which acts as a signpost and helps you to locate the data you want. 
* If you want to search the same data in several different ways, you may need several different indexes on different parts of the data. 
* Maintaining additional structures incurs overhead, especially on writes. For writes, it’s hard to beat the performance of simply appending to a file, because that’s the simplest possible write operation. 
* Any kind of index usually slows down writes, because the index also needs to be updated every time data is written.
* This is an important trade-off in storage systems: well-chosen indexes speed up read queries, but every index slows down writes. For this reason, databases don’t usually index everything by default, but require you—the application developer or database administrator—to choose indexes manually, using your knowledge of the application’s typical query patterns.
