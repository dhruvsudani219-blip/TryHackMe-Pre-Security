# Room 1: Operating Systems – Introduction

## 1. Overview

This room introduced the fundamentals of Operating Systems (OS), their responsibilities, security features, interfaces, and different types of operating systems.

It also provided practical experience using a Kali Linux lab machine to inspect system information, resource usage, and the file system.

## 2. Key Concepts Learned

### 2.1 What is an Operating System?

An Operating System (OS) is system software that acts as an interface between the user, applications, and computer hardware.

It manages hardware resources and provides an environment for applications to run.

**Basic relationship:**

User → Applications → Operating System → Hardware

### 2.2 System Privilege Layers

An operating system separates its execution environment into two main privilege layers:

- **Kernel Space:** The privileged area where the operating system kernel manages hardware and critical system operations.
- **User Space:** The area where regular applications and user processes execute with restricted privileges.

### 2.3 Main Duties of an Operating System

An OS performs several important responsibilities:

| Responsibility     | Purpose                                         |
|--------------------|-------------------------------------------------|
| Process Management | Manages running programs and processes          |
| Memory Management  | Allocates and manages system memory             |
| File Management    | Organizes and manages files and directories     |
| Device Management  | Controls and manages connected hardware devices |
| User Management    | Manages user accounts and access                |

### 2.4 Operating System Security

Operating systems use different security mechanisms to protect systems and resources:

- **Authentication:** Verifies the identity of a user.
- **Permissions:** Controls what users and applications can access or modify.
- **Isolation:** Separates processes and environments to prevent unauthorized interference.
- **System Protection:** Uses security mechanisms to protect the operating system and its resources.

### 2.5 Operating System Interfaces

Users interact with operating systems through two primary interfaces:

- **GUI (Graphical User Interface):** Allows users to interact through visual elements such as windows, icons, and menus.
- **CLI (Command-Line Interface):** Allows users to interact with the operating system by entering text commands.

### 2.6 Operating System Landscapes

Different environments require different types of operating systems.

| Environment     | Primary Use                                           |
|-----------------|-------------------------------------------------------|
| Desktop         | Everyday personal and professional computing          |
| Server          | Hosting services, applications, and network resources |
| Mobile Phone    | Operating smartphones and mobile applications         |
| Embedded        | Controlling devices designed for specific functions   |
| Virtual / Cloud | Running virtualized systems and cloud-based workloads |

### 2.7 Real-World Operating Systems

Some widely used operating systems include:

- **Windows:** Commonly used for personal and professional desktop computing.
- **macOS:** Apple's operating system for Mac computers.
- **Linux:** An open-source operating system widely used in servers, desktops, and cybersecurity environments.

### 2.8 Why Are There So Many Operating Systems?

Different devices and environments have different requirements.

For example, smartphones, laptops, desktops, and servers need different capabilities and optimizations.

Additionally, companies and communities focus on different priorities, including:

- Performance and speed
- Reliability and stability
- Openness and customization
- Ease of use
- Security

Therefore, multiple operating systems exist to address different needs.

## 3. Practical Tasks – Kali Linux Lab

The room provided a Kali Linux lab machine to investigate operating system information and system resources.

### 3.1 Inspecting System Information

- Opened **About this computer**.
- Accessed **System Monitor**.
- Inspected the available system information to answer the room's questions.

### 3.2 Investigating System Resources

Continued the investigation using the lab machine and inspected:

- Mounted file system
- File system type
- CPU usage
- Memory usage

Successfully located the room's flag and completed the investigation.

## 4. Key Takeaways

- An operating system acts as an interface between applications, users, and hardware.
- The OS manages processes, memory, files, devices, and users.
- Kernel Space and User Space operate at different privilege levels.
- Authentication, permissions, isolation, and system protection are important OS security mechanisms.
- GUI and CLI are two primary ways to interact with an operating system.
- Different devices and environments require different operating systems.
- System Monitor provides useful information about system resources and activity.

## 5. Skills Developed

- Understanding operating system fundamentals.
- Identifying major OS responsibilities and security mechanisms.
- Understanding GUI and CLI interfaces.
- Exploring a Kali Linux desktop environment.
- Inspecting system information, file systems, CPU usage, and memory usage.

## 6. Conclusion

This room established a foundation for understanding how operating systems work and manage computer resources.

The practical investigation using Kali Linux also provided initial exposure to examining system information and resource utilization.

**Room Status:** Completed

**Learning Platform:** TryHackMe – Pre Security

**Module:** 3 – Operating Systems Basics
