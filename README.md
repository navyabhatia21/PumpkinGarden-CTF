# 🎃 PumpkinGarden CTF – Complete Walkthrough

## 1. Introduction

PumpkinGarden is a beginner-level Capture The Flag (CTF) cybersecurity challenge designed to introduce fundamental Linux security, network reconnaissance, service enumeration and privilege escalation concepts.

In this challenge, I used Kali Linux to investigate a target virtual machine named PumpkinGarden.

The objective was to explore the target machine, identify exposed services, discover hidden information, obtain access to different user accounts and investigate the permissions required to retrieve the final challenge key.

This repository documents my complete investigation, including the commands used, explanations of their syntax, observations, findings and the purpose behind every step.

**The aim is not just to show which commands were executed, but also to explain why they were executed and what their results mean.**

---

## 2. Objectives

The main objectives of this CTF were:

- Understand network reconnaissance.
- Identify open ports and running services.
- Explore FTP services and anonymous access.
- Investigate web servers and discover hidden directories.
- Understand information disclosure.
- Decode Base64-encoded information.
- Establish remote connections using SSH.
- Explore Linux files, directories and user accounts.
- Understand Linux permissions and sudo privileges.
- Investigate privilege escalation.
- Retrieve the final challenge key.

---

## 3. Lab Environment

The challenge was performed in a virtualized environment.

| Component | Details |
|---|---|
| Attacking machine | Kali Linux |
| Target machine | PumpkinGarden |
| Virtualization software | Oracle VirtualBox |
| Target IP address | 192.168.56.107 |
| FTP port | 21 |
| Web server port | 1515 |
| SSH port | 3535 |

### Network Setup

Kali Linux was used as the attacking machine, while PumpkinGarden was the target machine.

The target IP address was identified as:

`192.168.56.107`

All testing was conducted within the intentionally vulnerable CTF lab environment.

---

## 4. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Linux-based penetration testing environment |
| Nmap | Network scanning and service identification |
| FTP | Accessing and downloading files from the FTP server |
| curl | Communicating with the web server through the command line |
| Firefox | Exploring the target website |
| SSH | Establishing remote connections |
| Linux Terminal | Executing commands and investigating the target |
| Base64 | Decoding encoded information |
| Oracle VirtualBox | Running the virtual machines |

---

## 5. Methodology

The investigation followed a systematic approach.

### Phase 1: Network Reconnaissance
Identifying the target machine, scanning its ports and discovering available services.

### Phase 2: FTP Enumeration
Investigating the FTP service, checking anonymous access and downloading available files.

### Phase 3: Web Enumeration
Exploring the HTTP service, inspecting webpage source code and identifying exposed directories and files.

### Phase 4: Information Discovery
Locating the hidden clue and understanding how Base64 encoding was used.

### Phase 5: SSH Authentication
Using the discovered information to investigate remote access to the target machine.

### Phase 6: Linux Enumeration
Exploring user directories, hidden files, notes and account permissions.

### Phase 7: Privilege Escalation
Investigating sudo permissions and the access available to different user accounts.

### Phase 8: Final Key Retrieval
Accessing the challenge's final key file through the permitted command.

---

## 6. Investigation Findings

During the initial network scan, three important services were identified.

| Port | Service | Observation |
|---|---|---|
| 21 | FTP | Anonymous FTP access was available |
| 1515 | HTTP | Apache web server was running |
| 3535 | SSH | Remote SSH access was available |

Further investigation revealed:

- An accessible FTP file named `note.txt`.
- A web directory containing publicly listed files.
- A directory named `hidden_secret`.
- A file named `clue.txt`.
- Base64-encoded information.
- Remote access to the `scarecrow` account.
- A note directing the investigation towards `goblin` and `LordPumpkin`.
- Sudo permission differences between user accounts.
- A final key file located at `/root/PumpkinGarden_Key`.

---

## 7. Important Cybersecurity Concepts Learned

This challenge provided practical exposure to the following concepts:

**Network Reconnaissance:** Gathering information about a target system before further investigation.

**Port Scanning:** Identifying which communication ports are open on a machine.

**Service Enumeration:** Discovering the services and versions running on exposed ports.

**Anonymous FTP:** Understanding how improperly restricted file-transfer access can expose information.

**Information Disclosure:** Identifying sensitive or useful information exposed through publicly accessible files and directories.

**Base64 Encoding:** Understanding how encoded information can be converted back into readable text.

**SSH Authentication:** Learning how remote Linux access works.

**Linux Enumeration:** Investigating files, directories, users and permissions.

**Privilege Escalation:** Understanding how permissions can allow an account to perform actions with higher privileges.

**Sudo Permissions:** Learning how Linux controls which commands users can execute with elevated privileges.

---

## 8. Repository Structure

This repository is divided into individual sections so that each stage of the investigation can be understood independently.

1. Introduction and lab setup
2. Network reconnaissance using Nmap
3. FTP enumeration
4. Web server enumeration
5. Base64 decoding
6. SSH access
7. Linux enumeration
8. Sudo permissions and privilege escalation
9. Final key retrieval

Each section will include:

- Objective of the step.
- Explanation of the underlying concept.
- Exact command used.
- Detailed explanation of every command component.
- Reason for executing the command.
- Actual observations and output.
- Interpretation of the findings.
- Relevant screenshots.
- Key takeaways.

---

## 9. Conclusion

PumpkinGarden was a valuable hands-on learning experience that helped me understand how different Linux and network security concepts work together during a security investigation.

One of the most important lessons from this challenge was that successful security enumeration requires more than simply running tools. It involves understanding the information returned by each tool, identifying useful clues and using those findings to decide the next investigative step.

This project strengthened my understanding of Linux fundamentals, network services, remote authentication, file permissions and privilege escalation.

**This repository serves as a detailed record of my practical learning and investigation process.**

---

**Disclaimer:** This walkthrough documents an educational CTF exercise conducted in an isolated, intentionally vulnerable virtual lab. All testing was performed for learning and cybersecurity practice.
