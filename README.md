# Linux Commands Lab — File Management & User Information

**Subject:** Operating System (OS) / Linux  
**Environment:** Windows 11, Ubuntu/Linux terminal (Bash)  
**User:** `anvesh` @ `LAPTOP-P84RJHIP`  
**Working directory:** `~/linux_practice`  
**Date:** 12 December 2026

## Aim

To practice essential Linux commands for viewing system info, managing files and directories, reading file contents, and inspecting logged-in users and system boot time using a terminal (Bash).

## Screenshots

- `screenshot_linux_commands_part1.png` — First half: system info (`pwd`, `whoami`, `date`, `cal`), file/directory operations (`mkdir`, `cd`, `echo`, `cat`, `cp`, `mv`, `touch`, `ls`, `ls -l`, `ls -a`, `head`, `tail`, `more`, `less`, `rm`), and navigation (`pwd`, `cd ..`, `ls`).
- `screenshot_linux_commands_part2.png` — Second half: appending to a file (`echo >>`), viewing output (`cat`), interrupt (`^C`), manual page (`man ls`), navigation (`cd /`, `cd ~`, `pwd`), and user/boot info (`who -H`, `who -q`, `who -b`, `history`).

![Part 1 — system info and file commands](screenshot_linux_commands_part1.png)
![Part 2 — append, navigation, user & boot info](screenshot_linux_commands_part2.png)

## Commands Executed and Output

### System Information

**1. `pwd` — Print working directory**
```
anvesh@LAPTOP-P84RJHIP:~$ pwd
/home/anvesh
```

**2. `whoami` — Current logged-in user**
```
anvesh@LAPTOP-P84RJHIP:~$ whoami
anvesh
```

**3. `date` — Current date and time**
```
anvesh@LAPTOP-P84RJHIP:~$ date
Sat Dec 12 08:51:32 UTC 2026
```

**4. `cal` — Calendar**
```
anvesh@LAPTOP-P84RJHIP:~$ cal
   December 2026
Su Mo Tu We Th Fr Sa
       1  2  3  4  5
 6  7  8  9 10 11 12
13 14 15 16 17 18 19
20 21 22 23 24 25 26
27 28 29 30 31
```

### File & Directory Management

**5. `mkdir -p linux_practice` — Create directory**
Creates the directory; `-p` avoids errors if it exists and creates parents as needed.
```
anvesh@LAPTOP-P84RJHIP:~$ mkdir -p linux_practice
anvesh@LAPTOP-P84RJHIP:~$ cd linux_practice
```

**6. `echo "text" > file` — Create file with content (overwrite)**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ echo "Hi, I am Anvesh" > anvesh.txt
```

**7. `cat file` — Display file contents**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ cat anvesh.txt
Hi, I am Anvesh
```

**8. `cp source destination` — Copy a file**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ cp anvesh.txt copy.txt
```

**9. `mv source destination` — Rename / move a file**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ mv copy.txt renamed.txt
```

**10. `touch file` — Create empty file / update timestamp**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ touch second.txt
```

**11. `ls` — List directory contents**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ ls
anvesh.txt  renamed.txt  second.txt
```

**12. `ls -l` — Long listing**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ ls -l
total 8
-rw-r--r-- 1 anvesh anvesh 16 Dec 12 08:51 anvesh.txt
-rw-r--r-- 1 anvesh anvesh 16 Dec 12 08:52 renamed.txt
-rw-r--r-- 1 anvesh anvesh  0 Dec 12 08:52 second.txt
```

**13. `ls -a` — List all files including hidden ones**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ ls -a
.  ..  anvesh.txt  renamed.txt  second.txt
```

**14. `head -n 1 file` — Show first line(s)**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ head -n 1 anvesh.txt
Hi, I am Anvesh
```

**15. `tail -n 1 file` — Show last line(s)**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ tail -n 1 anvesh.txt
Hi, I am Anvesh
```

**16. `more file` — Paged file viewer (forward-only)**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ more anvesh.txt
Hi, I am Anvesh
```

**17. `less file` — Interactive paged file viewer**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ less anvesh.txt
```

**18. `rm file` — Delete a file**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ rm second.txt
```

**19. Navigation — `pwd`, `cd ..`, `cd ~`, `cd /`**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ pwd
/home/anvesh/linux_practice
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ cd ..
anvesh@LAPTOP-P84RJHIP:~$ pwd
/home/anvesh
anvesh@LAPTOP-P84RJHIP:~$ cd /
anvesh@LAPTOP-P84RJHIP:/$ pwd
/
anvesh@LAPTOP-P84RJHIP:/$ cd ~
anvesh@LAPTOP-P84RJHIP:~$ pwd
/home/anvesh
```

### Appending to a File

**20. `echo "text" >> file` — Append text (does not overwrite)**
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ echo "I am learning Linux commands" >> anvesh.txt
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ echo "This is my second line" >> anvesh.txt
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ cat anvesh.txt
Hi, I am Anvesh
I am learning Linux commands
This is my second line
```

### Interrupt & Manual Page

**21. `^C` — Cancel / interrupt the current command**

**22. `man ls` — Open the manual page for `ls`**

### User & System Boot Information

**23. `who -H` — Show logged-in users with header**
```
anvesh@LAPTOP-P84RJHIP:~$ who -H
NAME     LINE         TIME             COMMENT
anvesh   pts/1        2026-12-12 08:11
```

**24. `who -q` — Quick count of logged-in users**
```
anvesh@LAPTOP-P84RJHIP:~$ who -q
anvesh
# users=1
```

**25. `who -b` — Show time of last system boot**
```
anvesh@LAPTOP-P84RJHIP:~$ who -b
         system boot  2026-12-12 08:11
```

**26. `history` — Show previously executed commands**

## Summary Table

| Command | Purpose | Example Output |
|---|---|---|
| `pwd` | Print working directory | `/home/anvesh` |
| `whoami` | Show current user | `anvesh` |
| `date` | Show date/time | `Sat Dec 12 08:51:32 UTC 2026` |
| `cal` | Show calendar | December 2026 |
| `mkdir -p` | Create directory | `mkdir -p linux_practice` |
| `cd` | Change directory | `cd linux_practice` |
| `echo >` | Create file (overwrite) | `echo "..." > anvesh.txt` |
| `echo >>` | Append to file | `echo "..." >> anvesh.txt` |
| `cat` | Display file contents | `Hi, I am Anvesh` |
| `cp` | Copy a file | `cp anvesh.txt copy.txt` |
| `mv` | Rename/move a file | `mv copy.txt renamed.txt` |
| `touch` | Create empty file | `touch second.txt` |
| `ls` | List files | `ls` |
| `ls -l` | Long detailed listing | `ls -l` |
| `ls -a` | Include hidden files | `ls -a` |
| `head -n` | Show first lines | `head -n 1 anvesh.txt` |
| `tail -n` | Show last lines | `tail -n 1 anvesh.txt` |
| `more` | Paged viewer (forward) | `more anvesh.txt` |
| `less` | Paged viewer (bidirectional) | `less anvesh.txt` |
| `rm` | Delete a file | `rm second.txt` |
| `^C` | Interrupt current command | — |
| `man` | Show manual page | `man ls` |
| `who -H` | List logged-in users | `anvesh pts/1 ...` |
| `who -q` | Quick user count | `# users=1` |
| `who -b` | Last system boot | `system boot 2026-12-12 08:11` |
| `history` | Show command history | — |

## Conclusion

All Linux commands were executed successfully in a Bash terminal:

- System info (`pwd`, `whoami`, `date`, `cal`) confirmed user, location, date, and calendar.
- File/directory commands (`mkdir`, `cd`, `echo`, `cat`, `cp`, `mv`, `touch`, `ls`, `head`, `tail`, `more`, `less`, `rm`) handled file creation, copying, renaming, listing, viewing, and deletion.
- `echo >>` appended text without overwriting; `cat` confirmed the three-line result.
- `^C` interrupted a command and `man ls` displayed the manual.
- Navigation commands (`cd /`, `cd ~`, `cd ..`, `pwd`) moved between root, home, and the practice directory.
- `who -H`, `who -q`, `who -b` reported the logged-in user, user count, and last boot time; `history` listed past commands.
