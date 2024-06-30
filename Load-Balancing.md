* A Load Balancer (LB) is a critical component of any distributed system that helps to spread the traffic across a cluster of servers to improve responsiveness and availability of applications, websites or databases.
* LB also keeps track of the status of all the resources while distributing requests. If a service is not available to take new requests or is not responding or has an elevated error rate, the LB will stop sending traffic to such a server.
* Typically an LB sits between the client and the server, distributing traffic across multiple backend servers using various algorithms. 
* LB can be placed:
  * Between the user and the web server
  * Between web servers and an internal platform layer, like application servers or cache servers
  * Between internal platform layer and DBs
* Smart LB provide benefits like predictive analytics that determine traffic bottlenecks before they happen. They give actionable insights to drive automation and business decisions.

## LB Algorithms

