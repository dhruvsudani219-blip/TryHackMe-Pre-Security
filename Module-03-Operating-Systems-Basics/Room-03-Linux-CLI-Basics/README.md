# Room 3: Linux CLI Basics

## 1. Overview

This room introduced the Linux Command-Line Interface (CLI) and basic terminal operations.

It focused on navigating the Linux file system, locating and reading files, identifying system information, and checking disk usage through essential Linux commands.

## 2. What is a Terminal?

A terminal is a text-based interface that allows users to interact with an operating system by entering commands.

## 3. Interacting with the Terminal

### 3.1 Where Am I?

The `pwd` command displays the current working directory.

```bash
pwd
```

### 3.2 What's Around Me?

The `ls` command lists files and directories.

```bash
ls
ls -l
ls -al
```

- `ls`: Lists files and directories.
- `ls -l`: Displays files in long format with additional details.
- `ls -al`: Displays all files, including hidden files, in long format.

**Important:** Hidden files in Linux usually start with a dot (`.`). They are hidden by default, but this does not make them secret or secure.

### 3.3 Moving Around Directories

The `cd` command is used to change the current working directory.

```bash
cd <directory>
cd Documents
cd ..
```

- `cd <directory>`: Moves into the specified directory.
- `cd Documents`: Opens the Documents directory.
- `cd ..`: Moves one level up to the parent directory.

### 3.4 Finding Files

The `find` command searches for files and directories from a specified starting location.

**Syntax:**

```bash
find <starting_point> -name <filename>
```

**Practical example:**

```bash
find ~ -name mission_brief.txt
```

This searches for `mission_brief.txt` inside the home directory.

After obtaining the file's full path:

1. Navigated to the directory using `cd`.
2. Listed its contents using `ls`.

### 3.5 Reading Files

The `cat` command displays the contents of a file in the terminal.

```bash
cat mission_brief.txt
```

## 4. Investigating the System

### 4.1 Identifying the Current User

The `whoami` command displays the username of the currently logged-in user.

```bash
whoami
```

### 4.2 Checking System Information

The `uname` command displays basic information about the operating system and kernel.

```bash
uname
uname -a
```

**Understanding the `uname -a` output:**

| Information    | Meaning                                               |
|----------------|-------------------------------------------------------|
| Linux          | The system is running the Linux kernel                |
| tryhackme      | The hostname (computer name)                          |
| Kernel version | The installed kernel version                          |
| x86_64         | The hardware platform, indicating 64-bit architecture |
| GNU/Linux      | Linux kernel combined with GNU tools                  |

### 4.3 Checking Disk and Storage Information

The `df -h` command displays disk space usage in a human-readable format.

```bash
df -h
```

**Understanding the output:**

- `/dev/root`: The main disk filesystem, showing its total, used, and available storage.
- `tmpfs`: Temporary filesystems that use memory (RAM) rather than ordinary disk storage.
- `/dev/shm`: A shared memory area.
- `/run/user/114`: Temporary runtime storage associated with another system user.

The `-h` option displays storage sizes in readable units such as KB, MB, and GB.

### 4.4 Reading a System File

The `/etc` directory contains important system configuration files.

Navigated to the directory and listed its contents:

```bash
cd /etc
ls
```

Then read the operating system information:

```bash
cat os-release
```

The `os-release` file provides information about the Linux distribution, such as its name and version. This information is often clearer for identifying the distribution than the output of `uname`.

## 5. Mini Challenge – Finding a Report

The final challenge required locating and reading a file when only its filename was known.

**Target file:** `day1_report.txt`

Tasks performed:

1. Used the `find` command to search for the file inside the home directory.
2. Obtained its full path.
3. Navigated to the directory containing the file.
4. Read the file contents using `cat`.
5. Used the information inside the report to answer the final task question.

This challenge reinforced the practical use of file searching, directory navigation, and reading files.

## 6. Commands Cheat Sheet

| Command    | Purpose                                      |
|------------|----------------------------------------------|
| `pwd`      | Displays the current working directory       |
| `ls`       | Lists files and directories                  |
| `ls -l`    | Displays detailed file information           |
| `ls -al`   | Displays all files, including hidden files   |
| `cd`       | Changes the current directory                |
| `cd ..`    | Moves to the parent directory                |
| `find`     | Searches for files and directories           |
| `cat`      | Displays file contents                       |
| `whoami`   | Displays the current username                |
| `uname`    | Displays basic kernel information            |
| `uname -a` | Displays detailed system information         |
| `df -h`    | Displays disk usage in human-readable format |

## 7. Key Takeaways

- The terminal provides a text-based way to interact with Linux.
- `pwd` and `ls` help understand the current location and its contents.
- `cd` allows navigation between directories.
- `find` helps locate files when their exact directory is unknown.
- `cat` allows users to read file contents.
- `whoami` identifies the current logged-in user.
- `uname -a` provides detailed kernel and system information.
- `df -h` helps inspect disk space and filesystem usage.
- The `/etc/os-release` file provides information about the installed Linux distribution.

## 8. Skills Developed

- Basic Linux terminal interaction.
- File and directory navigation.
- Searching for files using `find`.
- Reading files through the command line.
- Identifying the current user and system information.
- Inspecting disk usage and mounted filesystems.
- Performing basic Linux system investigation.

## 9. Conclusion

This room established the foundation for interacting with Linux through the command line.

The commands practised here are useful for everyday Linux administration and provide essential preparation for more advanced cybersecurity activities, including system enumeration and penetration testing.

**Room Status:** Completed

**Learning Platform:** TryHackMe – Pre Security

**Module:** 3 – Operating Systems Basics
