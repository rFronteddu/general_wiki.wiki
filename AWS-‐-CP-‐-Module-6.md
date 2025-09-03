
## Introduction To Storage
- Describe and differentiate between block, object, and file storage.
- Identify the primary AWS services for block, object, and file storage.
- Identify how the AWS shared responsibility model applies to AWS storage services.

* **Block Storage**: Provides persistent, low-latency block-level storage volumes that attach to EC2 instances like physical HD. Can be encrypted, backed up via snapshots, and modified while in use without disrupting the instance. **Two Primary services**:
  * **EC2 Instance Store**: unmanaged non-persistent, high-performance block for temporary data.
  * **Elastic Block Store (EBS)**: Managed for persistent block storage volumes.

* **Object storage**: Data storage architecture that manages data as objects in a flat address space. Scales well, supports metadata for search and analytics. **Primary service**:
  * **Simple Storage Service(S3)**: Fully managed.
  
* **File Storage**: Provides file systems accessible over networks so multiple users can access same data simultaneously.
  * **Elastic File System (EFS)**: Fully managed, NSF file system for on-premise and cloud.
  * **FSx**: Fully managed for popular file systems.

* Additional Storage services:
  * **Storage GW**: Fully managed, hybrid-cloud to provide cloud storage with on-premises access.
  * **Elastic Disaster Recovery**: Fully managed, to recover resources into AWS.

The AWS shared responsibility model groups services into three categories based on the ownership of administrative tasks. These categories are fully managed, managed, and unmanaged.
* **Fully Managed**:  AWS is responsible for everything from the hardware and infrastructure up through the entire storage stack. This includes data durability, availability, encryption at rest, and replication. Customers are only responsible for data management, access controls, and proper service configuration.
* **Managed**: AWS manages the underlying storage infrastructure, hardware redundancy, and volume replication. Customers are responsible for data backup strategies, encryption configuration, volume performance optimization, and capacity planning.
* **Unmanaged**: customers takes full responsibility for data management, backup/recovery, encryption, performance optimization, and durability. AWS only maintains the underlying physical hardware and network infrastructure.

## Block Storage - Instance Store (Temp) And EBS (Permanent)
- Describe Amazon EC2 instance store, including its benefits and use cases: Amazon EC2 instance store isn't a stand-alone AWS block storage service. Rather, it refers to the block-level storage that is physically attached to the EC2 instance host computer. Depending on the type of instance, EC2 instance store might come attached as the default storage. Since its data is lost when an instance is stopped or terminated, EC2 instance store is best for temporary memory-based storage needs like buffers, caches, and scratch data. Key takeaway: **no data persistence**, performant, cost effective.
- Describe Amazon EBS, including its benefits and use cases:Amazon EBS provides persistent block-level storage volumes for use with Amazon EC2 instances. EBS volumes act like external hard drives, offering consistent and low-latency performance for workloads like databases and file systems. EBS volumes can be conveniently backed up, resized, and attached to different EC2 instances. To create an EBS volume, you define the configuration for things like volume size and type. After the volume has been created, it can be attached to an Amazon EC2 instance. Because EBS volumes are for data that needs to persist, it’s important to back up the data. It's recommended that you take incremental backups of EBS volumes by creating Amazon EBS snapshots. **Key takeaway: data persistence**. EBS volumes support data portability through their ability to detach and reattach to instances as needed. Amazon EBS ensures data protection through automatic replication within the same Availability Zone. EBS volumes have a lifecycle that is independent from EC2 instances. 

## EBS Data Lifecycle
- Describe Amazon EBS snapshots and their use cases for data management.
- Describe the Amazon EBS data lifecycle and how it integrates with AWS services.
- Identify the customer responsibility in relation to EBS snapshots and Amazon Data Lifecycle Manager

EBS snapshots are point-in-time backups of EBS volume. They can be used for disaster recovery, data migration, volume resizing, and for creating consistent backups of production workloads. EBS snapshots are incremental, so they only save the blocks on the volume that have changed after your most recent snapshot.

EBS snapshots can be used to create multiple new volumes, and new volumes created from a snapshot are an exact copy of the original volume at the time the snapshot was taken. Snapshots of EBS volumes are stored redundantly in multiple Availability Zones using Amazon S3.  

As the customer, you are responsible for scheduling and managing regular EBS snapshots as part of your backup strategy. This includes monitoring snapshot costs and deleting unnecessary snapshots to avoid excessive charges. You also need to make sure sensitive data within snapshots is encrypted, verify snapshot integrity, and test restoration procedures regularly.

You can automate the creation, retention, and deletion of EBS snapshots using Amazon Data Lifecycle Manager.  Amazon Data Lifecycle Manager can schedule snapshots during off-peak hours to minimize performance impact and automatically delete outdated backups to control storage costs.

## S3
- Describe Amazon S3, including its benefits and use cases.
- Identify the security management features of Amazon S3.

Object storage is particularly well-suited for handling large amounts of unstructured data, such as documents, images, and videos. Amazon S3 stores files as objects in containers known as buckets, and each object can range in size from a few bytes to several terabytes.

An object in Amazon S3 is the fundamental unit of data storage. When you upload a file to Amazon S3, it becomes an object and is stored durably across multiple facilities within your chosen Region. Each object typically includes the data itself, metadata, and a unique identifier, or key. Objects can be of any file type, such as images, videos, documents, or application data, and can range in size from a few bytes to several terabytes. Each Amazon S3 object is uniquely identified within a bucket by its key, which is essentially its file name. Objects also have properties like version ID, access control information, and user-defined metadata.

An S3 bucket is a container for storing objects in Amazon S3. Buckets have a globally unique name across all of AWS, which helps to identify and organize your stored data.

Buckets serve as the basic unit for access control and can hold a virtually unlimited number of objects. They play a crucial role in data management by making it possible to group related objects and apply policies at the bucket level.

When creating a bucket, you specify its name and the Region where it will reside. Buckets can be configured with various settings, including versioning, logging, and access permissions.

Benefits:
* Unlimited storage
* Object lifecycle management
* Broad range of use cases

Everything you store in Amazon S3 is private by default. You must explicitly grant permissions to access these resources. If you want your Amazon S3 data to be available to everyone on the internet, you can choose to make your buckets and objects public. To more granularly define who can do what with your Amazon S3 resources, Amazon S3 provides several security management features such as bucket policies (which actions are enabled on the bucket and on bucket objects), identity-based policies (control what actions users, groups, or roles can perform on S3 resources using identity-based policies.), and encryption (at rest (storage) and in transit (comms)).