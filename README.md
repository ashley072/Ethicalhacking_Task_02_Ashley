
PART B

Total Open Ports: 2   
Port Numbers: 135, 445 
Services Running:   msrpc (Microsoft Remote Procedure Call) on Port 135   microsoft-ds (SMB - Server Message Block) on Port 445

--------------------------------------------------------------------------------
PART C: SERVICE VERSION DETECTION RESULTS

* Command Executed: nmap -sV localhost
* Target IP Address: 127.0.0.1
* Scan Duration: 7.84 seconds

Active Service Enumeration Table:
+-------------+--------------+----------------------+--------+
| Port Number | Service Name | Version Detected     | Status |
+-------------+--------------+----------------------+--------+
| 135/tcp     | msrpc        | Microsoft Windows RPC| Open   |
+-------------+--------------+----------------------+--------+
| 445/tcp     | microsoft-ds | Microsoft Windows SMB| Open   |
+-------------+--------------+----------------------+--------+

--------------------------------------------------------------------------------
PART D: OPERATING SYSTEM DETECTION RESULTS

* Command Executed: nmap -O localhost



1. Was the operating system detected?
   Yes, Nmap successfully performed OS detection by analyzing the TCP/IP stack behavior and packet responses from the open local ports.

2. Which OS was identified?
   The system was identified as: Microsoft Windows 10
   - OS Details: Microsoft Windows 10 1809 - 21H2
   - OS CPE Signature: cpe:/o:microsoft:windows_10

3. Why is OS detection useful during penetration testing?
   Operating system fingerprinting is a critical phase of the reconnaissance lifecycle. Identifying the underlying OS allows a penetration tester or security analyst to drastically narrow down the potential attack surface. By mapping open ports to software vulnerabilities that are specific to that exact OS architecture and kernel version, testers avoid deploying incompatible exploits. This ensures that post-exploitation planning and defensive remediation strategies are accurately tailored to the target system.

--------------------------------------------------------------------------------
PART E: COMMON PORT RESEARCH


This document breaks down the protocols, core engineering purposes, and primary security risks associated with standard network infrastructure ports[cite: 57, 58, 59, 60].

1. Port 20/21 (FTP) [cite: 46]
   - Protocol: File Transfer Protocol [cite: 46]
   - Purpose: Used for transferring files between a client and a server[cite: 59]. Port 21 handles commands and authentication, while Port 20 moves the actual data.
   - Common Security Risks: Transmits credentials and data in cleartext; highly vulnerable to packet sniffing, man-in-the-middle (MitM) attacks, and anonymous login exploits[cite: 60].

2. Port 22 (SSH) [cite: 47]
   - Protocol: Secure Shell [cite: 47]
   - Purpose: Provides secure, encrypted remote access to command-line interfaces on servers and network devices[cite: 59].
   - Common Security Risks: Prone to continuous automated brute-force credential attacks, credential stuffing, and exploitation if running outdated software versions[cite: 60].

3. Port 23 (Telnet) [cite: 48]
   - Protocol: Telnet [cite: 48]
   - Purpose: An older protocol used to provide text-based remote command-line access to legacy systems[cite: 59].
   - Common Security Risks: Completely unencrypted[cite: 60]. Usernames, passwords, and executed commands are sent in plain text, making them trivial to steal via network sniffing[cite: 60].

4. Port 25 (SMTP) [cite: 49]
   - Protocol: Simple Mail Transfer Protocol [cite: 49]
   - Purpose: Handles the routing and transmission of email traffic between mail servers across the internet[cite: 59].
   - Common Security Risks: Vulnerable to email spoofing, spam relaying misconfigurations, and user enumeration via administrative commands like VRFY or EXPN[cite: 60].

5. Port 53 (DNS) [cite: 50]
   - Protocol: Domain Name System [cite: 50]
   - Purpose: Resolves human-readable domain names (like google.com) into machine-routable IP addresses[cite: 59].
   - Common Security Risks: Heavily exploited in DNS amplification DDoS attacks, cache poisoning (spoofing DNS records), and unauthorized zone transfer leaks[cite: 60].

6. Port 80 (HTTP) [cite: 51]
   - Protocol: Hypertext Transfer Protocol [cite: 51]
   - Purpose: The foundational, unencrypted data transfer protocol used to serve standard web pages[cite: 59].
   - Common Security Risks: Traffic is entirely plain text[cite: 60]. Prone to session hijacking, credential sniffing, and exposure to standard web application exploits[cite: 60].

7. Port 110 (POP3) [cite: 52]
   - Protocol: Post Office Protocol version 3 [cite: 52]
   - Purpose: Used by email clients to download messages from a remote mail server down to a local device[cite: 59].
   - Common Security Risks: Transmits passwords and authentication tokens in cleartext over the wire unless explicitly wrapped in SSL/TLS encryption[cite: 60].

8. Port 143 (IMAP) [cite: 53]
   - Protocol: Internet Message Access Protocol [cite: 53]
   - Purpose: Allows email clients to view, organize, and manage messages directly on a remote email server while keeping them synchronized[cite: 59].
   - Common Security Risks: Transmits sensitive authentication details and message content in plain text by default if TLS layers are absent[cite: 60].

9. Port 443 (HTTPS) [cite: 54]
   - Protocol: Hypertext Transfer Protocol Secure [cite: 54]
   - Purpose: Encrypts HTTP web traffic utilizing SSL/TLS layers to provide secure, authenticated endpoints[cite: 59].
   - Common Security Risks: Generally secure, but becomes vulnerable if configuring weak or deprecated cryptographic ciphers, or failing to replace expired certificates[cite: 60].

10. Port 445 (SMB) [cite: 55]
    - Protocol: Server Message Block [cite: 55]
    - Purpose: Facilitates network file sharing, printer sharing, and inter-process communication (IPC) on Windows networks[cite: 59].
    - Common Security Risks: A massive target for dangerous remote code execution vulnerabilities (such as EternalBlue), NTLM relay attacks, and lateral movement[cite: 60].

11. Port 3389 (RDP) [cite: 56]
    - Protocol: Remote Desktop Protocol [cite: 56]
    - Purpose: Developed by Microsoft to provide users and administrators with a full graphical interface to connect to a remote computer[cite: 59].
    - Common Security Risks: Constantly targeted by automated brute-force attacks, credential stuffing, and critical wormable vulnerabilities (like BlueKeep)[cite: 60].

--------------------------------------------------------------------------------
PART F: SCAN ANALYSIS


1. Which services are currently running?
   Based on the local network reconnaissance results,
   - Microsoft Windows Remote Procedure Call (msrpc) on Port 135/tcp.
   - Microsoft Directory Services / Server Message Block (microsoft-ds / SMB) on Port 445/tcp.

2. Are all open ports necessary?
   No, they are not strictly necessary depending on the operational context of this machine. If this computer is operating as an isolated, standalone client asset that does not participate in a local Windows Domain Controller environment or handle network file/printer sharing, these services are technically non-essential and expand the local attack surface.

3. Which services could become security risks if misconfigured?
   Port 445 (SMB) poses the highest immediate security risk if it is misconfigured, left unmonitored, or exposed to untrusted networks. Historically, the SMB protocol has been targeted heavily by critical network vulnerabilities (such as the EternalBlue exploit used in WannaCry ransomware attacks). If it utilizes weak authentication frameworks or allows null sessions, a malicious actor could achieve unauthorized lateral movement or remote code execution.

4. Which port would you disable if it wasn't required?
   I would disable or strictly firewall Port 445 (SMB) if network file and print sharing capabilities are not explicitly required by the user. Closing this endpoint eliminates a major, high-value exploitation vector entirely.

--------------------------------------------------------------------------------
PART G: SCAN REPORT SUMMARY

* Scan Date: June 27, 2026
* Target System: localhost (127.0.0.1)
* Commands Used: 
  - nmap localhost
  - nmap -sV localhost
  - nmap -O localhost
* Open Ports: 135/tcp, 445/tcp
* Running Services: msrpc (Microsoft Windows RPC), microsoft-ds (Microsoft Windows SMB)
* Operating System: Microsoft Windows 10 (Builds 1809 - 21H2)

Observations:
1. Local reconnaissance confirmed that the target host is actively exposing two network endpoints (Ports 135 and 445) on its loopback interface.
2. Active service probing successfully fingerprinting the specific underlying application types without causing any system instability, verifying that standard infrastructure daemons are handling communication requests.

Recommendations:
1. Implement localized endpoint hardening by configuring the Windows Advanced Firewall to restrict or block inbound traffic on ports 135 and 445 from public or untrusted network interfaces.
2. Conduct regular vulnerability sweeps and keep the operating system up to date to ensure critical patches are continuously applied to core SMB and RPC components.

