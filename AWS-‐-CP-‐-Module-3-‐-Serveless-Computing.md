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


<html>
<body>
<!--StartFragment-->
Containers on AWS(opens in a new tab) | The AWS Containers Services page provides an overview of the AWS container offerings, including services for container image storage, orchestration, and compute. These offerings are designed to streamline the deployment and management of containerized applications.
-- | --
Amazon Elastic Container Registry(opens in a new tab) | The Amazon ECR is a fully managed service for storing, managing, and deploying container images securely at scale.
Amazon Elastic Container Service(opens in a new tab) | Amazon ECS is a fully managed service that streamlines the deployment, management, and scaling of containerized applications on AWS.
Amazon Elastic Kubernetes Service(opens in a new tab) | Amazon EKS is a fully managed Kubernetes service that streamlines running Kubernetes clusters on AWS and on premises. It automates infrastructure management and integrates with AWS networking, security, and storage services.
AWS Fargate(opens in a new tab) | Fargate is a serverless compute engine for running containers without managing servers. It is integrated with Amazon ECS and Amazon EKS.
AWS Elastic Beanstalk(opens in a new tab) | Elastic Beanstalk is a fully managed service for deploying and scaling web applications without managing infrastructure.
AWS Batch(opens in a new tab) | AWS Batch is a fully managed service for efficiently running large-scale batch computing jobs on AWS.
What is Amazon Lightsail?(opens in a new tab) | Lightsail is a simplified cloud platform offering VPS, containers, and databases with predictable pricing.
What is AWS Outposts?(opens in a new tab) | AWS Outposts extends AWS infrastructure and services to on-premises locations for low-latency, local data processing.
Choosing a modern application strategy(opens in a new tab) | The AWS Decision Guide for Modern Application Strategy helps organizations determine the most suitable development approach—serverless or Kubernetes—based on their operational model, team structure, and workload requirements.

<!--EndFragment-->
</body>
</html>[Containers on AWS(opens in a new tab)](https://aws.amazon.com/containers/services/)

The AWS Containers Services page provides an overview of the AWS container offerings, including services for container image storage, orchestration, and compute. These offerings are designed to streamline the deployment and management of containerized applications.

[Amazon Elastic Container Registry(opens in a new tab)](https://aws.amazon.com/ecr/)

The Amazon ECR is a fully managed service for storing, managing, and deploying container images securely at scale.

[Amazon Elastic Container Service(opens in a new tab)](https://aws.amazon.com/ecs/)

Amazon ECS is a fully managed service that streamlines the deployment, management, and scaling of containerized applications on AWS.

[Amazon Elastic Kubernetes Service(opens in a new tab)](https://aws.amazon.com/eks/)

Amazon EKS is a fully managed Kubernetes service that streamlines running Kubernetes clusters on AWS and on premises. It automates infrastructure management and integrates with AWS networking, security, and storage services.

[AWS Fargate(opens in a new tab)](https://aws.amazon.com/fargate/)

Fargate is a serverless compute engine for running containers without managing servers. It is integrated with Amazon ECS and Amazon EKS.

[AWS Elastic Beanstalk(opens in a new tab)](https://aws.amazon.com/elasticbeanstalk/?gclid=EAIaIQobChMIpb-UsKDfjAMVfWJHAR2d6xQ1EAAYASAAEgLN5PD_BwE&trk=b1c3dd7d-1b94-4b82-99e3-c1505e3a55fb&sc_channel=ps&ef_id=EAIaIQobChMIpb-UsKDfjAMVfWJHAR2d6xQ1EAAYASAAEgLN5PD_BwE:G:s&s_kwcid=AL!4422!3!651737511569!e!!g!!elastic%20bean%20stalk!19845796021!146736269029)

Elastic Beanstalk is a fully managed service for deploying and scaling web applications without managing infrastructure.

[AWS Batch(opens in a new tab)](https://aws.amazon.com/batch/)

AWS Batch is a fully managed service for efficiently running large-scale batch computing jobs on AWS.

[What is Amazon Lightsail?(opens in a new tab)](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html)

Lightsail is a simplified cloud platform offering VPS, containers, and databases with predictable pricing.

[What is AWS Outposts?(opens in a new tab)](https://docs.aws.amazon.com/outposts/latest/server-userguide/what-is-outposts.html)

AWS Outposts extends AWS infrastructure and services to on-premises locations for low-latency, local data processing.

[Choosing a modern application strategy(opens in a new tab)](https://docs.aws.amazon.com/decision-guides/latest/modern-apps-strategy-on-aws-how-to-choose/modern-apps-strategy-on-aws-how-to-choose.html)

The AWS Decision Guide for Modern Application Strategy helps organizations determine the most suitable development approach—serverless or Kubernetes—based on their operational model, team structure, and workload requirements.