# Linux Commands: Starter Guide

A simple reference for the Linux commands shown in the screenshots. These commands help you see files and move between folders.

```bash
# Lesson 1 — 10/1/2026
# Starting Linux commands
```

## 1) Listing files and folders

```bash
ls
ls /
ls /home
ls -l
ls -l /
ls -l /home
ls -l /home/kali
ls -l /etc
```

- `ls` — Lists the files and folders in the current location.
- `ls /` — Lists the contents of `/`, the top-level directory of the whole Linux system.
- `ls /home` — Lists the home folders inside `/home`.
- `ls -l` — Shows the current folder in a detailed, long format, including permissions, owner, size, and date.
- `ls -l /home/kali` — Shows the contents of the `kali` user's home folder in detailed format.

The `-l` option changes how `ls` displays the output. For example, `drwxr-xr-x` is a permissions string, and names like `root` or `kali` may appear as the owner.

## 2) Checking your location

```bash
pwd
```

- `pwd` — Prints the full path of the folder you are currently in.

Example:

```bash
pwd
/home/kali
```

If `pwd` prints `/home/kali`, then your current folder is the `kali` home folder.

## 3) Moving between folders

```bash
cd /
cd /home
cd /home/kali
cd
cd ~
cd -
```

- `cd /` — Moves to `/`, the top-level directory.
- `cd /home` — Moves to `/home`.
- `cd /home/kali` — Moves directly to the `kali` user's home folder.
- `cd` — With no folder after it, moves to your own home folder.
- `cd ~` — Also moves to your own home folder.
- `cd -` — Moves back to the folder you were in just before this one.

After changing folders, use `pwd` to check where you are and `ls` to see what is there.

## Practice sequence

```bash
pwd
ls
cd /home
pwd
ls -l
cd -
pwd
```

This sequence checks the starting location, looks at the current files, goes to `/home`, inspects it, and then returns to the previous folder.

Try changing folders and running `pwd` after each `cd` command to watch how your location changes.

```bash
cd /
cd /home
cd -
```

This keeps the commands simple and easy to follow in a terminal-style preview.
