# HTB - Meow

## 1. Lab Information

- Platform: Hack The Box
- Machine: Meow
- Difficulty: Very Easy
- Operating System: Linux
- Status: Completed

## 2. Objective

To understand basic network connectivity, port scanning, service detection, and remote access using Telnet.

## 3. Tools Used

- Parrot OS
- Ping
- Nmap
- Telnet

## 4. Methodology

### Step 1: Network Connectivity Test

Command:

`ping -c 4 10.129.72.156`

Purpose:
- Checks whether the target machine is reachable.
- Sends 4 ICMP echo requests.
- Displays packet loss and response time.

Result:
- 4 packets transmitted.
- 4 packets received.
- 0% packet loss.

### Step 2: Port Scanning

Command:

`nmap -sV 10.129.72.156`

Purpose:
- Scans the target for open ports.
- Identifies running services and their versions.

Result:
- Port 23/tcp was found open.
- Service: Telnet.
- Operating System: Linux.

### Step 3: Telnet Connection

Command:

`telnet 10.129.72.156 23`

Purpose:
- Connects to the target through Telnet.
- Port 23 is the default Telnet port.

Result:
- Successfully connected to the Meow machine.

### Step 4: Linux Enumeration

Commands:

`pwd`

Purpose:
- Displays the current working directory.

`ls`

Purpose:
- Lists files and directories.

Result:
- Found flag.txt in the current directory.

### Step 5: File Reading

Command:

`cat flag.txt`

Purpose:
- Displays the contents of a text file.

Result:
- Successfully accessed the lab flag.

## 5. What I Learned

- Network connectivity testing using Ping.
- Port scanning using Nmap.
- Service identification.
- Telnet remote access.
- Basic Linux commands.
- File enumeration and reading.

## 6. Conclusion

Successfully completed the HTB Meow machine and gained practical knowledge of basic network scanning, Telnet, and Linux fundamentals.
