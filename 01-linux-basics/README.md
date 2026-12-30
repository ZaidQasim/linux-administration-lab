# 01 - Linux Basics

## Objective

Practice basic Linux command-line operations and understand
how to navigate the Linux filesystem using Ubuntu.

## Lab Environment

- Operating System: Ubuntu Linux
- Environment: Virtual Machine
- Interface: Terminal

## 1. Basic Navigation Commands

| Command | Description | Example |
|---------|-------------|---------|
| `pwd` | Display the current working directory | `pwd` |
| `ls` | List directory contents | `ls` |
| `ls -l` | Display detailed file information | `ls -l` |
| `ls -a` | Display hidden files and directories | `ls -a` |
| `cd` | Change the current directory | `cd /var` |
| `cd ..` | Move to the parent directory | `cd ..` |
| `cd ~` | Return to the home directory | `cd ~` |
| `cd /` | Navigate to the root directory | `cd /` |

## 2. Understanding Linux Paths

### Absolute Path

An absolute path starts from the root directory `/`
and works regardless of the current directory.

```bash
cd /var/log
```

### Relative Path

A relative path starts from the current working directory.

```bash
cd /var
cd log
```

Both examples lead to the same directory.

## 3. Common Linux Directories

| Directory | Purpose |
|-----------|---------|
| `/` | Root directory |
| `/home` | User home directories |
| `/etc` | System configuration files |
| `/var` | Variable system data |
| `/var/log` | System and application logs |
| `/tmp` | Temporary files |
| `/root` | Root user's home directory |

## 4. Practical Exercise

### Task

Navigate through the Linux filesystem, inspect directory
contents and verify the current working directory.

### Commands

```bash
cd ~
pwd
ls -la
cd /var
ls
cd log
pwd
ls -l
cd ..
pwd
cd ~
pwd
```

### Expected Results

- Navigate to the home directory.
- Display files and hidden directories.
- Access the system logs directory.
- Verify the current location using pwd.
- Return to the parent directory.
- Return to the user's home directory.

## 5. Learning Outcomes

- Understanding the Linux filesystem structure.
- Navigating directories through the terminal.
- Working with absolute and relative paths.
- Listing files and directories.
- Identifying common Linux system directories.

---

[Back to Main Repository](../README.md)
