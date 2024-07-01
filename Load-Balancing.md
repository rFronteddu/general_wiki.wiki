* A Load Balancer (LB) spread traffic across a cluster of servers to improve responsiveness/availability of applications, websites or databases.
* LB tracks the status of resources while distributing requests. 
  * Does not send traffic to services that are not available or respond with high error rates.
* LBs sit between the client and the server, distributing traffic across multiple backend servers using various algorithms. 
* LB can also be placed:
  * Between the user and the web server
  * Between web servers and an internal platform layer, like application servers or cache servers
  * Between internal platform layer and DBs
* Smart LBs provide benefits like 
  * predictive analytics that determine traffic bottlenecks before they happen. 
  * They give actionable insights to drive automation and business decisions.
* LB can be can organized in clusters, avoiding a single point of failure. LBs can then monitor each other and take over if necessary.

## LB Algorithms
Load balancers consider 2 factors before forwarding a request to a backend server:
* the server has to be responding appropriately to requests (use of periodic health checks)
* use an algorithm to select between a set of healthy servers.
  * **Least Connected**: Direct to the server with the **fewest active connections**. 
    * Works well when there are large number of persistent client connections unevenly distributed between the servers.
  * **Least Response Time**: Direct to server with the **fewest active connections and the lowest average response time**
  * **Least Bandwidth**: Select the server currently serving the **least amount of traffic**.
  * **Round Robin**: Cycle through a list and send each new request to the next server. 
    * Most useful when the servers are of equal specification and there are not many persistent connections.
  * **Weighted Round Robin**: Server with higher weights receive and maintain more connections than those with less weights 
  * **IP Hash** Use an hash of the IP of the client to decide where to redirect.