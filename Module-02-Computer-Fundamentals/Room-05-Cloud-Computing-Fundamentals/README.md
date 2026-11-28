# Room 5: Cloud Computing Fundamentals

## Room Information

- **Platform:** TryHackMe
- **Learning Path:** Pre Security
- **Module:** Computer Fundamentals
- **Room:** Cloud Computing Fundamentals
- **Status:** Completed

## 1. Room Overview

This room introduced the fundamentals of cloud computing, its evolution, benefits, deployment models and service models.

I learned how organizations use cloud infrastructure to host applications, store data and manage computing resources without maintaining all the physical hardware themselves.

The room also included a practical web-based lab where I deployed cloud instances, selected instance types, managed running and stopped instances, and observed how these actions affected the total billing cost.

## 2. Cloud Computing Overview

### What is Cloud Computing?

Cloud computing is the delivery of computing resources such as servers, storage, databases and networking over the internet.

Instead of purchasing and maintaining physical hardware, organizations can rent computing resources from cloud service providers according to their requirements.

### Evolution of Cloud Computing

Cloud computing evolved from traditional physical server infrastructure into modern virtualized and cloud-based systems.

The general progression is:

1. Physical Servers
2. Virtualization
3. Cloud Computing
4. Modern Cloud Services

### Benefits of Cloud Computing

- **Cost Efficiency:** Reduces the need to purchase and maintain physical hardware.
- **Scalability:** Resources can be increased or decreased according to demand.
- **Flexibility:** Services can be accessed and managed remotely.
- **Availability:** Cloud services can provide reliable access to applications and data.
- **Resource Management:** Organizations can allocate resources according to their requirements.

## 3. Cloud Deployment Models

| Model         | Description                                                                                  |
|---------------|----------------------------------------------------------------------------------------------|
| Public Cloud  | Cloud infrastructure provided by a third-party provider and shared among multiple customers. |
| Private Cloud | Cloud infrastructure dedicated to a single organization.                                     |
| Hybrid Cloud  | Combines public and private cloud environments.                                              |

## 4. Cloud Service Models

There are three major cloud service models:

| Model | Full Form                   | Description                                                                       |
|-------|-----------------------------|-----------------------------------------------------------------------------------|
| IaaS  | Infrastructure as a Service | Provides virtualized computing resources such as servers, storage and networking. |
| PaaS  | Platform as a Service       | Provides a platform for developing, running and managing applications.            |
| SaaS  | Software as a Service       | Provides ready-to-use software applications over the internet.                    |

### Examples

- **IaaS:** AWS EC2
- **PaaS:** Google App Engine
- **SaaS:** Microsoft 365

## 5. Major Cloud Service Providers

I explored some of the major cloud computing vendors and their specializations.

| Cloud Provider              | Key Focus                                                         |
|-----------------------------|-------------------------------------------------------------------|
| Amazon Web Services (AWS)   | A leading cloud provider offering a wide range of cloud services. |
| Microsoft Azure             | Strong in enterprise environments and hybrid cloud solutions.     |
| Google Cloud Platform (GCP) | Known for data analytics, AI and machine learning services.       |
| Alibaba Cloud               | A major cloud provider with a strong presence in Asia.            |
| IBM Cloud                   | Focuses on hybrid cloud and enterprise AI solutions.              |
| Oracle Cloud                | Focuses on enterprise applications and database services.         |

## 6. How Companies Use Cloud Computing

I learned how companies such as Netflix, Spotify and Instagram use cloud computing to support their services.

Cloud infrastructure helps companies manage:

- Application hosting
- Data storage
- User requests
- Computing resources
- Scalability during high traffic

One important takeaway was:

**Companies can focus on improving their products instead of managing hardware.**

Rather than maintaining all their own physical infrastructure, they can use cloud providers to manage the required computing resources.

## 7. Cloud Instance Deployment

### Basic Cloud Terminology

**AWS EC2 (Elastic Compute Cloud):**

EC2 is an AWS service that provides virtual servers, known as instances, for running applications and workloads.

**Instance Type:**

An instance type determines the virtual machine's allocated resources, such as CPU, memory and networking capabilities.

Examples include:

- t2
- t3
- m5

Generally, larger instance types provide more computing resources and cost more, while smaller instances provide fewer resources at a lower cost.

Actual performance and pricing depend on the specific instance configuration and region.

## 8. Practical Exercise: Deploying Cloud Instances

### Lab Environment

I used a simulated AWS-like cloud management platform provided by TryHackMe.

The objective was to deploy a cybersecurity application using the IaaS model because the application required control over its operating system and computing environment.

### Steps Performed

**1. Selecting a Region**

I selected the required cloud region before deploying the instances.

**2. Inspecting Existing Instances**

I observed that two virtual machine instances were already running in the cloud environment.

**3. Creating an Application Instance**

I created a third instance for application deployment with the following configuration:

| Configuration | Value                 |
|---------------|-----------------------|
| Instance Name | application-interface |
| Instance Type | t3.micro              |
| Status        | Running               |

**4. Creating Study Machines**

I created two additional instances for study purposes.

| Instance Name   | Instance Type |
|-----------------|---------------|
| study-machine 1 | m5.large      |
| study-machine 2 | m5.large      |

**5. Observing Cloud Billing**

I inspected the total billing amount after creating the instances.

I then stopped both study machines while keeping the application instance running and observed the changes in the billing section.

**6. Testing Different Scenarios**

I performed different instance management scenarios by starting, stopping and adding virtual machines.

After each operation, I checked the total billing amount to understand how cloud resource usage affects costs.

**7. Completing the Lab**

I answered the required questions using the information from the cloud management interface and successfully completed the room.

## 9. Key Takeaways

- Understood the fundamentals and evolution of cloud computing.
- Learned the benefits and characteristics of cloud services.
- Differentiated between public, private and hybrid cloud models.
- Understood IaaS, PaaS and SaaS service models.
- Explored major cloud service providers.
- Learned how companies use cloud infrastructure to host applications and services.
- Understood AWS EC2 and basic instance terminology.
- Learned how instance types determine available computing resources.
- Practised deploying and managing cloud instances.
- Observed how starting and stopping instances affects cloud billing.

## 10. Skills Developed

- Cloud Computing Fundamentals
- Cloud Deployment Models
- Cloud Service Models
- Cloud Infrastructure Management
- Virtual Machine Deployment
- Instance Management
- Cloud Resource Allocation
- Basic Cloud Cost Management

## 11. Conclusion

This room provided a basic understanding of cloud computing and its importance in modern IT infrastructure.

Through the interactive lab, I gained practical exposure to deploying cloud instances, selecting instance types, managing virtual machines and observing billing changes.

It helped me understand how organizations can use cloud infrastructure to reduce hardware management responsibilities, scale their applications and focus more on improving their products and services.

**Room Status: Completed**
