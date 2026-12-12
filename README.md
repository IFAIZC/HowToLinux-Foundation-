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

**The 3 streams**
Every command works with three streams:

**Stream	Name	What it is	Default**
Input	stdin	What goes into a command	Keyboard
Output	stdout	Normal results	Screen
Errors	stderr	Error messages	Screen

*Output and errors both show on screen, but they are separate streams. That is why they can be sent to different places.

**The 4 symbols**
Symbol	What it does	Example
>	Saves output to a file and overwrites it	ls > files.txt
>>	Saves output to a file and adds to the end	echo "hi" >> notes.txt
2>	Saves errors to a file	ls /fake 2> errors.txt
|	Sends one command's output into another command	cat log.txt | grep "error"

**Notes:**
No space between 2 and >. 2 > does not work.
> can wipe a file. Use >> to keep what is already there.
2>> adds errors to the end of a file instead of overwriting.
> and >> capture text a command prints. They are not like mv, which moves a file that already exists.
Commands used with them
Command	What it does
echo "text"	Prints text. Add > to save it to a file
cat file	Shows a file's contents
grep "word" file	Shows only the lines containing the word
grep -i	Same, but ignores upper/lower case
wc -l	Counts lines

echo prints and > saves. They are two separate jobs. > needs a command that produces output, so "hello" > file.txt does not work on its own.

Why ls /fake is used for the error example

ls lists the contents of a folder. /fake is a folder that does not exist, so ls prints an error:

ls: cannot access '/fake': No such file or directory

That gives an error to practise saving with 2>. Any folder name that does not exist works the same way.

Absolute vs relative path

/fake is an absolute path. It starts from the root / of the file system.
fake is a relative path. It looks inside the folder you are currently in.

> alone does not catch the error, because > only saves normal output:

ls /fake > out.txt     # error still shows on screen, out.txt is empty
ls /fake 2> out.txt    # error is saved in out.txt

To split normal output and errors in one command:

ls /home /fake > output.txt 2> errors.txt
Creating a text file with content
echo "hello" > notes.txt      # one line (overwrites)
echo "world" >> notes.txt     # add another line
nano notes.txt                # edit by hand (Ctrl+O save, Ctrl+X exit)

**Create an empty file with touch notes.txt.**

**Real-world uses:**
ipconfig /all > info.txt                    # save network details for a ticket
cat log.txt | grep "error" > errors.txt     # find errors in a log and save them
grep "error" log.txt | wc -l                # count how many errors
ls | wc -l                                  # count files in a folder
Practice: mini log report
mkdir ~/practice && cd ~/practice

echo "login ok" > log.txt
echo "error: disk full" >> log.txt
echo "login ok" >> log.txt
echo "error: wrong password" >> log.txt
echo "login ok" >> log.txt

cat log.txt                                 # all 5 lines
grep "error" log.txt > errors-only.txt      # save only error lines
cat errors-only.txt                         # 2 lines
grep "error" log.txt | wc -l                # prints 2
ls /fake 2> problems.txt                    # save the error
cat problems.txt                            # shows "No such file or directory"
Quick recap
> overwrite, >> append, 2> errors, | chain commands.
Output and errors are separate streams.
Redirection is the base for logs, troubleshooting, and scripting.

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
