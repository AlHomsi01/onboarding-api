# Cloud Fundamentals Notes

## 1. Public, Private and Hybrid Cloud

### Public Cloud

A public cloud is a cloud environment owned, operated, and maintained by a third-party cloud provider, such as Microsoft Azure.

Organizations can use computing resources such as servers, databases, storage, and networking without purchasing and maintaining their own physical infrastructure.

Examples of public cloud providers include:

- Microsoft Azure
- Amazon Web Services
- Google Cloud

Main advantages:

- No need to purchase physical servers
- Resources can be created quickly
- Organizations usually pay for what they use
- Resources can be scaled when demand changes

Main limitation:

- The customer does not have complete control over the physical infrastructure

The Onboarding API will later use the public cloud when it is deployed to Microsoft Azure.

### Private Cloud

A private cloud is a cloud environment used by a single organization.

The infrastructure can be located in the organization's own data center or managed by an external provider.

Main advantages:

- More control over the infrastructure
- Can be customized for the organization's needs
- Suitable for organizations with strict security or regulatory requirements

Main disadvantages:

- More expensive than public cloud
- Requires more maintenance
- Often requires internal IT expertise

If the Onboarding API were hosted on company-owned infrastructure and used only by that organization, it could be part of a private cloud.

### Hybrid Cloud

A hybrid cloud combines a public cloud with a private cloud or on-premises infrastructure.

An organization can keep sensitive data and systems in its private environment while using public cloud services for other workloads.

Example:

- Sensitive employee information can remain in a private environment.
- The Onboarding API can run in Microsoft Azure.
- The two environments can communicate securely.

Main advantages:

- Combines control with flexibility
- Sensitive systems can remain private
- Public cloud resources can be used when additional capacity is needed

Main disadvantages:

- More complex to configure and manage
- Requires secure communication between the environments

## 2. IaaS, PaaS and SaaS

### IaaS – Infrastructure as a Service

IaaS provides basic cloud infrastructure such as virtual machines, storage, and networking.

The cloud provider manages:

- Physical servers
- Data center
- Physical networking
- Storage hardware
- Virtualization

The customer manages:

- Operating system
- Operating system updates
- Installed software
- Applications
- Application data
- Security configuration inside the virtual machine

Example:

- Azure Virtual Machines

Main advantage:

- Provides a high level of control without purchasing physical hardware

Main disadvantage:

- The customer must manage and maintain more technical components

### PaaS – Platform as a Service

PaaS provides a managed platform where developers can build, run, and deploy applications without managing the operating system or physical infrastructure.

The cloud provider manages:

- Physical infrastructure
- Networking
- Virtualization
- Operating system
- Runtime environment
- Platform maintenance

The customer manages:

- Application code
- Application configuration
- Application data

Examples:

- Azure App Service
- Azure Container Apps
- Azure SQL Database

Main advantage:

- Developers can focus on the application instead of server maintenance

Main disadvantage:

- The customer has less control over the underlying infrastructure

The Onboarding API will later use PaaS when it is deployed to Azure Container Apps.

### SaaS – Software as a Service

SaaS is a complete application provided over the internet.

The provider manages the infrastructure, platform, application, updates, and maintenance.

The customer mainly:

- Uses the application
- Configures application settings
- Manages users and application data

Examples:

- Microsoft 365
- Gmail
- Jira Cloud
- GitHub

Main advantage:

- The application can be used without installing or maintaining infrastructure

Main disadvantage:

- The customer has limited control over the application and infrastructure

### IaaS, PaaS and SaaS Comparison

| Service Model | Provider Manages | Customer Manages | Example |
|---|---|---|---|
| IaaS | Physical infrastructure and virtualization | Operating system, applications and data | Azure Virtual Machines |
| PaaS | Infrastructure, operating system and platform | Application code, configuration and data | Azure Container Apps |
| SaaS | Complete application and infrastructure | Users, settings and application data | Microsoft 365 |

A simple way to remember the difference:

- IaaS: Rent infrastructure
- PaaS: Rent a development platform
- SaaS: Use a complete application

## 3. Scalability

Scalability is the ability of a system to increase or decrease its resources when demand changes.

For example, if many users access an application at the same time, the system may need more computing resources.

### Vertical Scaling

Vertical scaling means changing the capacity of one existing server.

Scaling up:

- Add more CPU
- Add more memory
- Use a more powerful server

Scaling down:

- Reduce CPU
- Reduce memory
- Use a smaller server

Example:

A virtual machine is upgraded from 2 GB of memory to 8 GB of memory.

### Horizontal Scaling

Horizontal scaling means changing the number of servers or application instances.

Scaling out:

- Add more servers or instances

Scaling in:

- Remove servers or instances

Example:

The Onboarding API increases from one container instance to three container instances when traffic increases.

### Elasticity

Elasticity means that resources can automatically increase or decrease according to current demand.

Example:

Azure Container Apps can automatically add more application instances when the number of requests increases and remove them when demand decreases.

Main benefits of scalability:

- Better application performance
- Ability to handle more users
- Reduced risk of system overload
- Lower cost when unused resources are removed

## 4. High Availability

High availability means designing a system so that it continues to operate even when a component fails.

A highly available system should avoid having one single component that can stop the entire application.

High availability can be improved by using:

- Multiple application instances
- Multiple servers
- Load balancing
- Redundant storage
- Multiple availability zones
- Health checks
- Automatic recovery

Example:

If the Onboarding API runs on three instances and one instance fails, the other two instances can continue handling requests.

### Availability Zone

An availability zone is a separate physical location inside an Azure region.

Different availability zones have independent:

- Power
- Cooling
- Networking

Using several availability zones reduces the risk that one physical failure stops the complete system.

Main benefits of high availability:

- Less downtime
- Better reliability
- Continued service during failures
- Better user experience

High availability does not mean that a system can never fail. It means that the system is designed to reduce downtime and recover from failures.

## 5. Consumption-Based Pricing

Consumption-based pricing means that customers pay for the cloud resources they use.

Instead of purchasing physical servers in advance, an organization can use cloud resources when they are needed.

Examples of resources that may create costs:

- Running time for virtual machines
- Number of application instances
- Database usage
- Storage capacity
- Network traffic
- Number of requests

Main advantages:

- No large hardware investment is required
- Resources can be increased when needed
- Resources can be reduced when demand decreases
- Organizations can avoid paying for unnecessary capacity

Main risks:

- Costs can increase if resources are not monitored
- Unused resources may continue creating costs
- Incorrect scaling settings can become expensive

Cloud costs can be controlled by:

- Budgets
- Cost alerts
- Tags
- Monitoring
- Removing unused resources
- Stopping resources that are not needed
- Selecting appropriate resource sizes

Example:

If the Onboarding API uses more container instances during high traffic, the cost may increase. When traffic decreases, the number of instances can decrease and reduce the cost.

## Flashcards

### Flashcard 1

**Question:** What is public cloud?

**Answer:** A cloud environment owned and managed by a third-party provider and offered to multiple customers.

### Flashcard 2

**Question:** Does public cloud mean that customer data is publicly available?

**Answer:** No. Customer resources and data are protected and separated.

### Flashcard 3

**Question:** What is private cloud?

**Answer:** A cloud environment dedicated to one organization.

### Flashcard 4

**Question:** What is hybrid cloud?

**Answer:** A combination of public cloud and private cloud or on-premises infrastructure.

### Flashcard 5

**Question:** What does IaaS mean?

**Answer:** Infrastructure as a Service.

### Flashcard 6

**Question:** Who manages the operating system in IaaS?

**Answer:** The customer.

### Flashcard 7

**Question:** Give one example of IaaS.

**Answer:** Azure Virtual Machines.

### Flashcard 8

**Question:** What does PaaS mean?

**Answer:** Platform as a Service.

### Flashcard 9

**Question:** Who manages the operating system in PaaS?

**Answer:** The cloud provider.

### Flashcard 10

**Question:** What does the customer mainly manage in PaaS?

**Answer:** Application code, configuration, and data.

### Flashcard 11

**Question:** Give one example of PaaS.

**Answer:** Azure Container Apps.

### Flashcard 12

**Question:** What does SaaS mean?

**Answer:** Software as a Service.

### Flashcard 13

**Question:** Give one example of SaaS.

**Answer:** Microsoft 365, Gmail, Jira Cloud, or GitHub.

### Flashcard 14

**Question:** What is scalability?

**Answer:** The ability to increase or decrease resources when demand changes.

### Flashcard 15

**Question:** What is vertical scaling?

**Answer:** Increasing or decreasing the capacity of one server.

### Flashcard 16

**Question:** What is horizontal scaling?

**Answer:** Increasing or decreasing the number of servers or application instances.

### Flashcard 17

**Question:** What is elasticity?

**Answer:** Automatically adjusting resources according to current demand.

### Flashcard 18

**Question:** What is high availability?

**Answer:** Designing a system to continue operating when a component fails.

### Flashcard 19

**Question:** Why are multiple application instances useful?

**Answer:** Other instances can continue handling requests if one instance fails.

### Flashcard 20

**Question:** What is consumption-based pricing?

**Answer:** Paying for the cloud resources that are actually used.