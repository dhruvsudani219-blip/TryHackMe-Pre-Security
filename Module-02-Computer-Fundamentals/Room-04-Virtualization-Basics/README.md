# Room 4: Virtualization Basics

## Room Information

- **Platform:** TryHackMe
- **Learning Path:** Pre Security
- **Module:** Computer Fundamentals
- **Room:** Virtualization Basics
- **Status:** Completed

## 1. Room Overview

This room introduced the fundamentals of virtualization and explained how multiple virtual machines can operate on a single physical server.

I learned why traditional physical server infrastructure was expensive and inefficient, how hypervisors work, and the basic differences between virtual machines and containers.

The room also included an interactive web-based lab where I managed virtual machines, checked their resource usage, restarted an inactive machine and created a new virtual machine.

## 2. Virtualization Overview

### Traditional IT Infrastructure

Earlier, a common IT practice was:

**One Physical Server = One Application**

This meant organizations often needed separate physical servers to run different applications.

### Problems with Traditional Infrastructure

1. **High Cost:** Purchasing multiple physical servers, electricity, cooling, maintenance and data center space was expensive.
2. **Low Utilization:** Many servers used only 5–20% of their available resources, leaving most of their capacity unused.
3. **Slow Deployment:** Setting up new physical servers could take days or weeks.
4. **Difficult Scalability:** Increasing server capacity often required purchasing additional physical hardware.

### What is Virtualization?

Virtualization is a technology that allows multiple virtual machines or computing environments to run on a single physical machine by sharing its hardware resources.

It improves resource utilization, reduces infrastructure costs and makes deployment easier.

## 3. Virtualization Components

### A. Hypervisor

A hypervisor is software or firmware that creates and manages virtual machines by allocating physical hardware resources such as CPU, RAM and storage.

There are two main types:

| Type              | Description                                                                                |
|-------------------|--------------------------------------------------------------------------------------------|
| Type 1 Hypervisor | Runs directly on physical hardware without requiring a conventional host operating system. |
| Type 2 Hypervisor | Runs as an application on top of an existing host operating system.                        |

**Examples:**

- Type 1: VMware ESXi, Microsoft Hyper-V, Xen.
- Type 2: Oracle VirtualBox, VMware Workstation.

### B. Virtual Machines (VMs)

A Virtual Machine is a software-based computer that operates using virtualized hardware resources.

It can run its own operating system and applications independently of other VMs.

### C. Containers

Containers are lightweight environments that package applications and their required dependencies.

Unlike traditional virtual machines, containers share the host operating system's kernel, making them generally more lightweight.

## 4. Managing Virtual Machines

The room introduced a simulated virtualization management platform through an interactive web-based lab.

I was assigned a role at a virtualization company named AutoGalo, which provided hosting services and applications using virtualized infrastructure.

### Practical Tasks Performed

**1. Analysing Existing Virtual Machines**

I explored the management interface and examined information about different virtual machines, including:

- VM Name
- Memory
- Disk Capacity
- IP Address
- Uptime
- Physical Host
- Current Status

**2. Restarting an Error-State VM**

I identified a virtual machine named `Mail SERVER` that was showing an `ERROR` state.

I used the reload/restart option beside the machine to restart it.

**3. Creating a New Virtual Machine**

I used the `+ CREATE VMs` option and configured a new virtual machine by assigning:

- VM Name
- CPU Cores
- Memory (RAM)
- Disk Storage

**4. Analysing Hardware Resource Usage**

I examined three different virtual machines to understand their resource utilization:

- One machine had sufficient available capacity to run additional applications.
- Another machine was using nearly 100% of its allocated resources.
- The third machine was stopped and had unused allocated resources.

This helped me understand how administrators monitor virtual machine resources and identify available capacity.

**5. Completing the Lab**

I used the information available in the management interface to answer the required questions and successfully completed the room.

## 5. Key Takeaways

- Understood the purpose and benefits of virtualization.
- Learned why traditional physical server infrastructure was expensive and inefficient.
- Understood the basic role of a hypervisor.
- Differentiated between Type 1 and Type 2 hypervisors.
- Learned the basic differences between virtual machines and containers.
- Understood how CPU, RAM and disk resources are allocated to virtual machines.
- Practised creating and restarting virtual machines.
- Learned how to inspect VM status and resource utilization.

## 6. Skills Developed

- Virtualization Fundamentals
- Hypervisor Fundamentals
- Virtual Machine Management
- CPU and Memory Allocation
- Storage Management
- Resource Utilization Analysis
- Basic Virtual Infrastructure Administration

## 7. Conclusion

This room provided a practical introduction to virtualization and virtual machine management.

Through the interactive lab, I gained experience in inspecting virtual machines, analysing their resource utilization, restarting an error-state machine and creating a new VM.

It helped me understand how virtualization improves hardware utilization, reduces infrastructure costs and simplifies IT resource management.

**Room Status: Completed**
