# 🎃 PumpkinGarden CTF – Introduction

## 1. What is a CTF?

CTF stands for **Capture The Flag**.

It is a cybersecurity challenge in which participants investigate a computer system, solve security-related problems and retrieve hidden pieces of information called flags.

CTF challenges are designed to help learners understand practical cybersecurity concepts in a controlled environment.

They commonly involve:
- Network reconnaissance
- Vulnerability identification
- Web application security
- Linux fundamentals
- File and permission analysis
- Password and credential discovery
- Privilege escalation

The objective is to understand how systems work, identify security weaknesses and solve challenges using technical knowledge.

## 2. What is PumpkinGarden?

PumpkinGarden is the target machine used in this CTF exercise.

The challenge involved investigating a Linux-based system to discover information exposed through different services and eventually retrieve a protected key.

Instead of directly accessing the final objective, I had to follow several clues and investigate the machine step by step.

The investigation involved:
1. Identifying the target machine.
2. Scanning its network ports.
3. Investigating FTP and HTTP services.
4. Discovering hidden files and information.
5. Decoding Base64-encoded data.
6. Establishing SSH connections.
7. Investigating Linux users and permissions.
8. Examining sudo permissions.
9. Retrieving the final challenge key.

## 3. What is Kali Linux?

Kali Linux is a Debian-based Linux distribution designed for penetration testing, security research and digital forensics.

It includes many security tools that help professionals investigate systems and understand potential vulnerabilities.

In this challenge, Kali Linux was used as the attacking machine.

An attacking machine is the computer from which security testing commands are executed against the target.

Some of the tools used in this investigation were:

- Nmap – Network scanning.
- FTP – File transfer and server access.
- curl – Communicating with web servers.
- SSH – Remote system access.
- Linux Terminal – Executing commands.

## 4. Understanding the Target Machine

A target machine is the system being investigated during a security assessment.

In this challenge, PumpkinGarden was the target.

The target machine was running inside Oracle VirtualBox, which allowed it to operate as a virtual computer.

A virtual machine (VM) is a software-based computer that runs an operating system independently of the host computer.

Virtual machines are useful for cybersecurity practice because they allow security testing in an isolated laboratory environment.

## 5. Understanding the Network Setup

The target machine had the following IP address:

`192.168.56.107`

### What is an IP address?

IP stands for Internet Protocol.

An IP address is a numerical address assigned to a device on a network. It helps devices identify and communicate with one another.

In this investigation, the IP address was used to identify and communicate with the PumpkinGarden target machine.

### Breaking down the IP address

`192.168.56.107`

An IPv4 address consists of four numerical sections separated by dots.

Each section is called an octet.

The four octets in this address are:

- 192
- 168
- 56
- 107

Each octet can contain a value from 0 to 255.

The address belongs to the private IPv4 address range `192.168.0.0/16`, which is commonly used in private networks and virtual lab environments.

## 6. What is Reconnaissance?

Reconnaissance is the process of gathering information about a target before conducting further security testing.

It is an important initial stage of a penetration test.

During reconnaissance, security professionals try to understand:

- Which devices are available on the network?
- Which ports are open?
- Which services are running?
- Which service versions are being used?
- What information is publicly accessible?

In this challenge, Nmap was used to perform network reconnaissance.

## 7. Project Scope

The investigation was restricted to the intentionally vulnerable PumpkinGarden virtual machine.

The purpose was educational: to understand network services, Linux access, security misconfigurations and privilege escalation in a controlled environment.

## 8. Learning Objectives

After completing this challenge, the important learning objectives were:

- Understanding the basic structure of a CTF.
- Becoming familiar with Kali Linux.
- Understanding virtual machines and target systems.
- Learning the purpose of IP addresses.
- Understanding reconnaissance.
- Developing a systematic approach to security investigation.

---

**Next Stage:** Network Reconnaissance using Nmap.
