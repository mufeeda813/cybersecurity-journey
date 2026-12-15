# HTB Meow – Machine Write-up

## 1. Lab Information
- **Platform:** Hack The Box
- **Machine Name:** Meow
- **Difficulty:** Very Easy
- **Operating System:** Linux
- **Category:** Starting Point

## 2. Objective
The objective of this lab was to understand basic network scanning, port identification, Telnet service enumeration, and Linux command-line navigation.

## 3. Tools Used
- Parrot OS
- Nmap
- Ping
- Telnet

## 4. Methodology

### Step 1: Connectivity Check
Command:
`ping -c 4 10.129.72.156`

**Purpose:**
To check whether the target machine is reachable over the network.

**Result:**
4 packets transmitted, 4 received, 0% packet loss.

### Step 2: Port Scanning
Command:
`nmap -sV 10.129.72.156`

**Purpose:**
To identify open ports and detect the services running on the target.

**Result:**
- Port: 23/tcp
- Service: Telnet
- Version: Linux telnetd

### Step 3: Telnet Connection
Command:
`telnet 10.129.72.156 23`

**Purpose:**
To connect to the Telnet service running on the target machine.

**Result:**
Successfully connected to the Meow machine.

### Step 4: Linux Enumeration

Commands:
- `pwd` – Displays the current working directory.
- `ls` – Lists files and directories.
- `cat flag.txt` – Displays the contents of the flag file.

**Result:**
Successfully accessed the root directory and located the flag file.

## 5. Learning Outcomes
- Understood basic network connectivity testing.
- Learned Nmap service version detection.
- Identified an open Telnet port.
- Practiced connecting to a remote service.
- Learned basic Linux commands.
- Successfully completed the Meow machine.

## 6. Conclusion
Successfully completed the HTB Meow machine and gained practical experience in basic network scanning, service enumeration, Telnet connectivity, and Linux commands.

