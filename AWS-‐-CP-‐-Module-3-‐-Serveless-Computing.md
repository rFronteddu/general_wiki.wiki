## Objectives
- Describe the differences between unmanaged, managed, and serverless compute services in AWS.
- Describe the customer and AWS responsibilities regarding serverless computing.
EC2 are virtual machines that you can provision on AWS. EC2 offers a great control and requires you to manage those instances over time. As stated before, AWS is responsible for the security of the cloud while the Customer is responsible for the security in the cloud. Also remember that some responsibilities are shared such as network and firewall configurations, identity and access and more.

**Unmanaged**services (like EC2): AWS takes care of physical infrastructure, you're responsible for setting up, securing, and maintaining the OS, network configurations, and applications on your instances. AWS only takes care of the physical hardware.

**Managed**: AWS handles much of the operational overhead, you might still need to perform some provisioning or configuration depending on the service.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/94cdb5df-411a-4125-aaf7-3daa6be4862d" />

**Fully-managed** services/serverless (such as lambda) eliminate the need to provision/manage servers. The underlying infrastructure is fully managed by AWS.

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/ec1a990f-413d-4085-955a-21ec4554603d" />

The term **serverless** means that your code runs on servers, but you do not need to provision or manage these servers. Serverless computing scales automatically and can adjust the applications' capacity by modifying the units of consumptions, such as throughput and memory.

### AWS Lambda
- Recall what Lambda is and its core functionality as a serverless compute service.
- Identify the key components of Lambda, such as triggers, functions, and scaling.

**AWS Lambda** is serverless (also known as function as a service) compute service that runs code in response to events without the need to provision or manage servers. It automatically manages the underlying infrastructure, scaling resources based on the volume of requests. Charges apply only when your code is running. You can also run code for virtually any type of application or backend service, all with zero administration. **The maximum duration of a Lambda is 15 minutes.**

How AWS Lambda works
1 You upload your code to Lambda. 
2 You set your code to trigger from an event source, such as AWS services, mobile applications, or HTTP endpoints.
3 Lambda runs your code only when triggered.
4 You pay only for the compute time that you use.

Lambda is ideal for building responsive, event-driven applications.

The key components of AWS Lambda are the function, triggers, and runtimes.

### Containers
In AWS, you can also build and run containerized applications. Containers provide a reliable way to package your application’s code and dependencies into a single, portable unit, making them ideal for workflows that require high security, reliability, and scalability.

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/08d755a4-16dd-4677-bbe7-755030755b4c" />

* **Amazon ECS - Elastic Container Service**: is a streamlined and integrated orchestrator. It supports Docker containers. 
  * With EC2: Ideal if you need control over infrastructure.
  * With Fargate: Serverless option-- no server management.
* **Amazon EKS**: is a (more complex) fully managed Kubernetes orchestrator.
  * With EC2: Best for full control. Ideal for large, complex workloads.
  * With Fargate: Serverless option.

* **Amazon ECR -- Elastic Container Registry**: Is a fully managed container image registry to store container images.
* Containers can run in EC2 or Fargate. In EC2, you manage the VM that run the containers.
* **Fargate**: is a serverless compute engine for containers (you do not need to provision or manage servers). Works both with both ECS and EKS. Fargate manages your server infrastructure for you. You pay only for the resources that are required to run your containers.

Putting it together:
* Upload container image to ECR
 Choose an orchestration service (ECS or EKS)
* Select compute platform to run your container (EC2 or Fargate)

## Additional Compute Services
- Describe how **Elastic Beanstalk** streamlines environment provisioning and management.
- Explain how **AWS Batch** manages large-scale computing tasks and automatically adjusts resources based on demand.
- Identify how **Amazon Lightsail** streamlines web application setup and management without the need for complex infrastructure.
- Describe how **AWS Outposts** extends AWS services to on-premises environments, supporting hybrid cloud architectures.

**Elastic Beanstalk**: Fully managed service that streamlines deployment/management/scaling of web applications.

**Batch**: Fully manage service to run batch computing workloads.

**Lightsail**: Provides virtual private servers, storage, db, and networking at predictable monthly price. AWS experience without complexity of full Management Console.

**Outpost**: Fully managed hybrid cloud that extends AWS infra and service to on-premises data centers.




**************************************
************************************** Next will become module 4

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