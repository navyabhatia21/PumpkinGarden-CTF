# 🎃 PumpkinGarden CTF – Complete Walkthrough

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue)
![Type](https://img.shields.io/badge/Project-CTF-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 About the Project

This repository documents my hands-on experience solving the **PumpkinGarden Capture The Flag (CTF)** challenge.

The challenge involved investigating a target machine, identifying exposed services, discovering hidden information, decoding credentials, obtaining remote access, exploring Linux user permissions and retrieving a root-owned challenge key.

Rather than documenting only the commands and their outputs, I have explained the purpose of each command, the meaning of its individual components, the reason for executing it and the security concepts involved.

The aim of this repository is to make the entire investigation understandable, especially for beginners learning Linux, networking and penetration testing fundamentals.

## 🎯 Objectives

- Perform network reconnaissance and identify exposed services.
- Investigate FTP and HTTP services.
- Discover hidden directories and files.
- Understand Base64 encoding and decoding.
- Establish remote connections using SSH.
- Explore Linux users, files and permissions.
- Investigate sudo privileges.
- Understand privilege escalation concepts.
- Retrieve the final challenge key.

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Operating system used for the investigation. |
| Nmap | Network scanning and service enumeration. |
| FTP | Investigating the target's file transfer service. |
| HTTP | Accessing and investigating the target's web service. |
| curl | Sending HTTP requests from the terminal. |
| Base64 | Decoding encoded information. |
| SSH | Establishing remote connections. |
| Linux Terminal | Executing commands and exploring the target. |
| sudo | Investigating and using authorized elevated privileges. |

## 🧪 Methodology

The investigation followed a systematic approach:

1. **Reconnaissance:** Identifying the target and gathering initial information.
2. **Port Scanning:** Discovering open ports and running services using Nmap.
3. **FTP Enumeration:** Investigating the exposed FTP service.
4. **Web Enumeration:** Exploring the web application and discovering hidden directories.
5. **Information Discovery:** Finding and decoding hidden information using Base64.
6. **Initial Access:** Connecting to the target through SSH.
7. **Linux Enumeration:** Exploring files, directories and user information.
8. **Privilege Investigation:** Accessing the goblin account and examining sudo permissions.
9. **Final Objective:** Retrieving the root-owned PumpkinGarden challenge key.

## 📚 Detailed Walkthrough

Each stage has its own documentation file containing explanations, commands, observations, screenshots and security lessons.

| No. | Investigation | Documentation |
|---|---|---|
| 01 | Introduction and Lab Setup | [01 – Introduction](01-Introduction/) |
| 02 | Nmap Scanning | [02 – Nmap Scanning](02-Nmap-Scanning/) |
| 03 | FTP Enumeration | [03 – FTP Enumeration](03-FTP-Enumeration/) |
| 04 | Web Enumeration | [04 – Web Enumeration](04-Web-Enumeration/) |
| 05 | Hidden Clue and Base64 Decoding | [05 – Base64 Decoding](05-Base64-Decoding/) |
| 06 | SSH Access | [06 – SSH Access](06-SSH-Access/) |
| 07 | Linux Enumeration | [07 – Linux Enumeration](07-Linux-Enumeration/) |
| 08 | Goblin Access and Sudo Enumeration | [08 – Goblin Access](08-Goblin-Access/) |
| 09 | Final Key Retrieval | [09 – Final Key](09-Final-Key/) |

## 📸 Screenshots and Evidence

Screenshots have been included throughout the individual investigation documents to demonstrate the commands executed and their corresponding outputs.

The evidence folder contains terminal outputs, service enumeration results, discovered clues and important stages of the investigation.

[View Screenshots](screenshots/)

Sensitive credentials and challenge secrets should be redacted before public distribution.

## 💡 Key Concepts Learned

Through this challenge, I developed a practical understanding of:

### Networking
- IP addresses and ports.
- TCP services.
- Network reconnaissance.
- Port and service enumeration.

### Linux
- Linux terminal commands.
- File and directory structures.
- Hidden files.
- File ownership and permissions.
- Linux user accounts.
- Root and regular-user privileges.

### Web and FTP Enumeration
- HTTP requests.
- Directory discovery.
- FTP service investigation.
- Information disclosure.

### Authentication and Privileges
- Base64 encoding and decoding.
- SSH authentication.
- Host-key fingerprints.
- Sudo permissions.
- Privilege escalation concepts.
- Principle of least privilege.

## 🔐 Security Observations

The challenge demonstrated several important security lessons:

- Sensitive information should not be exposed through publicly accessible files.
- Base64 encoding does not provide encryption or confidentiality.
- SSH host identities should be verified.
- Linux file permissions should be configured carefully.
- Excessive sudo permissions can introduce serious security risks.
- Administrative privileges should follow the principle of least privilege.
- Credentials and sensitive files must be protected.

## 📖 Learning Outcome

This challenge helped me understand how individual security concepts connect during a practical investigation.

I learned that successful enumeration is not simply about executing commands. It involves understanding the information returned, interpreting the results and deciding what to investigate next.

The project also improved my ability to document technical procedures, explain command-line operations and maintain evidence throughout an investigation.

## 🏁 Conclusion

Completing PumpkinGarden was a valuable hands-on learning experience.

From initial reconnaissance to final key retrieval, I worked through multiple stages involving networking, service enumeration, information discovery, Linux administration and privilege investigation.

This repository represents my learning process and serves as a reference for understanding the techniques and concepts involved in the challenge.

**Status: Completed 🎃**

---

*Disclaimer: This repository documents an educational CTF exercise performed in an authorized lab environment. All techniques are presented for learning and cybersecurity awareness.*
