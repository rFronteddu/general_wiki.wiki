Compute in the cloud means creating virtual machines with a cloud provider to run applications and tasks over the internet
* [Pricing](https://github.com/rFronteddu/general_wiki/wiki/AWS-Cloud-Practitioner-%E2%80%90-Module-2#pricing-options)
* [Scaling](https://github.com/rFronteddu/general_wiki/wiki/AWS-Cloud-Practitioner-%E2%80%90-Module-2#scaling)
* [Directing Traffic with Elastic Load Balancing](https://github.com/rFronteddu/general_wiki/wiki/AWS-Cloud-Practitioner-%E2%80%90-Module-2#directing-traffic-with-elastic-load-balancing)
* [Messaging and Queuing](https://github.com/rFronteddu/general_wiki/wiki/AWS-Cloud-Practitioner-%E2%80%90-Module-2#messaging-and-queuing)

## Objectives:
* Describe how compute resources are provisioned and managed in the cloud.
* Compare the benefits and challenges of using virtual servers to managing physical servers on premises.
* Identify the concept of multi-tenancy in Amazon EC2.

Amazon EC2 is more flexible, cost-effective, and faster than managing on-premises servers. It offers on-demand compute capacity that can be quickly launched, scaled, and terminated, with costs based only on active usage. The flexibility of Amazon EC2 allows for faster development and deployment of applications. You can launch as many or as few virtual servers as needed and configure security, networking, and storage. You can also scale resources up or down based on usage, such as handling high traffic or compute-heavy tasks. 
- You only pay for running instances.
- **EC2 **Instances are virtual machines (VMs), VMs share an underlying physical host machine with other instances (multitenancy)
- **Multitenancy**: sharing underlying hardware between virtual machine
- **AWS Manager (Hypervisor)**: Makes sure instances are isolated and manages resource sharing
- EC2 instances can scale vertically (Add/remove memory/cpu)

Traditional:
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/1b7b1aeb-1b26-46e2-b441-716fc86cbe5f" />

Cloud:
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/bc5ece06-0e69-4074-8157-ecbcef1396f2" />

To start an EC2 instance:
* Launch: When you launch an EC2 instance you start by selecting an Amazon Machine Image (AMI), which defines OS and other SW. You also chose an instance type determining HW resources such as CPU, memory, network performance.
* Connect: You can connect an EC2 instance in various ways, you can use SSH (linux) or RDP (windows) or you can use AWS system Mgr.
* Use: Once connected, you can run commands, install SW, add storage, and perform other tasks

Summary:
* **Benefits of EC2**: provides secure, resizable compute capacity in the cloud as Amazon EC2 instances. It is Highly flexible, Cost effective, and quick.
* **Identify the different Amazon EC2 instance types**: General Purpose, Compute optimized, Memory optimized, Accelerated computing, Storage optimized.
* **Differentiate between the various billing options for Amazon EC2**: On-Demand, Saving plans, Reserved, Spot instances, Dedicated host.
* Summarize the benefits of Amazon EC2 Auto Scaling.
* Summarize the benefits of Elastic Load Balancing.
* Give an example of the uses for Elastic Load Balancing.
* Summarize the differences between Amazon Simple Notification Service (Amazon SNS) and Amazon Simple Queue Service (Amazon SQS).
* Summarize additional AWS compute options.

## EC2 Characteristics
* **Multitenancy**: Sharing underlying hardware between virtual machines. The hypervisor managed by AWS is responsible for coordinating (and isolating) this multitenancy.
* EC2 instances are **configurable** (what runs on them) and **resizable** (stats of the virtual machine, can be extended/virtually scaled)
* **Virtual Scaling** - On demand making EC2 instances bigger or smaller. You also control network access to EC2 instances(what requests make it through, if they are pub or private)

## How EC2 works
* **Launch**: Select template with basic configurations for your instance (operating system, application server, or applications). You also select the instance type, which is the specific hardware configuration of your instance. Specify security settings to control the network traffic that can flow into and out of your instance.
* **Connect**: Next, connect to the instance. You can connect to the instance in several ways.
* **Use**: Once connected to the instance, you can run commands to install software, add storage, copy and organize files, and more.

## EC2 Instance types
EC2 instances are optimized for different tasks.

* **General Purpose**: Balanced resources for diverse workloads (application servers | gaming servers | backends | small/medium DBs). 
* **Compute optimized**: Ideal for compute-bound applications that benefit from high-performance processors (high-performance backends | compute-intensive applications | dedicated gaming servers | optimized large batch processing | many transactions in a single group)
* **Memory optimized**: Fast performance for workloads that process large datasets in memory (High performance DB
* **Accelerated computing**: Use hardware accelerators, or coprocessors, to perform some functions more efficiently (floating-point number calculations | graphics processing | data pattern matching).
* **Storage optimized**: Designed for workloads that require high, sequential read/write access to large datasets on local storage (data-warehouse | distributed file systems | high-frequency online transaction processing (OLTP)). Designed to deliver tens of thousands of low-latency, random input/output operations per second (IOPS)to applications. 


## AMI - Amazon Machine Images
AMIs are pre-built VM images that have the basic components for what is needed to start an instance.

AMI include an OS, storage setup, architecture type, permissions for launching, and any extra SW already installed. You can use AMI to launch several EC2 instances that all have the same setup.

AMIs can be used in three ways. 
* you can create your own by building a custom AMI with specific configurations and software tailored to your needs. 
* you can use pre-configured AWS AMIs, which are set up for common operating systems and software. 
* you can purchase AMIs from the AWS Marketplace, where third-party vendors offer specialized software designed for specific use cases.

AMIs provide repeatability through a consistent environment for every new instance. Because configurations are identical and deployments automated, development and testing environments are consistent. This helps when scaling, reduces errors, and streamlines managing large-scale environments.

**What are the required configurations when launching an Amazon EC2 instance for a web server?**
* AMI
* Instance type
* Storage

**What is an AMI?**
An AMI is a pre-configured virtual machine image that contains the operating system, application server, and applications. This helps to launch EC2 instances quickly with the desired software and settings.

## How to provision AWS Resources
* Explain how to use the AWS Management Console ( web interface for managing AWS services, offering quick access to services, search functionality, and simplified workflows. With the mobile app, you monitor resources, view alarms, and check billing, supporting multiple logged-in identities at once, good to setup test env, view bills, monitoring, and non technical resources), the AWS CLI command line across Windows, macOS, and Linux. You can automate tasks through scripts, such as launching EC2 instances. (Advanced users and developers who need to automate tasks, script actions, and manage AWS resources efficiently from the command line) , and the AWS SDK (providing APIs for various programming languages, good for integrating AWS services into applications using language-specific APIs) to interact with AWS services: In AWS everything is an API call. There are three main ways: using the AWS Management Console, the AWS CLI, or the AWS SDK
* Describe the customer and AWS responsibilities regarding virtual machines.
<img width="1652" height="1475" alt="image" src="https://github.com/user-attachments/assets/3331eeb9-1e1e-4cfb-ac2f-48db34302556" />

The AWS Shared Responsibility Model outlines the division of duties between the customer and AWS. AWS handles the security of the cloud (hardware and infrastructure), whereas the customer is responsible for security in the cloud (applications, data, and access control).

* Explain the differences between managed and unmanaged services: 
An unmanaged service like Amazon EC2 requires you to perform all of the necessary security configuration and management tasks. When you deploy an EC2 instance, you are responsible for configuring security, managing the guest operating system (OS), applying updates, and setting up firewalls (security groups). You will learn more about managed and unmanaged services later.




## EC2 Pricing
* Explain the available Amazon EC2 pricing options.
* Describe when to use each pricing option based on specific use cases.
* Describe Amazon EC2 Capacity Reservations and Reserved Instance (RI) flexibility.

* **On-Demand** (Pay for duration the instance runs-hours, seconds, ..): ideal for short-term, irregular workloads that cannot be interrupted. No upfront costs or minimum contracts apply. Run until you stopped, and you pay for only the compute time you use. Used for developing and testing applications and running applications that have unpredictable usage patterns, not recommended for workloads that last a year or longer because these workloads can experience greater cost savings using Reserved Instances.
* **Saving plans** (low price in exchange for committed use over time, 1year, 3 years): Reduce EC2 costs with term commitment to instance family and Region. Savings of up to 72% compared to On-Demand rates. Any usage up to the commitment is charged at the discounted Savings rate. Beyond commitment usage is charged at regular On-Demand rates. Similar savings to  Standard Reserved Instances. Good option if you need flexibility in EC2 usage over the duration of the commitment term in a chosen Region regardless of Availability Zone, instance size, OS, or tenancy. 
  * Unlike Reserved Instances, no need to specify type, size, OS, and tenancy nor to commit to a certain number of EC2 instances over the term.       
  * EC2 Instance Savings Plans don't include an EC2 capacity reservation option. 
  - Saving plans: good for predictable workload 
  - Capacity reservation: good for workloads with strict capacity requirements in a specific AZ. Reservation are charged at On-Demand rate whether used or not.
* **Reserved instances** (for predictable use over 1 or 3yr terms, up to 75% discount compared to On-Demand. Can pay in full, half or no upfront). Must specify instance family and region.  When you purchase a Reserved Instance (RI), AWS automatically applies the discount to other instance sizes within the same family based on the instance size footprint. It also applies the discount across multiple Availability Zones for enhanced resource distribution and fault tolerance.

**Convertible Reserved Instances** are to run EC2 instances in different Availability Zones or different instance types. You trade in a deeper discount when you require flexibility to run your EC2 instances. At the end of a Reserved Instance term, you can continue using the Amazon EC2 instance without interruption. However, you are charged On-Demand rates until you terminate the instance or purchase/renew a new Reserved Instance that matches the instance attributes.

* **Spot instances** (discounted but AWS can reclaim the instances if they need them up to 90% off compared to On-Demand): Ideal for workloads with flexible start and end times, or that can withstand interruptions. Launch only when spare AWS capacity is available. Instances may be interrupted with a 2 minutes warning when capacity is no longer available.

* **Dedicated host or instance**(for compliance/security/licensing): Dedicated physical servers with Amazon EC2 instance capacity not shared with others. You can use your existing per-socket, per-core, or per-VM software licenses to help maintain license compliance. You can purchase On-Demand Dedicated Hosts and Dedicated Hosts Reservations. Of all the Amazon EC2 options that were covered, Dedicated Hosts are the most expensive. 
  * The key difference is that Dedicated Instances provide isolation without you choosing which physical server they run on. Dedicated Hosts give you an entire physical server for exclusive use, providing complete control over instance placement and resource allocation.
<img width="1680" height="1103" alt="image" src="https://github.com/user-attachments/assets/5b6dca78-079e-4ce0-b35c-e481ca7098c8" />


## Scaling
Objectives:
- Recognize the concepts of scalability and elasticity as they apply to AWS.
- Describe how AWS can help businesses adjust compute capacity based on varying demands.

**Scalability** refers to the ability of a system to handle an increased load by adding resources. You can scale up by adding more power to existing machines, or you can scale out by adding more machines. Scalability focuses on long-term capacity planning to make sure that the system can grow and accommodate more users or workloads as needed.

**Elasticity** is the ability to automatically scale resources up or down in response to real-time demand. A system can then rapidly adjust its resources, scaling out during periods of high demand and scaling in when the demand decreases. Elasticity provides cost efficiency and optimal resource usage at any given moment.

**Amazon EC2 Auto Scaling** adjusts the number of EC2 instances based on changes in application demand, providing better availability. It offers two approaches. Dynamic scaling adjusts in real time to fluctuations in demand. Predictive scaling preemptively schedules the right number of instances based on anticipated demand.

You can create Auto Scaling groups, which are collections of EC2 instances that can scale in or out to meet your application’s needs. An Auto Scaling group is configured with the following three key settings.
- **minimum capacity** defines the least number of EC2 instances required to keep the application running It's the number of EC2 instances that launch immediately after you have created the Auto Scaling group. 
- **desired capacity** is the ideal number of instances needed to handle the current workload, which Auto Scaling aims to maintain. If you do not specify the desired number of EC2 instances in an Auto Scaling group, the desired capacity defaults to your minimum capacity.
- **maximum capacity** sets an upper limit on the number of instances that can be launched, preventing over-scaling and controlling costs.

Because Amazon EC2 Auto Scaling uses EC2 instances, you pay for only the instances you use, when you use them. 

**AmazonCloudWatch** can be used to obtain metrics about usage.

Two approaches: dynamic scaling and predictive scaling.
* **Dynamic scaling** responds to changing demand. 
* **Predictive scaling** automatically schedules the right number of Amazon EC2 instances based on predicted demand.

To scale faster, you can use dynamic scaling and predictive scaling together. By adding Amazon EC2 Auto Scaling to an application, you can add new instances to the application when necessary and terminate them when no longer needed. When you create an Auto Scaling group, you can set the **minimum** number of Amazon EC2 instances. The minimum capacity is the number of Amazon EC2 instances that launch immediately after you have created the Auto Scaling group. Next, you can set the **desired capacity** at two Amazon EC2 instances even though your application needs a minimum of a single Amazon EC2 instance to run. If you do not specify the desired number of Amazon EC2 instances in an Auto Scaling group, the desired capacity defaults to your minimum capacity. The third configuration that you can set in an Auto Scaling group is the **maximum capacity**. For example, you might configure the Auto Scaling group to scale out in response to increased demand, but only to a maximum of four Amazon EC2 instances.

## Directing Traffic with **Elastic Load Balancing**
Objectives:
- Describe the challenge of traffic distribution and scalability in AWS environments.
- Recognize the benefits of Elastic Load Balancing (ELB) in AWS: Efficient traffic distribution, automatic scaling (of ELB), simplified management.
- Explain the relationship between EC2-AS and ELB in managing AWS resources. ELB and Auto Scaling work together. ELB distributes incoming traffic evenly across multiple EC2 instances. It also serves as a single-entry point for traffic into an Auto Scaling group. Auto Scaling automatically adjusts the number of EC2 instances based on demand.

**ELB: Elastic Load Balancing**: AWS service that automatically distributes incoming application traffic across multiple resources, such as EC2 instances. Elastic because it scales up/down based on traffic.

A load balancer acts as a single point of contact for incoming traffic to your Auto Scaling group, as you add/remove EC2 instances, requests route to the load balancer first and then spread across EC2 instances. The idea is to distribute the workload across multiple instances so that no single instance has to carry the bulk of it. 

### Routing methods
ELB uses several routing methods: Round Robin, Least Connections, IP Hash (for consistent routing), and Least Response time.

Although **ELB** and **Amazon EC2 Auto Scaling** are separate services, they work together to help ensure that applications running in Amazon EC2 can provide high performance and availability. 

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/c79236c0-3aa8-4423-88f1-203b77744037" />

## Messaging and Queuing
### Objectives
- Describe how Amazon SQS (Simple Queue Service) facilitates message queueing.
- Explain how Amazon SNS (Simple Notification Service) uses a pub-sub model to distribute messages.
- Identify difference between tightly and loosely coupled architectures.
- Explain benefits of message queues.

To help maintain application availability when a single component fails, you can design your application through a microservices approach. In a microservices approach, application components are loosely coupled. In this case, if a single component fails, the other components continue to work because they are communicating with each other. The loose coupling prevents the entire application from failing. When designing applications on AWS, you can take a microservices approach with services and components that fulfill different functions. Two services facilitate application integration: **Amazon Simple Notification Service (Amazon SNS)** and **Amazon Simple Queue Service (Amazon SQS)**.
* **Amazon SNS**: is a publish/subscribe service. Using Amazon SNS topics, a publisher publishes messages to subscribers.
* **Amazon SQS**: is a message queuing service. Using SQS, you can send, store, and receive messages between software components, without losing messages or requiring other services to be available. In Amazon SQS, an application sends messages into a queue. A user or service retrieves a message from the queue, processes it, and then deletes it from the queue. For decoupled applications and microservices, Amazon SQS enables you to send, store, and retrieve messages between components. 

## Additional Compute Services
If you have applications that you want to run in Amazon EC2, you must 1) Provision instances (virtual servers), 2) Upload your code, and 3) continue to manage the instances while your application is running.

The term “serverless” means that your code runs on servers, but you do not need to provision or manage these servers. With serverless computing, you can focus more on innovating new products and features instead of maintaining servers. Furthermore serverless computing scales automatically. Serverless computing can adjust the applications' capacity by modifying the units of consumptions, such as throughput and memory. 

### AWS Lambda
**AWS Lambda** is a service that lets you run code without needing to provision or manage servers. While using AWS Lambda, you pay only for the compute time that you consume. Charges apply only when your code is running. You can also run code for virtually any type of application or backend service, all with zero administration. For example, a simple Lambda function might involve automatically resizing uploaded images to the AWS Cloud. In this case, the function triggers when uploading a new image. 

How AWS Lambda works
![image](https://github.com/user-attachments/assets/a8256524-a80c-444d-bc40-8d340a26cf1a)

1 You upload your code to Lambda. 
2 You set your code to trigger from an event source, such as AWS services, mobile applications, or HTTP endpoints.
3 Lambda runs your code only when triggered.
4 You pay only for the compute time that you use. In the previous example of resizing images, you would pay only for the compute time that you use when uploading new images. Uploading the images triggers Lambda to run code for the image resizing function.

### Containers
In AWS, you can also build and run containerized applications.

Two services provide container orchestration in AWS: **Amazon Elastic Container Service** (ECS) and **Amazon Elastic Kubernetes Service** (EKS).

* **Amazon ECS**: is a highly scalable, high-performance container management system that enables you to run and scale containerized applications on AWS.  Amazon ECS supports Docker containers. Docker is a software platform that enables you to build, test, and deploy applications quickly. AWS supports the use of open-source Docker Community Edition and subscription-based Docker Enterprise Edition. With Amazon ECS, you can use API calls to launch and stop Docker-enabled applications.
* **Amazon EKS**: is a fully managed service that you can use to run Kubernetes on AWS. Kubernetes is open-source software that enables you to deploy and manage containerized applications at scale.
* **AWS Fargate**: is a serverless compute engine for containers. It works with both Amazon ECS and Amazon EKS. When using AWS Fargate, you do not need to provision or manage servers. AWS Fargate manages your server infrastructure for you. You can focus more on innovating and developing your applications, and you pay only for the resources that are required to run your containers.