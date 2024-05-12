# Map Reduce
## Intro
* A single MapReduce job is comparable to a single Unix process: it takes one or more inputs and produces one or more outputs.
* As with most Unix tools, running a MapReduce job normally does not modify the input and does not have any side effects other than producing the output. * The output files are written once, in a sequential fashion (not modifying any existing part of a file once it has been written).
* MapReduce jobs read and write files on a distributed filesystem. In Hadoop’s implementation of MapReduce, that filesystem is called HDFS.
* HDFS consists of a daemon process running on each machine, exposing a network service that allows other nodes to access files stored on that machine. A central server called the NameNode keeps track of which file blocks are stored on which machine. Thus, HDFS conceptually creates one big filesystem that can use the space on the disks of all machines running the daemon.
* In order to tolerate machine and disk failures, file blocks are replicated on multiple machines. Replication may mean simply several copies of the same data on multiple machines or an erasure coding scheme such as Reed–Solomon codes, which allows lost data to be recovered with lower storage overhead than full replication. The techniques are similar to RAID, which provides redundancy across several disks attached to the same machine; the difference is that in a distributed filesystem, file access and replication are done over a conventional datacenter network without special hardware.

## MapReduce Job Execution
* MapReduce is a programming framework with which you can write code to process large datasets in a distributed filesystem like HDFS. 

Consider this example:
1. Read a set of input files, and break it up into records.
2. Call the mapper function to extract a key and value from each input record.
3. Sort all of the key-value pairs by key.
4. Call the reducer function to iterate over the sorted key-value pairs. If there are multiple occurrences of the same key, combine those values.. 

Those four steps can be performed by one MapReduce job. 
* Steps 2 (map) and 4 (reduce) are where you write your custom data processing code. 
* Step 1 (breaking files into records) is handled by the input format parser. 
* Step 3, the sort step, is implicit in MapReduce—you don’t have to write it, because the output from the mapper is always sorted before it is given to the reducer. To create a MapReduce job, you need to implement two callback functions, the mapper and reducer, which behave as follows:

1. Mapper: The mapper is called once for every input record, and its job is to extract the key and value from the input record. For each input, it may generate any number of key-value pairs (including none). It does not keep any state from one input record to the next, so each record is handled independently.
