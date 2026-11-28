# Module 2: Computer Fundamentals

## Learning Information

- **Platform:** TryHackMe
- **Learning Path:** Pre Security
- **Module:** Computer Fundamentals
- **Total Rooms:** 5
- **Rooms Completed:** 5/5
- **Status:** Completed

---

## 1. Module Overview

This module introduced the fundamental concepts of computer systems, their hardware components, different types of computers, client-server communication, virtualization and cloud computing.

Throughout the module, I explored how computers work, how different computing devices are designed for specific purposes, how clients communicate with servers, and how modern IT infrastructure uses virtualization and cloud technologies.

The module included interactive web-based labs where I performed practical activities such as assembling a computer, inspecting HTTP requests, managing virtual machines and deploying cloud instances.

This module helped me establish a foundation for understanding modern computing infrastructure and its relevance to cybersecurity.

---

## 2. Rooms Completed

| No. | Room Name                    | Status    |
|-----|------------------------------|-----------|
| 1   | Inside a Computer System     | Completed |
| 2   | Computer Types               | Completed |
| 3   | Client-Server Basics         | Completed |
| 4   | Virtualization Basics        | Completed |
| 5   | Cloud Computing Fundamentals | Completed |

---

## 3. Important Concepts Learned

### Room 1: Inside a Computer System

**Computer Hardware Fundamentals**

Learned about the essential hardware components of a computer system and their functions.

Important components:

- CPU (Central Processing Unit)
- GPU (Graphics Processing Unit)
- RAM (Random Access Memory)
- SSD (Solid State Drive)
- HDD (Hard Disk Drive)
- PSU (Power Supply Unit)
- Laptop Charger
- USB Dongle
- NIC (Network Interface Card)

**Practical Learning:**

- Identified different computer hardware components.
- Assembled a disassembled computer system.
- Booted the computer successfully.
- Answered hardware-related questions.
- Retrieved the required flag and reported findings to a senior analyst.

### Room 2: Computer Types

**Different Types of Computing Devices**

Learned that computers exist in different forms depending on their purpose and requirements.

Computer types explored:

- Desktop Computers
- Laptops
- Workstations
- Smartphones
- Tablets
- Servers
- IoT Devices
- Embedded Computers

**Important Concepts:**

- Differences between IoT and embedded computers.
- Desktop vs laptop hardware and performance.
- Server hardware and its physical appearance.
- Power redundancy in server environments.
- Selecting appropriate computing devices for different workloads.

**Key Understanding:**

Different computers are designed to satisfy different requirements such as performance, portability, power consumption, cost and reliability.

### Room 3: Client-Server Basics

**Client-Server Architecture and HTTP Communication**

Learned how clients and servers communicate over a network.

Important concepts:

- Client
- Server
- Request
- Response
- Protocol
- Port
- DNS (Domain Name System)

**HTTP Methods Explored:**

| Method  | Purpose                                  |
|---------|------------------------------------------|
| GET     | Retrieve information                     |
| POST    | Submit data                              |
| PUT     | Create or replace a resource             |
| DELETE  | Delete a resource                        |
| PATCH   | Partially modify a resource              |
| HEAD    | Retrieve response headers                |
| OPTIONS | Discover supported communication options |
| CONNECT | Establish a tunnel                       |
| TRACE   | Perform diagnostic loop-back             |

**HTTP Communication:**

Learned about the structure of HTTP requests and responses, including:

- Request methods
- Request headers
- Request body
- Response status codes
- Response headers
- Response body

**Practical Learning:**

Used browser Developer Tools to inspect GET requests through the Network tab.

Inspected request information such as:

- Scheme
- Host
- Filename
- Address
- HTTP Status Code

Also explored response headers and response bodies and observed a `200 OK` response.

### Room 4: Virtualization Basics

**Virtualization and Virtual Machine Management**

Learned how virtualization allows multiple virtual machines to operate on a single physical machine.

**Problems with Traditional Infrastructure:**

- High hardware and maintenance costs.
- Low resource utilization.
- Slow server deployment.
- Difficult scalability.

**Important Concepts:**

- Virtualization
- Hypervisors
- Type 1 Hypervisor
- Type 2 Hypervisor
- Virtual Machines
- Containers

**Examples of Hypervisors:**

- VMware ESXi
- Microsoft Hyper-V
- Oracle VirtualBox
- VMware Workstation

**Practical Learning:**

Used an interactive virtualization management platform to:

- Inspect virtual machine configurations.
- Check memory, disk capacity, IP address and uptime.
- Restart an error-state Mail Server VM.
- Create a new virtual machine.
- Allocate CPU cores, RAM and disk storage.
- Analyse hardware resource utilization across different machines.

### Room 5: Cloud Computing Fundamentals

**Cloud Computing and Cloud Infrastructure**

Learned how organizations use cloud infrastructure instead of managing all physical hardware themselves.

**Important Concepts:**

- Cloud Computing
- Evolution of Cloud Computing
- Cloud Benefits and Characteristics
- Public Cloud
- Private Cloud
- Hybrid Cloud

**Cloud Service Models:**

| Model| Full Form                   | Purpose                                                         |
|------|-----------------------------|-----------------------------------------------------------------|
| IaaS | Infrastructure as a Service | Provides virtualized infrastructure.                            |
| PaaS | Platform as a Service       | Provides a platform for application development and deployment. |
| SaaS | Software as a Service       | Provides ready-to-use software applications.                    |

**Major Cloud Providers Explored:**

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)
- Alibaba Cloud
- IBM Cloud
- Oracle Cloud

**Cloud Terminology:**

- AWS EC2
- Cloud Instances
- Instance Types
- Cloud Regions
- Resource Allocation
- Cloud Billing

**Practical Learning:**

Used a simulated cloud management platform to:

- Select a cloud region.
- Inspect existing instances.
- Deploy an application instance.
- Create additional study machines.
- Select instance types such as `t3.micro` and `m5.large`.
- Start and stop virtual machines.
- Observe how instance management affects cloud billing.

---

## 4. Overall Practical Experience

Throughout this module, I performed the following practical activities:

1. Assembled and booted a computer system.
2. Identified different hardware components and understood their functions.
3. Explored different types of computers and their real-world applications.
4. Compared desktop and laptop hardware configurations.
5. Inspected HTTP GET requests using browser Developer Tools.
6. Examined HTTP response headers and response bodies.
7. Managed virtual machines through a simulated virtualization platform.
8. Created and restarted virtual machines.
9. Analysed virtual machine resource utilization.
10. Deployed and managed cloud instances.
11. Observed cloud resource allocation and billing changes.
12. Completed the required room challenges and retrieved the flags.

---

## 5. Overall Skills Developed

| Area                      | Skills and Knowledge                                    |
|---------------------------|---------------------------------------------------------|
| Computer Hardware         | Hardware identification and basic computer assembly     |
| Computer Architecture     | Understanding different computing devices               |
| Networking                | Client-server communication, DNS, ports and protocols   |
| Web Fundamentals          | HTTP methods, requests, responses and headers           |
| Virtualization            | Hypervisors, VMs and containers                         |
| System Administration     | VM creation, resource allocation and management         |
| Cloud Computing           | Cloud deployment models, service models and instances   |
| Infrastructure Management | Resource utilization and basic cost management          |
| Technical Reporting       | Documenting practical activities and reporting findings |

---

## 6. How This Module Supports Cybersecurity

The concepts learned in this module provide a foundation for several cybersecurity domains.

**1. Digital Forensics**

Understanding computer hardware and storage devices helps when studying digital evidence acquisition and computer investigations.

**2. Network Security**

Understanding DNS, ports, protocols and client-server communication helps when analysing network traffic and identifying suspicious communication.

**3. Web Application Security**

Understanding HTTP requests, responses, methods and headers prepares me for learning Burp Suite and web application vulnerabilities.

**4. System Security**

Understanding virtualization and virtual machines helps in building isolated cybersecurity lab environments for safe testing.

**5. Cloud Security**

Understanding cloud infrastructure, instances and resource allocation provides a foundation for studying cloud security and cloud-based attacks.

---

## 7. What I Should Learn Next

After completing Computer Fundamentals, the next learning objectives are:

- Strengthen Linux and Windows operating system knowledge.
- Improve Python programming and basic scripting.
- Understand HTTP, HTML, JavaScript and SQL in greater depth.
- Learn networking tools and traffic analysis.
- Practise web application testing.
- Understand common cybersecurity attacks and vulnerabilities.

These concepts will help prepare for the TryHackMe Cyber Security 101 and Jr Penetration Tester learning paths.

---

## 8. Final Learning Outcome

Completing this module helped me understand the fundamentals of modern computing systems, from physical computer hardware to virtualized and cloud-based infrastructure.

I gained practical exposure to computer assembly, HTTP request inspection, virtual machine management and cloud instance deployment.

Most importantly, I developed a clearer understanding of how different computing components and technologies work together to support modern IT environments.

This knowledge provides an important foundation for progressing towards network security, web application security, system security and penetration testing.

**Module Status: Completed (5/5 Rooms)**

---

## 9. Learning Resources

- [TryHackMe – Pre Security](https://tryhackme.com/path/outline/presecurity)
- [TryHackMe – Learning Paths](https://tryhackme.com/paths)

**Author:** Dhruv Sudani  
**Platform:** TryHackMe  
**Module:** Computer Fundamentals
