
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