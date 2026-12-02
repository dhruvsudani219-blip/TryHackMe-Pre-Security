# Room 4: Windows CLI Basics

## 1. Overview

This room introduced the Windows Command-Line Interface (CLI), focusing on navigating the Windows filesystem, finding and reading files, and gathering basic system information.

It provided practical experience using Windows Command Prompt (CMD) and learning how IT and cybersecurity professionals investigate a system through command-line tools.

## 2. Windows CLI – Navigating Files and Finding Files

### 2.1 Terminal and Command Prompt

Windows provides command-line interfaces that allow users to interact with the operating system by entering commands.

This room focused on using **Command Prompt (CMD)** for basic filesystem operations and system investigation.

### 2.2 Navigating the Filesystem

The following steps were used to locate and read a target file.

**Step 1: Where Am I?**

The `cd` command displays the current directory when used without an argument. It can also be used to change directories.

```cmd
cd
```

**Step 2: What's Around Me?**

The `dir` command lists files and directories in the current location.

```cmd
dir
```

**Step 3: Are There Hidden Files?**

The `/a` option displays files and directories with different attributes, including hidden items.

```cmd
dir /a
```

**Step 4: Moving Around the Filesystem**

The `cd` command allows navigation between directories.

```cmd
cd Documents
cd ..
```

- `cd Documents`: Moves into the Documents directory.
- `cd ..`: Moves one level up to the parent directory.

**Step 5: Finding a File on the Disk**

The `dir` command can search through subdirectories using the `/s` option.

```cmd
dir /s task_brief.txt
```

The `/s` option searches all subdirectories starting from the current directory and displays the full path when the file is found.

**Step 6: Navigating to the File's Directory**

After obtaining the file's full path, navigate to its containing directory:

```cmd
cd <path_to_directory>
dir
```

**Step 7: Reading the File**

The `type` command displays the contents of a text file directly in CMD.

```cmd
type task_brief.txt
```

### 2.3 Command Summary – File Navigation

| Command               | Purpose                                                             |
|-----------------------|---------------------------------------------------------------------|
| `cd`                  | Displays the current directory                                      |
| `dir`                 | Lists files and directories                                         |
| `dir /a`              | Displays files with all attributes, including hidden items          |
| `cd Documents`        | Moves into the Documents directory                                  |
| `cd ..`               | Moves to the parent directory                                       |
| `dir /s filename.txt` | Searches for a file in the current directory and its subdirectories |
| `type filename.txt`   | Displays the contents of a text file                                |

## 3. Gathering System Information on Windows

System enumeration is an important activity in IT and cybersecurity.

Before troubleshooting a problem or investigating a system, professionals often need to identify:

- The currently logged-in user.
- The computer's name.
- The installed Windows version.
- The machine's network configuration.

### 3.1 Identifying the Current User

The `whoami` command displays the identity of the currently logged-in user.

```cmd
whoami
```

### 3.2 Identifying the Computer Name

The `hostname` command displays the name assigned to the computer.

```cmd
hostname
```

### 3.3 Checking the Windows Version

The `systeminfo` command displays detailed information about the computer and operating system.

```cmd
systeminfo
```

Important information to identify:

| Information | Purpose                                                  |
|-------------|----------------------------------------------------------|
| OS Name     | Displays the installed Windows edition                   |
| OS Version  | Displays the Windows version and build information       |
| System Type | Identifies the system architecture, such as x64-based PC |

### 3.4 Checking Network Configuration

The `ipconfig` command displays the machine's network configuration.

```cmd
ipconfig
```

It provides information about network adapters and their IP configuration.

## 4. Commands Cheat Sheet

| Command               | Purpose                                   |
|-----------------------|-------------------------------------------|
| `cd`                  | Displays or changes the current directory |
| `dir`                 | Lists files and directories               |
| `dir /a`              | Displays files with all attributes        |
| `cd ..`               | Moves to the parent directory             |
| `dir /s filename.txt` | Searches for a file in subdirectories     |
| `type filename.txt`   | Reads a text file                         |
| `whoami`              | Identifies the current logged-in user     |
| `hostname`            | Displays the computer name                |
| `systeminfo`          | Displays detailed system information      |
| `ipconfig`            | Displays network configuration            |

## 5. Key Takeaways

- CMD provides a command-line method for interacting with Windows.
- `cd` and `dir` are essential for navigating the Windows filesystem.
- `dir /a` helps identify hidden files and other file attributes.
- `dir /s` searches for files across subdirectories.
- `type` allows users to read text files through the command line.
- `whoami` and `hostname` help identify the current user and computer.
- `systeminfo` provides useful operating system and hardware information.
- `ipconfig` helps inspect network configuration.

## 6. Skills Developed

- Basic Windows Command Prompt usage.
- Navigating directories using CMD.
- Listing and searching for files.
- Reading text files through the command line.
- Identifying user and computer information.
- Inspecting Windows version and system architecture.
- Gathering basic network configuration information.

## 7. Conclusion

This room introduced essential Windows CLI commands for filesystem navigation and system enumeration.

The commands practised here are useful for Windows administration, troubleshooting, and cybersecurity investigations. They also provide a foundation for understanding Windows environments during penetration testing.

**Room Status:** Completed

**Learning Platform:** TryHackMe – Pre Security

**Module:** 3 – Operating Systems Basics
