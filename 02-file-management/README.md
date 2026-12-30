# 02 - File and Directory Management

## Objective

Practice creating, copying, moving, renaming, viewing
and removing files and directories in Linux.

## 1. File and Directory Commands

| Command | Description | Example |
|---------|-------------|---------|
| `mkdir` | Create a directory | `mkdir projects` |
| `mkdir -p` | Create nested directories | `mkdir -p lab/files` |
| `touch` | Create an empty file or update timestamps | `touch notes.txt` |
| `cp` | Copy a file | `cp notes.txt backup.txt` |
| `cp -r` | Copy a directory recursively | `cp -r files backup` |
| `mv` | Move a file | `mv notes.txt files/` |
| `mv` | Rename a file | `mv old.txt new.txt` |
| `rm` | Remove a file | `rm notes.txt` |
| `rmdir` | Remove an empty directory | `rmdir projects` |

## 2. Viewing File Contents

| Command | Description | Example |
|---------|-------------|---------|
| `cat` | Display file contents | `cat notes.txt` |
| `less` | View content interactively | `less notes.txt` |
| `head` | Display the first 10 lines | `head notes.txt` |
| `tail` | Display the last 10 lines | `tail notes.txt` |
| `head -n` | Display a specific number of first lines | `head -n 5 notes.txt` |
| `tail -n` | Display a specific number of last lines | `tail -n 5 notes.txt` |
| `tail -f` | Monitor new lines in real time | `tail -f notes.txt` |

## 3. Output Redirection

### Overwrite a file

```bash
echo "Linux Administration Lab" > notes.txt
```

The `>` operator replaces existing file contents.

### Append to a file

```bash
echo "Learning Linux Fundamentals" >> notes.txt
```

The `>>` operator adds content without removing
existing data.

### Verify the content

```bash
cat notes.txt
```

Expected output:

```text
Linux Administration Lab
Learning Linux Fundamentals
```

## 4. Searching and Filtering

| Command | Description |
|---------|-------------|
| `grep` | Search for text patterns |
| `grep -i` | Perform a case-insensitive search |
| `find` | Locate files and directories |
| `\|` | Pass the output of one command to another |

### Examples

```bash
grep "Linux" notes.txt
grep -i "linux" notes.txt
find . -name "notes.txt"
cat notes.txt | grep "Linux"
```

## 5. Practical Exercise

### Task

Create a working directory, organize files,
create a backup and verify the results.

Run this exercise in a fresh practice directory.

### Step 1 - Create the lab environment

```bash
cd ~
mkdir file-management-lab
cd file-management-lab
mkdir documents backups
```

### Step 2 - Create and write to a file

```bash
touch notes.txt
echo "Linux File Management" > notes.txt
echo "DevOps Learning Journey" >> notes.txt
cat notes.txt
```

### Step 3 - Copy and move files

```bash
cp notes.txt backups/
mv notes.txt documents/
ls -l documents/
ls -l backups/
```

### Step 4 - Rename the file

```bash
mv documents/notes.txt documents/linux-notes.txt
```

### Step 5 - Search and verify

```bash
find . -name "*.txt"
grep "Linux" documents/linux-notes.txt
```

### Step 6 - Practice removing temporary files

```bash
touch temporary.txt
rm temporary.txt
mkdir empty-directory
rmdir empty-directory
```

## 6. Expected Results

- Two directories named documents and backups.
- A renamed file inside the documents directory.
- A backup copy of the original file.
- Successful text searching and file filtering.
- Removal of the temporary file and empty directory.

## 7. Learning Outcomes

- Creating and organizing files and directories.
- Understanding the difference between copying and moving.
- Managing file contents using output redirection.
- Searching for files and text patterns.
- Creating basic file backups.
- Removing files and empty directories safely.

---

[Previous Lab - Linux Basics](../01-linux-basics/README.md)

[Back to Main Repository](../README.md)
