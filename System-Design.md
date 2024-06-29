## Approach
1. **Requirements Clarifications**
  * Design questions are often open-ended and they don't have ONE correct answer, that's why clarifying ambiguities early is critical.
2. **System Interface Definition**
  * By defining what APIs are expected from the system, we establish a contract for the system and we gain visibility in how to satisfy the requirements.
3. **Back-of-the-envelope estimation**
  * Estimate the scale of the system to guide decisions on scaling, partitioning, load-balancing and caching.
    * Scale of the system?
    * Storage?
    * Bandwidth?
4. **Defining Data Model**
  * Defining the data model early will clarify how data will flow among different components of the system. It will also guide partitioning and management (storage, transportation, encryption, etc.) and which database to use.
5. **High-level Design**
  * Draw a block diagram with 5-6 boxes representing the core components of our system that solve the problem end-to-end.
6. **Detailed Design**
  * Dig deeper into two or three components, we should be able to present different approaches, their pros and cons, and explain why we will prefer one approach on the other.
7. **Identify and resolve bottlenecks**
  * Discuss bottlenecks and possible mitigation approaches:
    * Is there any single point of failure?
    * Do we have enough replicas of the data?
    * Do we have enough copies of services running?
    * How are we monitoring performance and system liveness?*