# Room 5: Operating System Security

## 1. Overview

This room introduced the fundamentals of Operating System Security, common security weaknesses, and how attackers may exploit them to gain unauthorized access to a system.

It covered the relationship between hardware, software, and operating systems, the CIA Triad, authentication, file permissions, and malicious programs.

The practical lab demonstrated how weak passwords and account privileges can create security risks in a Linux environment.

## 2. Introduction to Operating System Security

### 2.1 Hardware and Software

**Hardware** refers to the physical components of a computer system.

Examples:
- Motherboard
- CPU
- RAM
- Storage devices
- Keyboard and mouse

**Software** refers to programs and instructions that run on computer hardware.

Examples:
- Operating systems
- Web browsers
- Email applications
- Office applications

### 2.2 Relationship Between Hardware, Operating Systems, and Software

A computer system consists of different layers:

- **Hardware:** Provides the physical resources.
- **Operating System:** Manages hardware resources and provides an environment for applications.
- **Applications:** Allow users to perform specific tasks.

The operating system acts as an important layer between applications and hardware.

### 2.3 Why Operating System Security Matters

Computers and smartphones store large amounts of private and confidential information.

**Examples of information stored on smartphones:**
- Private conversations with family and friends.
- Personal photographs.
- Personal and work emails.
- Passwords saved in browsers or notes.
- E-banking applications and related information.

**Examples of information stored on computers:**
- Confidential university or workplace documents.
- Personal files, including copies of identification documents.
- Email applications such as Microsoft Outlook and Mozilla Thunderbird.
- Saved passwords in browsers and applications.
- Personal photographs and other files.

Protecting operating systems is important because unauthorized access can expose sensitive information and compromise personal or organizational resources.

### 2.4 CIA Triad

The CIA Triad represents three fundamental principles of information security.

| Principle       | Meaning                                                                        |
|-----------------|--------------------------------------------------------------------------------|
| Confidentiality | Ensures information is accessible only to authorized users                     |
| Integrity       | Ensures information remains accurate and is not modified without authorization |
| Availability    | Ensures information and systems are accessible when needed                     |

These three principles form an important foundation of cybersecurity.

## 3. Common Examples of Operating System Security Weaknesses

This room focused on three common weaknesses that malicious users may target.

### 3.1 Authentication and Weak Passwords

**Authentication** is the process of verifying the identity of a user before granting access to a system.

Common authentication factors include:

| Factor             | Description                              | Example                           |
|--------------------|------------------------------------------|-----------------------------------|
| Something You Know | Information known by the user            | Password or PIN                   |
| Something You Have | An item possessed by the user            | Security token                    |
| Something You Are  | A physical or behavioural characteristic | Fingerprint or facial recognition |

The room introduced the top 20 most commonly used passwords published by the National Cyber Security Centre (NCSC).

**Why common passwords are insecure:**

- Attackers can try commonly used passwords.
- Weak passwords are easier to guess.
- Reusing passwords across accounts increases the impact of a compromised password.

Strong, unique passwords help reduce these risks.

### 3.2 Weak File Permissions

File permissions determine who can access, read, modify, or execute files and directories.

**Principle of Least Privilege:**

Users and applications should receive only the permissions necessary to perform their intended tasks.

Weak file permissions can allow unauthorized users to:

- Read sensitive information.
- Modify important files.
- Execute files without proper authorization.
- Gain access to resources beyond their intended privileges.

### 3.3 Access to Malicious Programs

Malicious programs are software designed to perform harmful or unauthorized activities.

Two examples covered in this room:

**Trojan Horse**
- Malicious software disguised as legitimate or harmless software.
- Tricks users into executing it.
- Can provide attackers with unauthorized access or perform other harmful activities.

**Ransomware**
- A type of malware that encrypts or otherwise makes files inaccessible.
- Attackers demand payment to restore access or provide a decryption key.

## 4. Practical Example – Operating System Security

### 4.1 Lab Environment

The practical activity involved two machines:

- **Attack Box:** Used to perform the investigation and access attempts.
- **Lab Machine:** The target Linux system.

The scenario demonstrated how an attacker may attempt to gain access to a remote system using discovered usernames and weak passwords.

The investigation focused on:

1. Obtaining a username.
2. Attempting to guess the associated password.
3. Accessing the target system.
4. Exploring user accounts and available information.
5. Investigating access to another account.
6. Exploring the consequences of weak authentication and privileges.

### 4.2 Connecting to the Linux Machine Using SSH

A username and password were provided through a sticky-note clue in the scenario.

Used SSH to connect to the target machine:

```bash
ssh sammie@MACHINE_IP
```

**Explanation:**
- `ssh`: Secure Shell command used to connect to a remote machine.
- `sammie`: Username used for authentication.
- `MACHINE_IP`: IP address of the target machine.

### 4.3 Exploring the System

After connecting, several commands were executed to investigate the system.

```bash
whoami
ls
cat <filename>
ls /home
history
```

| Command    | Purpose                                     |
|------------|---------------------------------------------|
| `whoami`   | Identifies the currently logged-in user     |
| `ls`       | Lists files and directories                 |
| `cat`      | Displays file contents                      |
| `ls /home` | Lists home directories of users             |
| `history`  | Displays previously executed shell commands |

These commands helped explore the accessible files, user directories, and command history.

### 4.4 Switching User Accounts

Used the following command to switch to another user:

```bash
su - johnny
```

**Explanation:**
- `su`: Allows switching to another user account.
- `-`: Starts a login shell and loads the target user's login environment.
- `johnny`: Target username.

### 4.5 Investigating Another User Account

The practical investigation continued by attempting SSH access to Johnny's machine/account.

The password was guessed using information from the room's list of the seven most commonly used passwords.

This demonstrated how weak and commonly used passwords can expose user accounts to unauthorized access.

### 4.6 Completing the Investigation

After gaining further access, additional information was discovered during the investigation.

Eventually, the room's flag was found and the practical task was completed.

## 5. Key Takeaways

- Hardware, software, and operating systems work together to form a computer system.
- Operating system security helps protect sensitive information and system resources.
- The CIA Triad consists of Confidentiality, Integrity, and Availability.
- Authentication verifies the identity of users.
- Authentication can use something you know, something you have, or something you are.
- Weak passwords can expose accounts to unauthorized access.
- The Principle of Least Privilege helps restrict unnecessary access.
- Weak file permissions can expose sensitive files and system resources.
- Trojan Horses and ransomware are examples of malicious programs.
- SSH provides a method for securely accessing remote Linux systems.
- Linux commands such as `whoami`, `ls`, `cat`, `history`, and `su` are useful during system investigation.

## 6. Skills Developed

- Understanding operating system security fundamentals.
- Understanding the CIA Triad.
- Identifying common authentication weaknesses.
- Understanding Linux file permissions and least privilege.
- Recognizing common malware types.
- Connecting to remote Linux systems using SSH.
- Exploring Linux users, files, and command history.
- Understanding how weak passwords can lead to unauthorized access.

## 7. Conclusion

This room demonstrated why operating system security is essential for protecting users, applications, and system resources.

The practical SSH investigation connected theoretical security weaknesses with real-world attack techniques, particularly weak password exploitation and unauthorized account access.

These concepts provide a foundation for future learning in Linux security, system enumeration, authentication attacks, and penetration testing.

**Room Status:** Completed

**Learning Platform:** TryHackMe – Pre Security

**Module:** 3 – Operating Systems Basics
