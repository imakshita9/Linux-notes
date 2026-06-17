# Linux-notes

TIL:
## Sticky bit
The Sticky Bit is a specialized Linux file permission used on directories to protect the files inside them.
When the sticky bit is active on a folder, only the file's owner, the directory's owner, or the root user can delete or rename the files inside that folder. Regular users are blocked from deleting each other's data, even if the directory itself has full write permissions.
------------------------------
## The Real-World Problem It Solves 
Imagine a shared public folder like /tmp (used for temporary system files). Every user on the computer needs write permissions (w) to create files there.

* Without the Sticky Bit: If User A has write access to the folder, they can delete any file inside it—including files belonging to User B.
* With the Sticky Bit: User A can create files, delete their own files, but will get a "Permission Denied" error if they try to delete User B’s files.

------------------------------
## How to Identify It (t)
When you list files using ls -l, you can spot the sticky bit by looking at the very last character of the permission string (the "others" execute slot)

drwxrwxrwt   5 root root  4096 May 30 12:00 tmp
        ^
        └── The "t" confirms the Sticky Bit is active.


* Lowercase t: The sticky bit is active, and the folder also has normal execute (x) permissions.
* Uppercase T: The sticky bit is active, but the folder is missing normal execute permissions (this is rare and usually a configuration error).

------------------------------
## How to Manage the Sticky Bit
You can turn the sticky bit on or off using the chmod command.
## Method 1: Using Symbolic Letters (Easiest)

# Add the sticky bit to a shared folder
chmod +t /path/to/shared_folder
# Remove the sticky bit
chmod -t /path/to/shared_folder

## Method 2: Using Numeric Octal Values
Standard Linux permissions use 3 digits (e.g., 777). The sticky bit uses a 4-digit system where the leading number is a 1.

# Give everyone read, write, and execute access, AND turn on the sticky bit
chmod 1777 /path/to/shared_folder
