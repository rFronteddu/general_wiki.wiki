## Intro
Whenever we are designing a large system, we need to consider a few things:
1. What are the different architectural pieces that can be used?
2. How do these pieces work with each other?
3. Ho can we best utilize these pieces: what are the right tradeoffs?

## Key Characteristics of Distributed Systems
### Scalability
Capability of a system to process or a network to grow and manage increased demand. Generally the performance of a system, although designed to be scalable, declines with the system size due to the management or environment cost. Things that are hard to share or are inherently atomic are strong limiting factors for scalability.
  * Horizontal scaling means to scale by adding more servers
    * Easier to scale dynamically
    * more coordination
  * Vertical scaling means to scale by adding more power (CPU, RAM, Storage, etc)
    * less complex
    * more expensive to scale
    * scaling may bring downtimes

### Reliability