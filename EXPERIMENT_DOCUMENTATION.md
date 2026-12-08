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
