# HowToLinux-Foundation-
Documenting about myself learning linux.

# Learning Linux: Basic Commands
https://www.youtube.com/watch?v=v392lEyM29A

My personal notes while learning the Linux command line.

## Navigation

| Command | What it does | Example |
|---|---|---|
| `ls` | List files and folders in the current directory | `ls`, `ls -l` (details), `ls -a` (include hidden files) |
| `cd <folder>` | Change directory (move into a folder) | `cd Documents` |
| `cd ..` | Go up one level to the parent folder | `cd ..` |

## Creating things

| Command | What it does | Example |
|---|---|---|
| `mkdir <name>` | Make a new directory | `mkdir notes` |
| `touch <file>` | Create a new empty file (or update its timestamp if it exists) | `touch todo.txt` |

## Copying, moving, deleting

| Command | What it does | Example |
|---|---|---|
| `cp <src> <dest>` | Copy a file | `cp a.txt b.txt` |
| `cp -r <src> <dest>` | Copy a folder and everything inside it | `cp -r notes notes_backup` |
| `mv <src> <dest>` | Move a file or folder. Also used to **rename** | `mv old.txt new.txt` |
| `rm <file>` | Delete a file | `rm todo.txt` |
| `rm -r <folder>` | Delete a folder and everything inside it (recursive) | `rm -r notes_backup` |

> **Warning:** `rm` is permanent. There is no trash and no undo. Double-check the path before pressing Enter, and be extra careful with `rm -r`.

## Viewing parts of a file

| Command | What it does | Example |
|---|---|---|
| `head -n 10 <file>` | Show the **first** 10 lines | `head -n 10 log.txt` |
| `tail -n 10 <file>` | Show the **last** 10 lines | `tail -n 10 log.txt` |

- `-n` is the flag that sets how many lines to show.
- If you skip `-n`, both commands default to **10 lines**, so `head log.txt` is the same as `head -n 10 log.txt`.

## Quick practice

```bash
mkdir linux-practice      # make a folder
cd linux-practice         # go into it
touch hello.txt           # create a file
cp hello.txt copy.txt     # copy it
mv copy.txt renamed.txt   # rename the copy
ls                        # see what we have
cd ..                     # go back up
rm -r linux-practice      # clean up
```

## Things to learn next

- `pwd` (show current location)
- `cat` (print a whole file)
- `man <command>` (read the manual for any command)
- `grep` (search inside files)
- `chmod` (file permissions)
