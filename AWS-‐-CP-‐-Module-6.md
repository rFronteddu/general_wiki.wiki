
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

### S3 Storage Classes and Lifecycle
- Describe the different Amazon S3 storage classes and how they differ from each other.
- Describe Amazon S3 Lifecycle policies and how they relate to pricing.

S3 offers various storage classes to suit a variety of workloads with specific performance, access, resiliency, and cost requirements. They're also designed to address data residency requirements, unpredictable access patterns, archival storage needs, and offer the most cost-effective options for different access patterns.

* **S3 Standard**: General-purpose storage. Default.
* **S3 Intelligent-Tiering**: This tier is useful if your data has unknown or changing access patterns. S3 Intelligent-Tiering stores objects in three tiers: a frequent access tier, an infrequent access tier, and an archive instant access tier. Amazon S3 monitors access patterns of your data and automatically moves your data to the most cost-effective storage tier based on frequency of access.
* **S3 Standard Infrequent Access (S3SIA)**: For data that is accessed less frequently but requires rapid access when needed. Ideal to store long-term backups, disaster recovery files, and so on.
* **S3 One Zone IA**: Stores data in a single Availability Zone, reducing costs compared to S3 Standard-IA, which uses three zones. This storage class suits customers seeking affordable storage for infrequently accessed data without high availability needs. Good for secondary backups or easily recreatable data.
* **S3 Express One Zone**: Stores data in a single Availability Zone. It was purpose-built to deliver consistent single-digit millisecond data access for your most frequently accessed data and latency-sensitive applications.  Speed up to 10x faster and request costs up to 80% lower than S3 Standard.
* **S3 Glacier Instant Retrieval**: For archiving data that is rarely accessed and requires millisecond retrieval. Data stored in this storage class offers a cost savings of up to 68 percent compared to the S3 Standard-IA storage class, with the same latency and throughput performance.
  * **Glacier Flexible Retrieval**: Offers low-cost storage for archived data that is accessed 1–2 times per year, 1–5 minutes for access using an expedited retrieval. You can also request bulk retrievals in up to 5–12 hours at no additional cost. Good for backup, disaster recovery, offsite data storage needs, and for when some data occasionally must be retrieved in minutes.
 * **Glacier Deep Archive**: Lowest-cost Amazon S3 storage class. It supports long-term retention and digital preservation for data that might be accessed once or twice per year. Default retrieval time of 12 hours. It is designed for customers that retain data sets for 7–10 years or longer, to meet regulatory compliance requirements.
* **S3 Outposts**: Outposts delivers object storage to your on-premises AWS Outposts environment using Amazon S3 APIs and features, and serves workloads with local data residency requirements. It also helps maintain optimal performance when data must remain in close proximity to on-premises applications.

### S3 Lifecycle
To avoid manually managing your object storage tier configurations, you can use S3 Lifecycle configurations to automate the process. When you define a lifecycle configuration for an object or group of objects, you can choose to automate between two types of actions, as follows:
* **Transition actions**: define when objects should transition to another storage class.
* **Expiration actions**: define when objects expire and should be permanently deleted

## Amazon EFS
- Describe Amazon EFS, including its benefits and use cases.
- Describe Amazon EFS storage classes and how they can impact pricing.
- Describe the EFS lifecycle policies and how they interact with storage classes.

Amazon EFS is a fully managed, scalable file storage service for use with AWS cloud services and on-premises resources. It operates using the Linux Network File System (NFS) protocol, and automatically scales to petabytes as you add or remove files without disrupting applications. EFS is designed to support a wide variety of workloads and can be accessed by multiple EC2 instances simultaneously.

* Amazon EFS automatically replicates data across multiple Availability Zones in a region.
* Amazon EFS supports thousands of concurrent NFS connections
* Amazon EFS automatically grows and shrinks as you add and remove files

**Storage classes**:
* **Standard**: The EFS Standard and EFS Standard-Infrequent Access (Standard-IA) storage classes offer Multi-AZ resilience and the highest levels of durability and availability. They have a higher cost associated with them due to higher availability and durability.
* **One Zone**: The EFS One Zone and EFS One Zone-Infrequent Access (EFS One Zone-IA) provide additional savings by saving your data in a single Availability Zone. By using just one Availability Zone, you can reduce your storage costs when compared to the Standard EFS storage classes.
* **Archive Storage**: The EFS Archive storage class is cost-optimized for data that is accessed only a few times a year or less and that does not need the sub-millisecond latencies of EFS Standard. EFS Archive offers a storage price up to 50% lower compared to EFS Infrequent Access, providing a more cost-optimized experience for cold, rarely-accessed data.

**Lifecycle**" You can create lifecycle policies that determine when and how files transition between different storage tiers. These automated policies help ensure your data resides in the most cost-effective storage class without manual intervention.
  * **Transition to IA**: This policy instructs lifecycle management when to move files into the Infrequent Access storage, which is cost-optimized for data that is accessed only a few times each quarter. By default, files that are not accessed in Standard storage for 30 days are transitioned into IA.
  * **Transition to Archive**: This policy instructs lifecycle management when to move files into the Archive storage class, which is cost-optimized for data that is accessed only a few times each year or less. By default, files that are not accessed in Standard storage for 90 days are transitioned into Archive.
  * **Transition to Standard**: This policy instructs lifecycle management whether to transition files out of IA or Archive and back into Standard storage when the files are accessed in the IA or Archive storage. By default, files are not moved back to Standard storage, and they remain in the IA or Archive storage class when they are accessed.

## Amazon FSx
- Describe Amazon FSx, including its benefits and use cases.
- Describe the available file system options for Amazon FSx.

Fully managed File System that supports multiple filesystem protocols, including Windows File Server, Lustre, OpenZFS, and NetAPP ONTAP. It handles hardware provisioning, patching, and backups.


## AWS Storage GW
- Describe AWS Storage Gateway, including its benefits and use cases.
- Describe the three available gateway types in Storage Gateway.

Storage Gateway is a hybrid cloud storage service that makes it possible to seamlessly integrate on-premises environments with AWS Cloud storage. You can use it to extend your local storage to the cloud while maintaining low-latency access to frequently used data.

ou can use Storage Gateway to streamline storage management and reduce costs for practical hybrid cloud storage use cases. These include moving backups to the cloud, using on-premises file shares backed by cloud storage, and providing low-latency access to data in AWS for on-premises applications.

* Smooth connectivity between on-premises applications and AWS Cloud storage, preserving existing workflows and minimizing disruption.
* centralized management of hybrid storage environments, enhancing accessibility, security, and compliance.
* locally keeps frequently accessed data for quick access while managing less-used data in the cloud.
* Reduces on-premises storage costs by using cloud storage for data archiving, backup, and disaster recovery purposes.

**GW Types**:
Storage Gateway offers three distinct types of gateways to meet different hybrid storage needs:
* **S3 File Gateway**: bridges your local environment with Amazon S3. It provides on-premises applications with access to virtually unlimited cloud storage through familiar file protocols. S3 File Gateway makes it possible to store and retrieve cloud objects using familiar file operations. When you deploy an S3 File Gateway, it appears to your local systems as a standard file server. Files written to this server are automatically uploaded to Amazon S3 while maintaining local access to recently used data through intelligent caching. This means your applications can continue working with files as they always have while the actual data is securely stored in the AWS Cloud.

* **Volume GW**: With Volume Gateway, you create virtual storage volumes while maintaining local access to your data. It essentially functions as a bridge between your on-premises infrastructure and AWS Cloud storage by presenting your cloud data as iSCSI volumes that can be mounted by your existing applications. Volume Gateway operates in two main configurations:
  * **Cached volume mode** stores primary data in the cloud while frequently accessed data is cached locally for low-latency access.
  * **Stored volume mode** locally keeps your complete dataset while asynchronously backing it up to the cloud as EBS snapshots.
* **Tape GW**:  makes it possible to replace physical tape infrastructure with virtual tape capabilities while benefitting from the durability and scalability of AWS Cloud storage. Tape Gateway provides an interface that works with existing tape backup software, making the transition from physical tapes to cloud storage seamless. When you deploy a Tape Gateway, it presents itself to your backup applications as standard tape hardware. Your backup software writes data to these virtual tapes just as it would to physical tapes and stored in Amazon S3. You can also configure Tape Gateway to automatically transition less frequently accessed data to a more cost-effective storage class for long-term retention.

## AWS Elastic Disaster Recovery
- Describe Elastic Disaster Recovery, including its benefits and use cases.

Elastic Disaster Recovery replicates critical workloads to AWS with minimal downtime. Your servers' block-level data is continuously replicated to AWS, making it ideal for uses that require robust disaster recovery solutions. It supports both physical and virtual servers to enable rapid recovery during disruptions, which is particularly valuable for industries like healthcare where system availability is crucial.

You can use Elastic Disaster Recovery to reduce downtimes and data loss while eliminating the costs associated with maintaining secondary data centers. It also offers non-disruptive disaster recovery testing, meaning it's capable of quickly launching recovery instances when needed.

Benefits:
* Business Resilience: Maintain business operations with continuous block-level data replication and the ability to recover workloads within minutes during disruptions.
* Streamlined Disaster Recovery: Automate disaster recovery processes through an intuitive console, reducing complex manual configurations and minimizing the risk of human error.
* Cost optimization: Eliminate expensive secondary data centers and pay only for what you use, with minimal upfront investment and no standby infrastructure costs.

