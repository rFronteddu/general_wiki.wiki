# Rate Limiter
## System requirements
### Functional Requirements
* Limit number of requests an entity can send to an API within a time window (e.g. 15 requests per second)
* APIs accessible through a cluster, rate limit should be considered across different servers.
* Users should get an error message whenever the defined threshold is crossed within a single or across a a combination of servers.