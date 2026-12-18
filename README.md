# NSECIT401P — Practical 01: Basic Linux Commands

## Objective
Practise fundamental Linux commands for checking system information, inspecting directories, navigating paths, and performing basic file operations (create, write, read, copy, rename, and delete).

## Environment Details
* **User:** `root`
* **Host:** `ubuntu`
* **Kernel:** `6.8.0-155-generic` (`x86_64 GNU/Linux`)
* **Date:** `Thu Dec 17 07:35:34 UTC 2026`
* **Working Directory:** `~/NSECIT401P/Practical01`

## Commands Summary

| Command | Purpose |
| :--- | :--- |
| `pwd` | Print the current working directory |
| `whoami` | Display the current logged-in username |
| `date` | Show the current system date and time |
| `uname -a` | Display complete kernel and system information |
| `ls` / `ls -la` / `ls -l` | List directory contents (standard, hidden with details, long format) |
| `cd` | Change directory (`~` for home, `..` for parent directory) |
| `mkdir -p` | Create a directory along with any missing parent directories |
| `touch` | Create an empty file |
| `echo "..." > file` | Write text to a file using output redirection |
| `cat` | Display the contents of a file |
| `cp` | Copy a file |
| `mv` | Rename or move a file |
| `rm` | Delete a file |

## Terminal Session & Output

```bash
root@ubuntu:~$ pwd
/root
root@ubuntu:~$ whoami
root
root@ubuntu:~$ date
Thu Dec 17 07:35:34 UTC 2026
root@ubuntu:~$ uname -a
Linux ubuntu 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
root@ubuntu:~$ ls
NSECIT401P  filesystem
root@ubuntu:~$ ls -la
total 36
drwx------  5 root root 4096 Dec 17 07:09 .
drwxr-xr-x 22 root root 4096 Dec  5 13:19 ..
-rw-r--r--  1 root root 3234 Dec  5 13:19 .bashrc
-rw-r--r--  1 root root  161 Apr 22  2024 .profile
drwx------  2 root root 4096 Dec  5 13:17 .ssh
drwxr-xr-x  3 root root 4096 Dec 17 06:56 .theia
-rw-r--r--  1 root root  109 Dec  5 13:19 .vimrc
-rw-r--r--  1 root root  165 Dec  5 13:19 .wget-hsts
drwx------  3 root root 4096 Dec 17 07:09 NSECIT401P
lrwxrwxrwx  1 root root    1 Dec  5 13:19 filesystem -> /
root@ubuntu:~$ cd ~
root@ubuntu:~$ mkdir -p ~/NSECIT401P/Practical01
root@ubuntu:~$ cd ~/NSECIT401P/Practical01
root@ubuntu:~/NSECIT401P/Practical01$ touch introduction.txt
root@ubuntu:~/NSECIT401P/Practical01$ echo "Linux shell scripting laboratory" > introduction.txt
root@ubuntu:~/NSECIT401P/Practical01$ cat introduction.txt
Linux shell scripting laboratory
root@ubuntu:~/NSECIT401P/Practical01$ cp introduction.txt introduction_backup.txt
root@ubuntu:~/NSECIT401P/Practical01$ mv introduction_backup.txt copy_of_introduction.txt
root@ubuntu:~/NSECIT401P/Practical01$ ls -l
total 12
-rw------- 1 root root 33 Dec 17 07:45 copy_of_introduction.txt
-rw------- 1 root root 33 Dec 17 07:12 intoduction.txt
-rw------- 1 root root 33 Dec 17 07:39 introduction.txt
root@ubuntu:~/NSECIT401P/Practical01$ rm copy_of_introduction.txt
root@ubuntu:~/NSECIT401P/Practical01$ cd ..
```

