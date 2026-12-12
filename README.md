# Operating System Lab — Process & User Information Commands

**Subject:** Operating System (OS)  
**Environment:** Windows 11, Ubuntu/Linux terminal (Bash)  
**User:** `anvesh` @ `LAPTOP-P84RJHIP`  
**Date:** 12 December 2026

## Aim

To practice essential Operating System commands for viewing logged-in user details, system boot time, and appending content to a file using a terminal (Bash).

## Screenshot

![OS terminal session — echo, cat, who -H, who -b](screenshot_linux_commands.png)

## Commands Executed and Output

**1. `echo "..." >> file` — Append text to a file**

Appends the string to `anvesh.txt` without overwriting existing content (`>>` = append).

```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ echo "This is learning Linux commands" >> anvesh.txt
```

**2. `cat file` — Display file contents**

Prints the entire contents of `anvesh.txt` to the terminal.

```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ cat anvesh.txt
This is my second line
```

**3. `who -H` — Show logged-in users with header**

Displays currently logged-in users with a column header (NAME, LINE, TIME, COMMENT).

```
anvesh@LAPTOP-P84RJHIP:~$ who -H
NAME     LINE   TIME             COMMENT
anvesh   pts/1  2026-12-12 08:11
```

- **NAME:** login name of the user (`anvesh`)
- **LINE:** terminal line (`pts/1` — pseudo-terminal)
- **TIME:** login time
- **COMMENT:** remote host (if any)

**4. `who -b` — Show time of last system boot**

Displays when the system was last booted.

```
anvesh@LAPTOP-P84RJHIP:~$ who -b
     system boot  2026-12-12 08:11
```

## Summary Table

| Command | Purpose | Example Output |
|---|---|---|
| `echo "text" >> file` | Append text to a file | Appends to `anvesh.txt` |
| `cat file` | Display file contents | `This is my second line` |
| `who -H` | List logged-in users with header | `anvesh pts/1 2026-12-12 08:11` |
| `who -b` | Show last system boot time | `system boot 2026-12-12 08:11` |

## Conclusion

The Operating System commands were executed successfully in a Bash terminal:

- `echo` with `>>` appended text to a file without overwriting.
- `cat` displayed the file contents.
- `who -H` listed the logged-in user with session details.
- `who -b` reported the last system boot time.
