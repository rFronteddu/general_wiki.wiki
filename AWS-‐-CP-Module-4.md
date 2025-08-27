

## Objectives
* Summarize benefits of AWS Global Infrastructure
* Describe basic concept of Availability Zones
* Describe benefits of Amazon CloudFront and edge locations.
* Compare different methods for provisioning AWS services.

1. [Regions](https://github.com/rFronteddu/general_wiki/wiki/AWS-%E2%80%90-CP-%E2%80%90-Module-3#regions)
2. [Availability Zones](https://github.com/rFronteddu/general_wiki/wiki/AWS-%E2%80%90-CP-%E2%80%90-Module-3#availability-zones)
3. [Edge Locations](https://github.com/rFronteddu/general_wiki/wiki/AWS-%E2%80%90-CP-%E2%80%90-Module-3#edge-locations)
4. [Provisioning AWS Resources](https://github.com/rFronteddu/general_wiki/wiki/AWS-%E2%80%90-CP-%E2%80%90-Module-3#provisioning-aws-resources)

## Regions
* **Regions**: Regions are isolated deployments of AWS infrastructure. A Region is a separate geographical location with multiple locations that are isolated from each other.
* **Availability Zone**: An Availability Zone is a fully isolated portion of the AWS global infrastructure.

* **Origin**: An origin is the server from which CloudFront gets your files. Examples of CloudFront origins include Amazon Simple Storage Service (Amazon S3) buckets and web servers.

When determining the right Region for your services, data, and applications, consider the following four business factors. 

* **Compliance with data governance and legal requirements**: Depending on your company and location, you might need to run your data out of specific areas. For example, if your company requires all of its data to reside within the boundaries of the UK, you would choose the London Region. 

Not all companies have location-specific data regulations, so you might need to focus more on the other three factors.

* **Proximity to your customers**: Selecting a Region that is close to your customers will help you to get content to them faster. For example, your company is based in Washington, DC, and many of your customers live in Singapore. You might consider running your infrastructure in the Northern Virginia Region to be close to company headquarters, and run your applications from the Singapore Region.

* **Available services within a Region**: Sometimes, the closest Region might not have all the features that you want to offer to customers. AWS is frequently innovating by creating new services and expanding on features within existing services. However, making new services available around the world sometimes requires AWS to build out physical hardware one Region at a time. 

Suppose that your developers want to build an application that uses Amazon Braket (AWS quantum computing platform). As of this course, Amazon Braket is not yet available in every AWS Region around the world, so your developers would have to run it in one of the Regions that already offers it.

* **Pricing**: Suppose that you are considering running applications in both the United States and Brazil. The way Brazil’s tax structure is set up, it might cost 50% more to run the same workload out of the São Paulo Region compared to the Oregon Region. You will learn in more detail that several factors determine pricing, but for now know that the cost of services can vary from Region to Region.

## Availability Zones
An Availability Zone is a single data center or a group of data centers within a Region. Availability Zones are located tens of miles apart from each other. This is close enough to have low latency (the time between when content requested and received) between Availability Zones. However, if a disaster occurs in one part of the Region, they are distant enough to reduce the chance that multiple Availability Zones are affected.


As a best practice, AWS recommends running services across at least two Availability Zones in a Region.

Notes
* ELB is a regional construct. Regional services are by definition already highly available at no additional cost. 

## Edge Locations
An edge location is a site that Amazon CloudFront (AWS CDN) uses to store cached copies of your content closer to your customers for faster delivery.

Amazon Route 53: AWS DNS to route to region with smallest latency.

AWS Outposts: Fully operational mini region installed in your company.

Notes:
* Regions are geographically isolated areas where you can access services to run your enterprise
* Regions contain Availability Zones that allow you to run across physically separated buildings while maintaining your applications logically linked.
* Edge locations run on Amazon CloudFront to get content closer to your customer. You can store copies of your data in edge locations to be closer to your customers.

## Provisioning AWS Resources
In AWS everything is an API call. To interact with AWS services you can use
* **AWS Management Console**: The AWS Management Console is a web-based interface for accessing and managing AWS services. You can quickly access recently used services and search for other services by name, keyword, or acronym. The console includes wizards and automated workflows that can simplify the process of completing tasks. You can also use the AWS Console mobile application to perform tasks such as monitoring resources, viewing alarms, and accessing billing information. Multiple identities can stay logged into the AWS Console mobile app at the same time.
* **AWS Command Line Interface (CLI)**: To save time when making API requests, you can use the AWS Command Line Interface (AWS CLI). AWS CLI enables you to control multiple AWS services directly from the command line within one tool. AWS CLI is available for users on Windows, macOS, and Linux.  By using AWS CLI, you can automate the actions that your services and applications perform through scripts. For example, you can use commands to launch an Amazon EC2 instance, connect an Amazon EC2 instance to a specific Auto Scaling group, and more.
* **AWS Software Development Kits (SDKs)**: Another option for accessing and managing AWS services is the software development kits (SDKs). SDKs make it easier for you to use AWS services through an API designed for your programming language or platform. SDKs enable you to use AWS services with your existing applications or create entirely new applications that will run on AWS. To help you get started with using SDKs, AWS provides documentation and sample code for each supported programming language. Supported programming languages include C++, Java, .NET, and more.
* **AWS Elastic Beanstalk**: With AWS Elastic Beanstalk, you provide code and configuration settings, and Elastic Beanstalk deploys the resources necessary to perform the following tasks:
  * Adjust capacity
  * Load balancing
  * Automatic scaling
  * Application health monitoring
* **AWS CloudFormation**: With AWS CloudFormation, you can treat your infrastructure as code. This means that you can build an environment by writing lines of code instead of using the AWS Management Console to individually provision resources. AWS CloudFormation provisions your resources in a safe, repeatable manner, enabling you to frequently build your infrastructure and applications without having to perform manual actions. It determines the right operations to perform when managing your stack and rolls back changes automatically if it detects errors.


==== Will prob become module 5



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

1. [Connectivity AWS](https://github.com/rFronteddu/general_wiki/wiki/AWS-%E2%80%90-CP-Module-4#connectivity-to-aws)
2. [Subnets and ACL](https://github.com/rFronteddu/general_wiki/wiki/AWS-%E2%80%90-CP-Module-4#subnets-and-network-access-control-lists)
3. [Global Networking](https://github.com/rFronteddu/general_wiki/wiki/AWS-%E2%80%90-CP-Module-4#global-networking)

## Connectivity To AWS
**Amazon Virtual Private Cloud (Amazon VPC)** is a service that enables you to provision an isolated section of the AWS Cloud. In this isolated section, you can launch resources in a virtual network that you define. VPC is A networking service that you can use to establish boundaries around your AWS resources. It allows to launch AWS resources in a private virtual network internally defined. Service can be in public or private subnets.\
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

A subnet is a section of a VPC in which you can group resources based on security or operational needs. Subnets can be public or private. 
* Public subnets contain resources that need to be accessible by the public, such as an online store’s website.
* Private subnets contain resources that should be accessible only through your private network, such as a database that contains customers’ personal information and order histories. 

In a VPC, subnets can communicate with each other. For example, you might have an application that involves Amazon EC2 instances in a public subnet communicating with databases that are located in a private subnet.


Every packet that crosses a subnet boundary is checked against something called  **Network Access Control List(ACL)** to see if the packet has permission to enter or leave the subnet based on who sent the packet and how is it trying to communicate.

A network ACL is a virtual firewall that controls inbound and outbound traffic at the subnet level.

Each AWS account includes a default network ACL. When configuring your VPC, you can use your account’s default network ACL or create custom network ACLs. 

Network ACLs perform stateless packet filtering. They remember nothing and check packets that cross the subnet border each way: inbound and outbound. 

By default, your account’s default network ACL allows all inbound and outbound traffic, but you can modify it by adding your own rules. For custom network ACLs, all inbound and outbound traffic is denied until you add rules to specify which traffic to allow. Additionally, all network ACLs have an explicit deny rule. This rule ensures that if a packet doesn’t match any of the other rules on the list, the packet is denied. Security groups perform stateful packet filtering. They remember previous decisions made for incoming packets.

Once packets pass the ACL, you also have Instance security through **Security Groups**, by default ec2 security groups do not allow any traffic into the instance.

The VPC component that checks packet permissions for an Amazon EC2 instance is called Security Group. A security group is a virtual firewall that controls inbound and outbound traffic for an Amazon EC2 instance. By default, a security group denies all inbound traffic and allows all outbound traffic. You can add custom rules to configure which traffic should be allowed; any other traffic would then be denied

The key difference between Security Groups and Network ACL is that a Security Group is **stateful**, it has some kind of memory regarding who to allow. ACL is stateless check any packet regardless of circumstances (checks if the sender is on the access list). 

By default all traffic is allowed going out of a security group. At the ACL boundary the packet has to make it through the ACL similarly when it enters the second networks it has to make it through the other ACL and then through the security group of the other ec2 instance. On the way back the ACL being stateless will check the response packet for compliance, the source Security Group instead is stateful and will remember than the local EC2 generated the first packet towards the destination

To practice recalling VPC components, select each of the following flashcards by choosing them.
* Private Subnet: isolate databases containing customers' personal information.
* Virtual Private gateway: Create a VPN connection between the VPC and the internal corporate network.
* Public Subnet: Support the customer-facing website
* AWS Direct Connect: Establish a dedicated connection between on-premises data centers and the VPC.


## Global Networking

Suppose that AnyCompany has a website hosted in the AWS Cloud. Customers enter the web address into their browser, and they are able to access the website. This happens because of Domain Name System (DNS) resolution. DNS resolution involves a customer DNS resolver communicating with a company DNS server.

You can think of DNS as being the phone book of the internet. DNS resolution is the process of translating a domain name to an IP address. 

For example, suppose that you want to visit AnyCompany’s website. 

1. When you enter the domain name into your browser, this request is sent to a customer DNS resolver. 
2. The customer DNS resolver asks the company DNS server for the IP address that corresponds to AnyCompany’s website.
3. The company DNS server responds by providing the IP address for AnyCompany’s website, 192.0.2.0.

**Amazon Route 53** is Amazon DNS web service. It gives developers and businesses a reliable way to route end users to internet applications hosted in AWS. Amazon Route 53 connects user requests to infrastructure running in AWS (such as Amazon EC2 instances and load balancers). It can route users to infrastructure outside of AWS.

Another feature of Route 53 is the ability to manage the DNS records for domain names. You can register new domain names directly in Route 53. You can also transfer DNS records for existing domain names managed by other domain registrars. This enables you to manage all of your domain names within a single location.

It supports:
* Latency-based routing:
* Geolocation DNS:
* GeoProximity routing:
* Weighted Round Robin:

You can also use this service to buy domain names.

**Amazon CloudFront**: Edge locations serve content to clients as close to them as possible, one part of that is the Content Delivery Network (CDN) (a network that delivers edge content to users based on their geographic location). Amazon CloudFront is a Content Delivery Service. It uses a network of edge locations to cache content and deliver content to customers all over the world.

![image](https://github.com/user-attachments/assets/3210811d-9db8-4da2-be2a-5ea0b4bbc54b)

Suppose that AnyCompany’s application is running on several Amazon EC2 instances. These instances are in an Auto Scaling group that attaches to an Application Load Balancer. 

1. A customer requests data from the application by going to AnyCompany’s website. 
2. Amazon Route 53 uses DNS resolution to identify AnyCompany.com’s corresponding IP address, 192.0.2.0. This information is sent back to the customer. 
3. The customer’s request is sent to the nearest edge location through Amazon CloudFront. 
4. Amazon CloudFront connects to the Application Load Balancer, which sends the incoming packet to an Amazon EC2 instance.
