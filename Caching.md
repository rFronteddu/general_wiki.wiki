* LB helps scale horizontally across an ever-increasing number of servers, but caching enables to make vastly better use of resources. 
* Caches take advantage of the locality of reference principle: 
  * Recently requested data is likely to be requested again
* A cache is like a short-term memory: it has a limited amount of space, but is typically faster than the original data source and contains the most recently accessed items.
* Caches can exist at all levels but are often found at the level nearest to the front end where they a re implemented to return data quickly without taxing downstream levels.

## Application Server Cache