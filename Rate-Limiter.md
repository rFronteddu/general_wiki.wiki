# Rate Limiter
## System requirements
### Functional Requirements
* Limit number of requests an entity can send to an API within a time window (e.g. 15 requests per second)
* APIs accessible through a cluster, rate limit should be considered across different servers.
* Users should get an error message whenever the defined threshold is crossed within a single or across a a combination of servers.
### Non functional
* System highly available. Rate limiter must always work since it protects our service from external attacks.
* Rate limiter should not introduce substantial latencies that affect user experience.

## How to do rate limiting
* Rate limiting is a process that is used to define the rate and speed at which consumers can access APIs.
* Throttling is the process of controlling the usage of the APIs by customers during a given period. When a throttle limit is crossed, the server should return HTTP status 429 - too many requests.
