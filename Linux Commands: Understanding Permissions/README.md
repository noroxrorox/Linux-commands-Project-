# Linux Commands: Understanding Permissions

A simple guide to reading and changing file and directory permissions in Linux.

```bash
# Lesson 3 — 10/15/2026
# Understanding Linux permissions
```

## 1) Viewing permissions

```bash
ls -l
ls -ld foldername
```

- `ls -l` — Lists files in a detailed format, including permissions, owner, group, size, and date.
- `ls -ld foldername` — Shows information about the directory itself, rather than listing its contents.

Example output:

```text
-rw-r--r-- 1 kali kali 120 Oct 15 10:00 notes.txt
drwxr-xr-x 2 kali kali 4096 Oct 15 10:00 documents
```

The first character shows the item type: `-` means a regular file and `d` means a directory. The next nine characters show permissions in three groups: owner, group, and others.

## 2) Reading permission symbols

```text
r = read
w = write
x = execute
- = permission is not granted
```

For a regular file, read lets you view it, write lets you change it, and execute lets you run it as a program or script. For a directory, read lets you list its names, write lets you create or remove entries, and execute lets you enter or access items in it.

Example:

```text
-rwxr-xr--
```

- `rwx` — The owner can read, write, and execute.
- `r-x` — The group can read and execute, but not write.
- `r--` — Others can only read.

## 3) Changing permissions with chmod

```bash
chmod u+x script.sh
chmod g-w notes.txt
chmod o-r private.txt
```

- `chmod` — Changes the permissions of a file or directory.
- `u` — Owner (user); `g` — group; `o` — others.
- `+` adds a permission; `-` removes a permission.

Example:

```bash
chmod u+x script.sh
```

This adds execute permission for the owner of `script.sh`.

## 4) Numeric permissions

Permissions can also be represented by numbers: read is `4`, write is `2`, and execute is `1`. Add the values for each owner/group/others group.

```text
rwx = 7
r-x = 5
rw- = 6
r-- = 4
```

Example:

```bash
chmod 754 script.sh
```

This gives the owner `rwx` (7), the group `r-x` (5), and others `r--` (4). Use numeric permissions carefully, especially on shared or system files.

## 5) Checking the file owner

```bash
ls -l notes.txt
```

The owner and group appear after the permissions in the output. Changing ownership with `chown` generally requires administrator privileges, so check the target carefully before using it.

## Practice

```bash
mkdir permission-practice
cd permission-practice
touch notes.txt
ls -l notes.txt
chmod u+w notes.txt
ls -l notes.txt
```

This creates a practice folder and file, checks the file's permissions, adds write permission for the owner, and checks the result.

## Proof that I understand

I know how to read the owner, group, and others permission groups in `ls -l` output. I can explain what read, write, and execute mean for files and directories, and use `chmod` to change permissions. I understand that permission changes should be checked carefully before applying them to important files.
