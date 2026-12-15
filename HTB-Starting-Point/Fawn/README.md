# HTB Fawn – Machine Write-up

## 1. Lab Information
- **Platform:** Hack The Box
- **Machine Name:** Fawn
- **Difficulty:** Very Easy
- **Operating System:** Linux
- **Category:** Starting Point

## 2. Objective
To understand FTP service enumeration, identify an open FTP port, and practice basic file transfer protocol commands.

## 3. Tools Used
- Parrot OS
- Nmap
- FTP

## 4. Methodology

### Step 1: Connectivity Check
Command:
`ping -c 4 TARGET_IP`

Purpose:
To verify whether the target machine is reachable.

### Step 2: Port Scanning
Command:
`nmap -sV TARGET_IP`

Purpose:
To identify open ports and running services.

### Step 3: FTP Enumeration
FTP (File Transfer Protocol) is used to transfer files between systems.

### Step 4: File Access
Document the FTP login method, directory listing, and file retrieval performed during the lab.

## 5. Learning Outcomes
- Understood FTP service basics.
- Learned Nmap service detection.
- Practiced FTP commands.
- Learned basic file enumeration.

## 6. Conclusion
This lab helps develop practical knowledge of FTP enumeration and basic network service interaction.
