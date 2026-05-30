# Linux-notes

TIL:
## Sticky bit
The Sticky Bit is a specialized Linux file permission used on directories to protect the files inside them [1]. [1, 2, 3, 4] 
When the sticky bit is active on a folder, only the file's owner, the directory's owner, or the root user can delete or rename the files inside that folder [1]. Regular users are blocked from deleting each other's data, even if the directory itself has full write permissions [1]. [5, 6, 7, 8, 9] 
------------------------------
## The Real-World Problem It Solves [10] 
Imagine a shared public folder like /tmp (used for temporary system files) [1]. Every user on the computer needs write permissions (w) to create files there [1]. [11] 

* Without the Sticky Bit: If User A has write access to the folder, they can delete any file inside it—including files belonging to User B. [12, 13] 
* With the Sticky Bit: User A can create files, delete their own files, but will get a "Permission Denied" error if they try to delete User B’s files [1]. [14, 15] 

------------------------------
## How to Identify It (t)
When you list files using ls -l, you can spot the sticky bit by looking at the very last character of the permission string (the "others" execute slot) [1]: [16, 17] 

drwxrwxrwt   5 root root  4096 May 30 12:00 tmp
        ^
        └── The "t" confirms the Sticky Bit is active.


* Lowercase t: The sticky bit is active, and the folder also has normal execute (x) permissions [1].
* Uppercase T: The sticky bit is active, but the folder is missing normal execute permissions (this is rare and usually a configuration error) [1]. [18, 19, 20, 21, 22] 

------------------------------
## How to Manage the Sticky Bit
You can turn the sticky bit on or off using the chmod command [1]. [23, 24] 
## Method 1: Using Symbolic Letters (Easiest)

# Add the sticky bit to a shared folder
chmod +t /path/to/shared_folder
# Remove the sticky bit
chmod -t /path/to/shared_folder

## Method 2: Using Numeric Octal Values
Standard Linux permissions use 3 digits (e.g., 777). The sticky bit uses a 4-digit system where the leading number is a 1 [1]. [25, 26] 

# Give everyone read, write, and execute access, AND turn on the sticky bit
chmod 1777 /path/to/shared_folder
