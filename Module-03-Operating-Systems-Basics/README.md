# Module 03 – Operating Systems Basics

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module Status:** Completed

## Overview

This module introduced the fundamentals of operating systems, their environments, command-line interfaces, and security concepts.

I explored both Windows and Linux environments, practised essential CLI commands, investigated system information, and learned how operating systems protect users, applications, and data.

## Rooms Completed

### 1. Operating Systems: Introduction

**Topics Covered:**
- What an Operating System (OS) is and why it is required
- Kernel space and user space
- OS responsibilities:
  - Process management
  - Memory management
  - File management
  - Device management
  - User management
- Operating system security:
  - Authentication
  - Permissions
  - Isolation
  - System protection
- GUI and CLI interfaces
- Different OS environments:
  - Desktop
  - Server
  - Mobile
  - Embedded
  - Virtual and cloud environments
- Windows, macOS, and Linux

**Practical Experience:**
- Explored the Kali Linux desktop environment.
- Inspected system information using About This Computer.
- Used System Monitor to observe CPU and memory usage.
- Investigated mounted filesystems and filesystem information.
- Completed the room's practical tasks and located the flag.

### 2. Windows Basics

**Topics Covered:**
- Introduction and history of Microsoft Windows
- Windows login and authentication
- User account types:
  - Guest
  - Standard
  - Administrator
- Windows desktop environment:
  - Desktop icons
  - Taskbar
  - Start Menu
  - Search
  - Task View
  - Notifications
- Built-in Windows applications:
  - File Explorer
  - Calculator
  - Paint
  - Notepad
- File Explorer and hierarchical file structure
- File paths and directory navigation
- Windows updates and application updates
- Software installation and uninstallation
- Microsoft Store and `.exe` / `.msi` installers
- Windows Settings and Control Panel
- Task Manager:
  - Processes
  - Performance
  - Users
  - Details
  - Services
- Windows Security:
  - Virus & Threat Protection
  - Firewall & Network Protection
  - App & Browser Control
  - Device Security
- Windows Defender Firewall profiles:
  - Domain
  - Private
  - Public

**Practical Experience:**
- Explored the Windows desktop and built-in tools.
- Navigated directories using File Explorer.
- Installed and uninstalled software.
- Investigated running processes and system performance using Task Manager.
- Performed a custom scan on a folder using Windows Security.
- Explored Windows Defender Firewall settings.
- Completed the room's practical tasks and located the flag.

### 3. Linux CLI Basics

**Topics Covered:**
- Introduction to the Linux terminal
- Navigating directories
- Listing files and directories
- Finding files using the `find` command
- Viewing file contents
- Identifying hidden files
- Investigating Linux system information
- Understanding mounted filesystems and disk usage

**Commands Practised:**

| Command                        | Purpose                                                        |
|--------------------------------|----------------------------------------------------------------|
| `pwd`                          | Display the current working directory                          |
| `ls`                           | List files and directories                                     |
| `ls -l`                        | Display detailed file information                              |
| `ls -al`                       | Display all files, including hidden files                      |
| `cd <dir>`                     | Change directory                                               |
| `cd ..`                        | Move to the parent directory                                   |
| `find <path> -name <filename>` | Search for a file by name                                      |
| `cat <filename>`               | Display file contents                                          |
| `whoami`                       | Display the current username                                   |
| `uname`                        | Display basic system information                               |
| `uname -a`                     | Display detailed kernel and system information                 |
| `df -h`                        | Display mounted filesystem disk usage in human-readable format |

**Additional Investigation:**
- Explored the `/etc` directory.
- Inspected operating system information using `os-release`.
- Identified Linux kernel and architecture information.
- Observed root filesystem, temporary filesystems, and shared memory.
- Completed a file-search challenge using `find` and `cat`.

### 4. Windows CLI Basics

**Topics Covered:**
- Introduction to Windows Command Prompt
- Directory navigation
- Listing files and directories
- Searching for files
- Viewing file contents
- Basic Windows system enumeration

**Commands Practised:**

| Command                 | Purpose                                                           |
|-------------------------|-------------------------------------------------------------------|
| `cd`                    | Display or change the current directory                           |
| `dir`                   | List files and directories                                        |
| `dir /a`                | Display files, including hidden and system items                  |
| `cd Documents`          | Navigate into the Documents directory                             |
| `cd ..`                 | Move to the parent directory                                      |
| `dir /s task_brief.txt` | Search for a file in the current directory and its subdirectories |
| `type task_brief.txt`   | Display the contents of a text file                               |
| `whoami`                | Display the current username                                      |
| `hostname`              | Display the computer name                                         |
| `systeminfo`            | Display detailed system information                               |
| `ipconfig`              | Display network configuration information                         |

**Practical Experience:**
- Navigated the Windows filesystem using Command Prompt.
- Located a file using recursive directory searching.
- Read file contents through the terminal.
- Enumerated user, hostname, operating system, and network information.
- Completed the room's practical tasks.

### 5. Operating System Security

**Topics Covered:**
- Relationship between hardware, software, and operating systems
- Importance of protecting personal and organizational data
- CIA Triad:
  - Confidentiality
  - Integrity
  - Availability
- Common operating system security weaknesses:
  - Weak authentication
  - Weak file permissions
  - Malicious programs
- Authentication factors:
  - Something you know
  - Something you have
  - Something you are
- Common passwords and password security
- Principle of Least Privilege
- Consequences of incorrect file permissions
- Malware concepts:
  - Trojan Horses
  - Ransomware

**Practical Experience:**
- Used the TryHackMe AttackBox and target machine.
- Connected to the authorized lab machine through SSH.
- Investigated user accounts, files, directories, and command history.
- Used commands such as `whoami`, `ls`, `cat`, `history`, and `su`.
- Explored user access and account permissions.
- Worked through the lab's password-security scenario.
- Completed the practical tasks and located the flag.

## Key Learning Outcomes

After completing this module, I gained practical familiarity with:

- Understanding operating system architecture and responsibilities.
- Differentiating kernel space and user space.
- Exploring Windows and Linux environments.
- Navigating filesystems using GUI and CLI interfaces.
- Using essential Linux and Windows terminal commands.
- Gathering basic system and network information.
- Monitoring system processes and resource usage.
- Understanding authentication, permissions, and least privilege.
- Recognizing common operating system security weaknesses.
- Understanding the CIA Triad and common malware threats.

## Tools and Environments

- TryHackMe
- Kali Linux
- Windows
- Linux Terminal
- Windows Command Prompt
- Windows Task Manager
- Windows Security
- System Monitor
- SSH

## Conclusion

Module 3 – Operating Systems Basics strengthened my understanding of Windows and Linux operating systems, filesystem navigation, command-line operations, system investigation, and fundamental OS security principles.

These concepts provide an important foundation for further learning in cybersecurity, particularly ethical hacking and penetration testing, where understanding operating systems and their underlying behaviour is essential.

**Status: Module Completed**

---

*Documented as part of my TryHackMe Pre Security learning journey.*
