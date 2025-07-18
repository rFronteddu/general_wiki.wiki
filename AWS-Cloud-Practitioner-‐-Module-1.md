# Module 1
## Objectives:
* **Summarize the benefits of AWS**: Trade upfront expense for variable expenses, no money spent to run and maintain data centers, no capacity guessing, benefit from economies of scale, increase speed and agility, go global in minutes.
* Describe differences between **on-demand delivery** and **cloud deployments**: **IaaS**, **PaaS**, and  **SaaS**.
* Summarize the **pay-as-you-go** pricing model.

## AWS Cloud
* **AWS**: AWS provides on-demand delivery of technology services through the Internet with pay-as-you-go pricing.
* **Cloud computing**: On-demand delivery of IT resources and applications through the internet with pay-as-you-go pricing.

## Fundamental cloud computing model:
* **EC2 - Amazon Elastic Compute Cloud**: an instance of EC2 is a virtual server.
* **Client-server model**: In computing, a client can be a web browser or desktop application that a person interacts with to make requests to computer servers. A server can be services, such as Amazon Elastic Compute Cloud (Amazon EC2) – a type of virtual server.
* **Pay for what you use model**: you only pay for the instances you request that are running. You don't need to tell AWS before, when you find you need it you can request it.
* **Undifferentiated heavy lifting of IT**: AWS wants to provide task/components that are common, often repetitive and time consuming (e.g. spin a DB) that do not differentiate between businesses.

## Deployment models for cloud computing
The three cloud computing deployment models are **cloud-based**, **on-premises**, and **hybrid**. 

* **Cloud-Based**: In a cloud-based deployment model, you can migrate existing applications to the cloud, or you can design and build new applications in the cloud. You can build those applications on low-level infrastructure that requires your IT staff to manage them. Alternatively, you can build them using higher-level services that reduce the management, architecting, and scaling requirements of the core infrastructure. For example, a company might create an application consisting of virtual servers, databases, and networking components that are fully based in the cloud.
  * Run all parts of the application in the cloud.
  * Migrate existing applications to the cloud.
  * Design and build new applications in the cloud.

* **On-Premise**: For example, you might have applications that run on technology that is fully kept in your on-premises data center. Though this model is much like legacy IT infrastructure, its incorporation of application management and virtualization technologies helps to increase resource utilization.
  * Deploy resources by using virtualization and resource management tools.
  * Increase resource utilization by using application management and virtualization technologies.
  * **On-premises deployment is also known as a private cloud deployment**. In this model, resources are deployed on premises by using virtualization and resource management tools.
* **Hybrid**: **In a hybrid deployment, cloud-based resources are connected to on-premises infrastructure**. You might want to use this approach in a number of situations. For example, you have legacy applications that are better maintained on premises, or government regulations require your business to keep certain records on premises.
  * Connect cloud-based resources to on-premises infrastructure.
  * Integrate cloud-based resources with legacy IT applications.

## Benefits of cloud computing:
* **Trade upfront expense for variable expenses**: Pay only for resources (data centers, physical servers,..) you use.

* **Stop spending money to run and maintain data centers**: ..., you rent the hardware and can focus on the software.
* **Stop guessing capacity**: cloud computing can adapt in scale base on use.
* **Benefits from massive economies of scale**: By centralizing server maintenance, lower costs for everyone.
* **Increase speed and agility**: Quick access to new resources compared from ordering and deploying them on premises.
* **Go global in minutes**: AWS is deployed all over, easy to go global.


## Cloud Computing Models
* **IaaS** contains the basic building blocks for cloud IT and typically provides access to networking features, computers (virtual or on dedicated hardware), and data storage space. IaaS vendors can help you with the highest level of flexibility and management control over your IT resources and is the type most similar to existing IT resources that many IT departments and developers are familiar with.

* **PaaS** vendors remove the need for organizations to manage the underlying infrastructure (usually hardware and operating systems), and this integration allows you to focus on the deployment and management of your applications. This helps you be more efficient, as you don’t need to worry about resource procurement, capacity planning, software maintenance, patching, or any of the other undifferentiated heavy lifting involved in running your application.

* **SaaS** vendors provide you with software applications that are run and managed by the vendor. In most cases, people referring to SaaS are referring to third-party end-user applications. With a SaaS offering you do not have to worry about how the service is maintained or how the underlying infrastructure is managed; you only need think about how you will use that particular piece of software. A common example of a SaaS application is web-based email where you can send and receive email without having to manage feature additions or maintain the servers and operating systems that the email program is running on.

## Regions and Availability Zones
* **Define AWS Regions and Availability Zones**: AWS **Regions** are physical locations around the world that contain groups of data centers. These groups of data centers are called **Availability Zones**. Each AWS Region consists of a **minimum of three** physically separate Availability Zones within a geographic area. An Availability Zone consists of one or more data centers with redundant power, networking, and connectivity. Regions and Availability Zones are designed to provide low-latency, fault-tolerant access to services for users within a given area.
* **Explain the benefits of high availability and fault tolerance**: High availability is making sure applications stay accessible with minimum downtime. Even if one components fail another is ready to pick the slack. Fault tolerance takes it a step forward by having a system work even if multiple components fail. 

## AWS Shared Responsibility Model:
The AWS Shared Responsibility Model is a concept designed to help AWS and customers work together to create a secure, functional cloud environment.

* Describe and differentiate between customer responsibilities, AWS responsibilities, and shared responsibilities in the AWS Cloud: 
  * **Customers are responsible** for managing security requirements for their data, including which data they store on AWS and who has access to that data. Customers also control how access to the data is granted, managed, and revoked. Additionally, customers are responsible for client-side encryption.
  * **(Shared)** Depending on the service used, responsibilities might shift between the customer and AWS. Components such as server-side encryption, network traffic protection, platform and application management, and OS, network, and firewall configuration vary by service in terms of who is responsible for these items.
  * **AWS is responsible** for protecting the infrastructure that runs all of the services offered in the AWS Cloud. This infrastructure is composed of the hardware, software, networking, and facilities that run AWS Cloud services.

## Cloud Concepts to Real Life Use Cases
* Explain how fundamental cloud concepts, such as the AWS Global Infrastructure and AWS Shared Responsibility Model, work together to form real-world business solutions.


