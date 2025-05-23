## Learning objectives

In this module, you will learn how to:
* Describe the basic concepts of networking.
* Describe the difference between public and private networking resources. 
* Explain a virtual private gateway using a real life scenario. 
* Explain a virtual private network (VPN) using a real life scenario.
* Describe the benefit of AWS Direct Connect. 
* Describe the benefit of hybrid deployments. 
* Describe the layers of security used in an IT strategy.
* Describe the services customers use to interact with the AWS global network.

## Connectivity To AWS
**Amazon Virtual Private Cloud (Amazon VPC)** is A networking service that you can use to establish boundaries around your AWS resources. It allows to launch AWS resources in a private virtual network internally defined. Service can be in public or private subnets.\
* Amazon VPC enables you to provision an isolated section of the AWS Cloud. In this isolated section, you can launch resources in a virtual network that you define. **Within a virtual private cloud (VPC)**, you can organize your resources into subnets. **A subnet is a section of a VPC** that can contain resources such as Amazon EC2 instances.
* In order for public traffic to access a VPC you must attack to your VPC a **Internet Gateway**. An internet gateway is a connection between a VPC and the internet. You can think of an internet gateway as being similar to a doorway that customers use to enter the coffee shop. Without an internet gateway, no one can access the resources within your VPC.
* You can use **Virtual Private Gateways** to only allow traffic coming from approved networks. It allows to create VPN between private networks and the VPC. The virtual private gateway is the component that allows protected internet traffic to enter into the VPC. Even though your connection to the coffee shop has extra protection, traffic jams are possible because you’re using the same road as other customers.  A virtual private gateway enables you to establish a virtual private network (VPN) connection between your VPC and a private network, such as an on-premises data center or internal corporate network. A virtual private gateway allows traffic into the VPC only if it is coming from an approved network.

* If you want to separate your traffic from the internet traffic you can use **AWS Direct Connect** to establish private dedicated and isolate connection between your private network and AWS VPC.

Do establish these connection you work with a Direct Connect partner in your area to establish a physical line.

## Subnets and Network Access Control Lists
AWS has several tools that cover many layers of network security:
* Network Hardening
* Application Security
* User Identity
* Authentication and Authorization
* Distributed denial of service protection
* Data integrity
* encryption and more

### ACL
Every packet that crosses a subnet boundary is checked against something called  **Network Access Control List(ACL)** to see if the packet has permission to enter or leave the subnet based on who sent the packet and how is it trying to communicate.

### Security Group
Once packets pass the ACL, you also have Instance security through **Security Groups**, by default ec2 security groups do not allow any traffic into the instance.

The key difference between Security Groups and Network ACL is that a Security Group is **stateful**, it has some kind of memory regarding who to allow. ACL is stateless check any packet regardless of circumstances (checks if the sender is on the access list). 

By default all traffic is allowed going out of a security group. At the ACL boundary the packet has to make it through the ACL similarly when it enters the second networks it has to make it through the other ACL and then through the security group of the other ec2 instance. On the way back the ACL being stateless will check the response packet for compliance, the source Security Group instead is stateful and will remember than the local EC2 generated the first packet towards the destination

## Global Networking

