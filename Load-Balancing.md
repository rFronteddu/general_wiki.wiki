* A Load Balancer (LB) is a critical component of any distributed system that helps to spread the traffic across a cluster of servers to improve responsiveness and availability of applications, websites or databases.
* LB also keeps track of the status of all the resources while distributing requests. If a service is not available to take new requests or is not responding or has an elevated error rate, the LB will stop sending traffic to such a server.
* Typically an LB sits between the client and the server, distributing traffic across multiple backend servers using various algorithms. 
* LB can be placed:
  * Between the user and the web server
  * Between web servers and an internal platform layer, like application servers or cache servers
  * Between internal platform layer and DBs
* Smart LB provide benefits like predictive analytics that determine traffic bottlenecks before they happen. They give actionable insights to drive automation and business decisions.
* LB can be a single point of failure, to overcome this, a second LB can be connected to the first to form a cluster, each LB monitors each other and take over if the other fails.

## LB Algorithms
Load balancers consider 2 factors before forwarding a request to a backend server:
* the server has to actually be responding appropriately to request
  * health checks are the act of regularly attempt to connect to backend servers to ensure that servers are listening.
* use an algorithm to select between a set of healthy servers.
  * **Least Connected Method**: Direct traffic to the server with the fewest active connections. Works well when there are large number of persistent client connections unevenly distributed between the servers.
  * **Least Response Time Method** Direct traffic to server with the fewest active connections and the lowest average response time
  * **Lease Bandwidth Method** Select the server currently serving the least amount of traffic
  * **Round Robin Method**: Cycle through a list and send each new request to the next server. Most useful when the servers are of equal specification and there are not many persistent connections.
  * **Weighted Round Robin Method**: Server with higher weights receive and get more connections before those with less weights 
  * **IP Hash** Use an hash of the IP of the client to decide where to redirect.