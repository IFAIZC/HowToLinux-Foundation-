# Learning Linux: Basic Commands

My personal notes while learning the Linux command line.

Tutorial by : 
https://www.youtube.com/watch?v=v392lEyM29A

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

## Searching

| Command | What it does | Example |
|---|---|---|
| `grep <text> <file>` | Search for text inside a file and print the matching lines | `grep error log.txt` |
| `grep -i <text> <file>` | Ignore upper/lower case | `grep -i error log.txt` |
| `grep -n <text> <file>` | Show line numbers of matches | `grep -n error log.txt` |
| `grep -r <text> <folder>` | Search through all files in a folder | `grep -r error logs/` |
| `find <folder> -name <name>` | Find files or folders by **name** | `find . -name "todo.txt"` |
| `find <folder> -type f` | Find only files (`-type d` for directories only) | `find . -type f -name "*.txt"` |

> **grep vs find:** `grep` searches *inside* files for text. `find` searches for files and folders by name or type. The `.` means "the current directory".

## Permissions (chmod AKA "Change Mode", rwx)

Run `ls -l` to see permissions. Example output: `-rwxr-xr--`

EXAMPLE
chmod -R u=rwx,g=,o= DIRECTORY > (chmod -R u=rwx,g=rwx,o=rwx private) 

| Letter | Meaning | Number |
|---|---|---|
| `r` | read | 4 |
| `w` | write | 2 |
| `x` | execute (run it / enter the folder) | 1 |
| `-` | no permission | 0 |

Permissions come in three groups, in this order:

```
-   rwx   r-x   r--
|    |     |     |
|    |     |     +-- others (everyone else)
|    |     +-------- group
|    +-------------- user (owner)
+------------------- file type (- = file, d = directory)
```

Add the numbers together for each group: `rwx` = 4+2+1 = **7**, `r-x` = 4+0+1 = **5**, `r--` = **4**.

| Command | What it does |
|---|---|
| `chmod 755 file` | Owner: rwx, group: r-x, others: r-x |
| `chmod 644 file` | Owner: rw-, group: r--, others: r-- (typical for normal files) |
| `chmod +x script.sh` | Make a file executable |
| `chmod u+x file` | Add execute for the **u**ser only (`g` = group, `o` = others, `a` = all) |
| `chmod go-w file` | Remove write from group and others |
| `sudo chown -R root contacts` | Change owner of the file permission |

Quick difference:

chmod changes what can be done (read, write, execute)
chown changes who the rules apply to

## Groups

1. Create & Verify the Group

• Create a standard group: sudo groupadd developers
• Create a system group (for services/daemons): sudo groupadd -r appservice
• Check that it was created: Run getent group developers or grep developers /etc/group.

2. Add Users to the Group

Once the group exists, add users to it so they get group access:
• Add an existing user without removing their other groups: sudo usermod -aG developers alice
• Add a user when creating their account: sudo useradd -m -G developers bob
• Check a user's groups: Run groups alice (or id alice). Note: Users who are already logged in may need to log out and back in—or run newgrp developers—for the new group membership to apply to their active session.

3. Updaten to change the folder/file's group permission

• Recursive changes: Add -R (chgrp -R group folder/) to update a directory and everything inside it.


## Input / Output Redirection

**The 4 symbols**

| Command | What it does | Example |
|---|---|---|
| `>` | 	Saves output to a file and overwrites it | `echo "Hi world" > world.txt` |
| `>>` | 	Saves output to a file and adds to the end | `echo "hi" >> notes.txt` |
| `2>` | Saves errors to a file | `ls /fake 2> errors.txt` |
| `I` | 	Sends one command's output into another command| `cat log.txt I grep "error"` |

**How I use those symbols**
- echo "testing I/0" > files.txt (*Hey, save and add "x" this output into files.txt)
- echo "hi world" >> files.txt (*Hey, save and add "x" to the end of files.txt)
- cat files.txt | grep "testing" (*Hey, please open files.txt AND find the word "testing")
- `testing` I/O (*The testing will be highlighted by the terminal, since we use `grep` above)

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
