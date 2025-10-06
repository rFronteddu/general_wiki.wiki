# Security in AWS
## Introduction
* Describe how authentication and authorization help secure enterprise data.
* Identify customer and AWS security responsibilities in the cloud.
* Identify different types of AWS security controls.

* **Authentication** is the process of verifying the identity of a user or entity through credentials like a username and password combination.
* **Authorization** grants users certain access rights and permissions that determine which actions they can perform in a system or application. 

Cloud security is a shared responsibility between customers and AWS.
**Customers** maintain complete control over their content As a result, customers are responsible for securing everything they create and manage in the AWS Cloud. This includes : 
* Managing the security of data, systems, and applications
* Deciding what data and workloads to store or run in AWS
* Determining which AWS services to use
* Controlling who has access to environments and resources

**AWS** is responsible for security of the cloud. AWS operates, manages, and controls the components at all layers of the infrastructure. This includes:
* The foundational software that powers AWS services
* The virtualization layer
* The hardware and global infrastructure that supports the data centers from which services operate.

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/b7655457-67b1-4644-9ce0-bea1b1db71cc" />
 
AWS offers multiple security mechanisms to protect your cloud resources. These controls can help you do the following:
* Prevent security incidents through proper permission and access management.
* Protect networks, applications, and data.
* Detect and respond to security incidents as they occur.

## Preventing Unauthorized Access
* Describe the benefits and purpose of AWS Identity and Access Management (IAM).
* Identify best practices for protecting the AWS account root user.
* Define IAM identities and policies that support the principle of least privilege.
* Describe the benefits and purpose of additional AWS services that support the principle of least privilege.

**AWS Identity and Access Management (IAM)**: Securely manage identities and access to AWS services and resources. With IAM, **by default, all actions are denied**. When you grant permissions, you should provide access only on a need-to-have basis. This concept is called the **principle of least privilege**.

IAM provides users, groups, and roles so you can configure access based on your company’s specific operational and security needs. IAM policies define the needed access for these identities.
* **AWS account root user**: All AWS accounts are given an AWS account root user. The root user is the account owner and has permission to do anything inside the AWS account. It is recommended to use a strong password and multi-factor authentication (MFA). To handle daily tasks, you should create other IAM identities, such as IAM users.
* **IAM users**: An IAM user represents a person or application that interacts with AWS services and resources. It consists of a name and credentials. AWS recommends creating individual IAM users for each person who needs to access the AWS account, so they have their own unique set of security credentials.
* **IAM groups**: An IAM group is a collection of IAM users. When you assign permissions to a group, all users in the group inherit the permissions.
* **IAM roles**: An IAM role is an identity you can assume to gain temporary access to permissions. When someone assumes an IAM role, they abandon all previous permissions they had under a previous role and assume the permissions of the new role.
* **IAM policies**: An IAM policy is a JSON document that allows or denies permission to access AWS services and resources. IAM policies can also define the level of access to resources.



## Additional access management services
* **AWS IAM Identity Center**: IAM Identity Center centralizes identity and access management across AWS accounts and applications. IAM Identity Center can also connect to an existing identity source and provide your workforce with single sign-on access to all your connected AWS services and accounts. This is called federated identity management. **Federated identity management** is a system that allows users to access multiple applications, services, or domains using a single set of credentials.
* **AWS Secrets Manager**: Secrets Manager provides a secure way to manage, rotate, and retrieve database credentials, API keys, and other secrets throughout their lifecycle. This helps keep your applications, services, and IT resources safe. **Secrets** are confidential or private information intended to be known only to specific individuals or groups. Examples include passwords, database credentials, and API keys.
* **AWS Systems Manager**: Systems Manager provides a centralized view of nodes across your organization’s accounts and Regions and multi-cloud and hybrid environments. With this service, you can quickly access node information, such as ID and operating system details, and automate registry edits, user management, and security patching. **Nodes** are connection points in a network, system, or structure.

## Protecting Networks And Applications:





