* LB helps scale horizontally across an ever-increasing number of servers, but caching enables to make vastly better use of resources. 
* Caches take advantage of the locality of reference principle: 
  * Recently requested data is likely to be requested again
* A cache is like a short-term memory: it has a limited amount of space, but is typically faster than the original data source and contains the most recently accessed items.
* Caches can exist at all levels but are often found at the level nearest to the front end where they a re implemented to return data quickly without taxing downstream levels.

## Application Server Cache
* Placing a cache directly on a request layer node enables the local storage of response data. 
* Cache can be on RAM (faster) or DISK (still faster than accessing network storage)
* Note that if the request layer is distributed, each node can host its own different cache. However, if the LB randomly distributes requests across the nodes, the same request will go to different nodes, increasing cache misses. Two choices for overcoming this hurdle are global caches and distributed caches.

## Content Distribution Network (CDN)
* CDNs are a kind of cache that comes into play for sites serving large amounts of static media.
* In a typical CDN setup, a request will first ask the CDN for a piece of static media; the CDN will serve that content if it has it locally.
* Otherwise, it will query the back-end for the file, cache it locally, and serve it.
* When a system is not yet large enough to justify its own CDN, we can ease a future transition by serving static media off a separate subdomain using a lightweight HTTP server like NGINX and cut over the DNS from your service to a CDN later.

## Cache Invalidation
Cache must be kept coherent with the source of truth (e.g., db). This process is known as cache invalidation. There are three main schemes that are used:
* **Write-through cache**: write data into the cache and corresponding db at the same time. Strong guarantees (minimizes data loss, and ensure consistency) but higher latency since the data has to be written at least two times before returning success to the client.
* **Write-around cache**: Data is written directly to permanent storage, bypassing the cache. Cache will not be stressed by write requests for data that is not accessed but the first read of data will cause a cache miss to populate the cache.
* **Write-back cache**: Write to cache alone and return success to the client. Write to permanent storage is done after a specified interval or under certain conditions. Lower latency, higher throughput for write-intensive applications. Increased risk of data loss.

## Cache Eviction Policies
Cache is a limited resource. It is necessary to have eviction policies in place:
1. **FIFO**: Evict first block accessed first, without regard to how often or how many times it was accessed before.
2. **LIFO**: Evicts the block accessed most recently without any regard.
3. **Least Recently Used (LRU)**: Discard the least recently used items first.
4. **Most Recently Used** (MRU): Discard the most recently used item first
5. **Least Frequently Used** (LFU): Counts how often an item is needed, evict those used least first.
6. **Random Replacement:** Randomly select candidates to evict.