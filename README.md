'''text''' # Linux Commands: Starter Guide

A simple reference for the Linux commands shown in the screenshots. These commands help you see files and move between folders. This is lession one 10/1/2026 Starting linux commands 

## Listing files and folders

| Command | What it does |
| --- | --- |
| `ls` | Lists the files and folders in your current location. |
| `ls /` | Lists the contents of `/`, the top-level directory of the whole Linux system. |
| `ls /home` | Lists the user home folders inside `/home`. |
| `ls -l` | Shows the current folder in a detailed, long format, including permissions, owner, size, and date. |
| `ls -l /` | Shows the top-level system folders in detailed format. |
| `ls -l /home` | Shows the home folders in detailed format. |
| `ls -l /home/kali` | Shows the contents of the `kali` user's home folder in detailed format. |
| `ls -l /etc` | Shows the system configuration files and folders in `/etc` in detailed format. |

The `-l` part is an option that changes how `ls` displays its results. For example, `drwxr-xr-x` is the permissions column, and `root` or `kali` may appear as the owner.

## Checking your location

| Command | What it does |
| --- | --- |
| `pwd` | Prints the full path of the folder you are currently in. |

For example, if `pwd` prints `/home/kali`, your current folder is the `kali` home folder.

## Moving between folders

| Command | What it does |
| --- | --- |
| `cd /` | Moves to `/`, the top-level directory. |
| `cd /home` | Moves to `/home`. |
| `cd /home/kali` | Moves directly to the `kali` user's home folder. |
| `cd` | With no folder after it, moves to your own home folder. |
| `cd ~` | Also moves to your own home folder. The `~` symbol means "my home folder." |
| `cd -` | Moves back to the folder you were in just before this one. |

After changing folders, use `pwd` to check where you are and `ls` to see what is there.

## A short practice sequence

```sh
pwd
ls
cd /home
pwd
ls -l
cd -
pwd
```



In this sequence, I checked my starting location, looked at its contents, went to `/home`, inspected it, then returned to my previous folder. The commands in this guide only display information or change your current terminal location; they do not create or delete files.
Try changing folders and running `pwd` after each `cd` to watch how your location changes.
Start at `/`, then try `cd /home` and `cd -` to practice moving between locations.
