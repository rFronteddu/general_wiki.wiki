## Objectives:
* Describe the benefits of Amazon EC2 at a basic level.
* Identify the different Amazon EC2 instance types.
* Differentiate between the various billing options for Amazon EC2.
* Summarize the benefits of Amazon EC2 Auto Scaling.
* Summarize the benefits of Elastic Load Balancing.
* Give an example of the uses for Elastic Load Balancing.
* Summarize the differences between Amazon Simple Notification Service (Amazon SNS) and Amazon Simple Queue Service (Amazon SQS).
* Summarize additional AWS compute options.

EC2 (Amazon Elastic Cloud): provides secure, resizable compute capacity in the cloud as Amazon EC2 instances. 

Highly flexible
Cost effective
Quick

Multitenancy: Sharing underlying hardware between virtual machines. The hypervisor managed by AWS is responsible for coordinating (and isolating) this multitenancy.

EC2 instances are configurable (what runs on them) and resizable (stats of the virtual machine, can be extended/virtually scaled)

Virtual Scaling - On demand making EC2 instances bigger or smaller.

You also control network access to EC2 instances(what requests make it through, if they are pub or private)

## How EC2 works
* Launch
* Connect
* Use
### Launch
First, you launch an instance. Begin by selecting a template with basic configurations for your instance. These configurations include the operating system, application server, or applications. You also select the instance type, which is the specific hardware configuration of your instance. 

As you are preparing to launch an instance, you specify security settings to control the network traffic that can flow into and out of your instance. Later in this course, we will explore Amazon EC2 security features in greater detail.

### Connect
Next, connect to the instance. You can connect to the instance in several ways. Your programs and applications have multiple different methods to connect directly to the instance and exchange data. Users can also connect to the instance by logging in and accessing the computer desktop.

### Use
After you have connected to the instance, you can begin using it. You can run commands to install software, add storage, copy and organize files, and more.


## EC2 Instance types