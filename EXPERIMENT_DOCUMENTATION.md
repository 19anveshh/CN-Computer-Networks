# Computer Networks Lab Experiments — CN Subject

**Subject:** Computer Networks (CN)  
**Experiments:** Experiment 1 & Experiment 2  
**Environment:** Windows 11, VS Code, Python 3.x  
**Date:** 08 December 2026

---

## Experiment 1: Identification of Network Hardware & Network Troubleshooting

**Aim:** To identify standard network hardware components (NIC, switch, router, cables) and use network configuration and diagnostic commands to troubleshoot connectivity issues in a small office network.

### Network Hardware Components

| Component | Purpose |
|---|---|
| NIC (Network Interface Card) | Provides a computer with a wired or wireless network interface. |
| Network Switch | Connects multiple devices within the same LAN. |
| Router | Connects different networks and provides Internet access. |
| Ethernet Cable (Cat5e/Cat6) | Carries data between computers, switches and routers. |

### Commands Executed and Output

**1. `ipconfig` — Basic IP configuration**

```
Windows IP Configuration

Wireless LAN adapter Wi-Fi:
   Connection-specific DNS Suffix  :
   IPv4 Address. . . . . . . . . . : 192.168.1.7
   Subnet Mask . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . : 192.168.1.1
```

**2. `ipconfig /all` — Detailed adapter configuration**

- Host Name: LAPTOP-P84RJHIP
- Wi-Fi Adapter: MediaTek Wi-Fi 6E MT7902
- IPv4 Address: 192.168.1.7
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.1.1
- DHCP Server: 192.168.1.1
- DNS Servers: 192.168.1.1
- Physical Address (MAC): 60-FF-9E-1A-3A-34

**3. `ping 127.0.0.1` — Local TCP/IP stack test**

```
Pinging 127.0.0.1 with 32 bytes of data:
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
Reply from 127.0.0.1: bytes=32 time<1ms TTL=128

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**4. `ping 192.168.1.1` — Default gateway (router) connectivity**

```
Pinging 192.168.1.1 with 32 bytes of data:
Reply from 192.168.1.1: bytes=32 time=15ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Average = 5ms
```

**5. `ping 8.8.8.8` — External network reachability**

```
Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=19ms TTL=117
Reply from 8.8.8.8: bytes=32 time=27ms TTL=117
Reply from 8.8.8.8: bytes=32 time=15ms TTL=117
Reply from 8.8.8.8: bytes=32 time=17ms TTL=117

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Average = 19ms
```

**6. `nslookup google.com` — DNS name resolution**

```
Non-authoritative answer:
Server:  UnKnown
Address:  192.168.1.1

Name:    google.com
Addresses:  2404:6800:4007:835::200e
            142.251.222.206
```

**7. `tracert google.com` — Network route tracing**

```
Tracing route to google.com [142.251.222.206]
over a maximum of 30 hops:

  1     5 ms     2 ms     5 ms  192.168.1.1
  2     *        *        *     Request timed out.
  3     8 ms     4 ms     4 ms  202.88.173.109
  4     4 ms     5 ms     5 ms  136.232.28.173
  5     *        *        *     Request timed out.
  6    17 ms    15 ms    16 ms  74.125.146.230
  7    27 ms    26 ms    28 ms  142.251.222.206

Trace complete.
```

**8. `getmac` — MAC address identification**

```
Physical Address    Transport Name
60-FF-9E-1A-3A-34   \Device\Tcpip_{45F26E19-15FB-4737-B75C-C5FA423B8FAF}
```

### Screenshot
- `screenshot_vscode.png` — VS Code window showing Experiment 1 setup
- `screenshot_desktop.png` — Full desktop with execution

---

## Experiment 2: DNS-Based Client-Server Application (Socket Programming)

**Aim:** To develop a DNS-based client-server application that accepts domain name queries, resolves them to IP addresses, and returns results to clients using TCP socket communication.

### Files Created

**dns_server.py** — TCP server that listens on 127.0.0.1:5000, accepts domain queries, resolves via `socket.gethostbyname_ex()`, and returns IP addresses.

**dns_client.py** — TCP client that connects to 127.0.0.1:5000, sends a domain name, and displays the resolved IP address(es).

### Execution Procedure

1. Open Command Prompt, navigate to `Desktop\ComputerNetworksLab`
2. Start server: `python dns_server.py` (keeps running, waits for clients)
3. Open second Command Prompt, navigate to same folder
4. Start client: `python dns_client.py`
5. Enter a domain name (e.g., `www.google.com`)
6. Observe the resolved IP address in the client window and query/response in the server window

### Sample Execution Output

**Server window:**
```
DNS Server is running...
Waiting for client connection...
Connected to: ('127.0.0.1', 54321)
Received domain: www.google.com
Response sent: IP Address(es): 142.251.153.119, 142.251.156.119, ...
```

**Client window:**
```
Enter domain name: www.google.com

DNS Resolution Result:
IP Address(es): 142.251.153.119, 142.251.156.119, 142.251.154.119,
                142.251.150.119, 142.251.157.119, 142.251.151.119,
                142.251.152.119, 142.251.155.119
```

### Test Results

| Domain | Result |
|---|---|
| www.google.com | 142.251.153.119, 142.251.156.119, ... (8 IPs resolved) |
| github.com | 4.187.247.160 |
| thisdomaindoesnotexist12345.com | Error: Domain name could not be resolved. |

### Screenshots
- `screenshot_vscode.png` — VS Code with both Python files open
- `screenshot_desktop.png` — Desktop showing client-server execution

---

## Conclusion

Both experiments were executed successfully in VS Code on Windows 11:

1. **Experiment 1:** All network diagnostic commands (`ipconfig`, `ipconfig /all`, `ping`, `nslookup`, `tracert`, `getmac`) ran successfully, confirming TCP/IP stack, gateway, external connectivity, DNS resolution, and routing are functional.

2. **Experiment 2:** The DNS client-server application using TCP sockets successfully resolved valid domains (`www.google.com`, `github.com`) and correctly returned an error for invalid domains.

---

## Experiment 3: Linux File & Directory Management Commands

**Aim:** To practice essential Linux commands for viewing system info, creating/managing files and directories, and reading file contents using a terminal (Bash).

**Environment:** Windows 11, Ubuntu/Linux terminal (Bash), user `anvesh`  
**Date:** 12 December 2026

### Commands Executed and Output

**1. `pwd` — Print working directory**
Shows the absolute path of the current directory.
```
anvesh@LAPTOP-P84RJHIP:~$ pwd
/home/anvesh
```

**2. `whoami` — Current logged-in user**
Displays the username of the current user.
```
anvesh@LAPTOP-P84RJHIP:~$ whoami
anvesh
```

**3. `date` — Current date and time**
Displays the system date and time.
```
anvesh@LAPTOP-P84RJHIP:~$ date
Sat Dec 12 08:51:32 UTC 2026
```

**4. `cal` — Calendar**
Displays the calendar for the current month (December 2026).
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

**5. `mkdir -p linux_practice` — Create directory**
Creates a new directory named `linux_practice`; `-p` creates parent directories as needed and does not error if the directory already exists.
```
anvesh@LAPTOP-P84RJHIP:~$ mkdir -p linux_practice
anvesh@LAPTOP-P84RJHIP:~$ cd linux_practice
```

**6. `echo "..." > file` — Create a file with content**
Writes the string "Hi, I am Anvesh" into a new file `anvesh.txt` (overwrites if it exists).
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ echo "Hi, I am Anvesh" > anvesh.txt
```

**7. `cat file` — Display file contents**
Prints the entire contents of `anvesh.txt` to the terminal.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ cat anvesh.txt
Hi, I am Anvesh
```

**8. `cp source destination` — Copy a file**
Copies `anvesh.txt` to a new file `copy.txt`.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ cp anvesh.txt copy.txt
```

**9. `mv source destination` — Rename / move a file**
Renames `copy.txt` to `renamed.txt`.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ mv copy.txt renamed.txt
```

**10. `touch file` — Create empty file / update timestamp**
Creates an empty file `second.txt` (or updates its timestamp if it exists).
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ touch second.txt
```

**11. `ls` — List directory contents**
Lists the files in the current directory: `anvesh.txt`, `renamed.txt`, `second.txt`.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ ls
anvesh.txt  renamed.txt  second.txt
```

**12. `ls -l` — Long listing**
Shows detailed file information: permissions, owner, group, size, modification date, and filename.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ ls -l
total 8
-rw-r--r-- 1 anvesh anvesh 16 Dec 12 08:51 anvesh.txt
-rw-r--r-- 1 anvesh anvesh 16 Dec 12 08:52 renamed.txt
-rw-r--r-- 1 anvesh anvesh  0 Dec 12 08:52 second.txt
```

**13. `ls -a` — List all files**
Shows all files including hidden ones (those starting with `.`).
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ ls -a
.  ..  anvesh.txt  renamed.txt  second.txt
```

**14. `head -n 1 file` — First line(s)**
Displays the first line of `anvesh.txt`.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ head -n 1 anvesh.txt
Hi, I am Anvesh
```

**15. `tail -n 1 file` — Last line(s)**
Displays the last line of `anvesh.txt`.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ tail -n 1 anvesh.txt
Hi, I am Anvesh
```

**16. `more file` — Paged file viewer**
Views `anvesh.txt` one screen/page at a time (forward-only scrolling).
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ more anvesh.txt
Hi, I am Anvesh
```

**17. `less file` — Interactive file viewer**
Views `anvesh.txt` with backward and forward navigation; faster than `more` for large files.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ less anvesh.txt
Hi, I am Anvesh
```

**18. `rm file` — Delete a file**
Removes (deletes) the file `second.txt`.
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ rm second.txt
```

### Final Directory State
After removing `second.txt`, the directory contains only:
```
anvesh@LAPTOP-P84RJHIP:~/linux_practice$ ls
anvesh.txt  renamed.txt
```

### Screenshot
- `screenshot_linux_commands.png` — Terminal session showing all the above Linux commands and their outputs.

### Summary Table

| Command | Purpose | Example from session |
|---|---|---|
| `pwd` | Print working directory | `/home/anvesh` |
| `whoami` | Show current user | `anvesh` |
| `date` | Show date/time | `Sat Dec 12 08:51:32 UTC 2026` |
| `cal` | Show calendar | December 2026 |
| `mkdir -p` | Create directory | `mkdir -p linux_practice` |
| `cd` | Change directory | `cd linux_practice` |
| `echo >` | Create file with text | `echo "Hi..." > anvesh.txt` |
| `cat` | Display file content | `cat anvesh.txt` |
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

---

## Conclusion

All three experiments were executed successfully:

1. **Experiment 1:** Network hardware identification and Windows troubleshooting commands (`ipconfig`, `ping`, `nslookup`, `tracert`, `getmac`) confirmed TCP/IP stack, gateway, DNS, and routing functionality.
2. **Experiment 2:** The DNS client-server TCP socket application resolved valid domains and reported errors for invalid domains.
3. **Experiment 3:** Linux file and directory commands (`pwd`, `whoami`, `date`, `cal`, `mkdir`, `cd`, `echo`, `cat`, `cp`, `mv`, `touch`, `ls`, `head`, `tail`, `more`, `less`, `rm`) were practiced successfully in a Bash terminal, covering system info, file creation, copying, renaming, listing, viewing, and deletion.
