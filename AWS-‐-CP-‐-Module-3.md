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