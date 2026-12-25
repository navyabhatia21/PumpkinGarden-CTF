# 02 – Network Reconnaissance Using Nmap

## 1. Objective

The first technical step in the PumpkinGarden CTF was network reconnaissance.

Before attempting to access the target machine, I needed to understand what services were running on it and which network ports were open.

The purpose of this stage was to:
- Identify open ports on the target machine.
- Discover the services running on those ports.
- Identify service versions where possible.
- Find potential entry points for further investigation.

For this purpose, I used Nmap.

---

## 2. What is Nmap?

Nmap stands for **Network Mapper**.

It is an open-source network scanning tool used by cybersecurity professionals for network discovery and security auditing.

Nmap helps identify:
- Devices connected to a network.
- Open and closed ports.
- Services running on open ports.
- Service version information.
- Additional information through its scripting engine.

In penetration testing, Nmap is commonly used during the reconnaissance and enumeration stages.

### Why did I use Nmap?

I needed to understand what was accessible on the PumpkinGarden machine before investigating individual services.

Instead of randomly trying different connections, Nmap helped me identify which services were available.

---

## 3. Identifying the Target IP Address

The target machine's IP address was:

```text
192.168.56.107
```

### What is an IP address?

IP stands for Internet Protocol.

An IP address is a numerical address assigned to a device on a network. It allows devices to identify and communicate with one another.

In this investigation:

- Kali Linux was my attacking machine.
- PumpkinGarden was my target machine.
- `192.168.56.107` was the target machine's IP address.

I used this address to direct my network scan towards PumpkinGarden.

---

## 4. Nmap Command Executed

The following command was executed in the Kali Linux terminal:

```bash
sudo nmap -sC -sV -p- 192.168.56.107
```

This command scanned all TCP ports on the target machine, attempted to identify running service versions and executed Nmap's default scripting checks.

---

## 5. Breaking Down the Command

Understanding the command is important because every component has a specific purpose.

### A. `sudo`

**Meaning:** Superuser Do.

`sudo` allows an authorized user to execute a command with elevated privileges.

Why was it used?

Some network scanning operations require additional privileges. Running Nmap through sudo allows it to use privileged scanning capabilities where supported.

Without sudo, Nmap may use different scanning methods depending on the user's permissions.

### B. `nmap`

This is the actual command that starts the Nmap network scanning tool.

It tells Kali Linux that I want to perform a network scan.

### C. `-sC`

This option runs Nmap's default set of NSE scripts.

NSE stands for **Nmap Scripting Engine**.

The scripting engine allows Nmap to perform additional checks against discovered services.

The default scripts can help gather information such as:
- Service configuration details.
- Available service capabilities.
- Certain common security-related information.

Why was it used?

A basic port scan tells us which ports are open. Default scripts can provide additional information about the services running on those ports.

### D. `-sV`

This option enables service version detection.

It attempts to identify the software and version running behind an open port.

For example, it can help determine whether a port is running:
- An FTP server.
- An Apache web server.
- An SSH service.

Why was it used?

Knowing the service version gives us more context about the target system and helps determine what further investigation may be relevant.

### E. `-p-`

This option tells Nmap to scan all TCP ports from 1 to 65535.

Breaking it down:

- `-p` means specify which ports to scan.
- `-` means the complete port range rather than a specific selection.

Why was it used?

A basic Nmap scan commonly checks a selection of popular ports. Using `-p-` expands the scan to all TCP ports, helping identify services running on non-standard ports.

This was particularly useful because the PumpkinGarden machine used non-standard ports for HTTP and SSH.

### F. `192.168.56.107`

This is the IP address of the target machine.

It tells Nmap which machine to scan.

---

## 6. Understanding the Scan Output

After executing the command, Nmap returned information about the target machine.

The important findings from my actual screenshot are documented below.

### A. Host Status

The output indicated:

```text
Host is up
```

Meaning:

The target machine was reachable and responding to the network scan.

This confirmed that PumpkinGarden was active and available for further investigation.

### B. Open Ports and Services

The scan identified three important open TCP ports.

| Port | State | Service |
|---|---|---|
| 21/tcp | Open | FTP |
| 1515/tcp | Open | HTTP |
| 3535/tcp | Open | SSH |

Let's understand each result.

### Port 21 – FTP

```text
21/tcp open ftp
```

**What does this mean?**

- `21` is the port number.
- `tcp` indicates the Transmission Control Protocol.
- `open` means the port is accepting connections.
- `ftp` identifies the File Transfer Protocol service.

The scan also indicated that the FTP service was running vsftpd.

**Why was this important?**

FTP is used to transfer files between computers.

An accessible FTP service gave me an opportunity to investigate whether the server allowed file access.

This led to the next stage: FTP enumeration.

### Port 1515 – HTTP

```text
1515/tcp open http
```

**What does this mean?**

- `1515` is the port number.
- `tcp` indicates the transport protocol.
- `open` means the service was accepting connections.
- `http` identifies the HyperText Transfer Protocol service.

The scan identified:

```text
Apache httpd 2.4.7 (Ubuntu)
```

It also revealed the HTTP page title:

```text
Mission-Pumpkin
```

**What is Apache?**

Apache HTTP Server is software used to host and deliver webpages to users.

**Why was this important?**

The discovery of an HTTP service indicated that the target machine was hosting a website.

This provided another area to investigate.

I later used curl and Firefox to explore the website and discover additional information.

### Port 3535 – SSH

```text
3535/tcp open ssh
```

**What does this mean?**

- `3535` is the port number.
- `tcp` indicates the transport protocol.
- `open` means the port was accepting connections.
- `ssh` identifies the Secure Shell service.

The scan identified an OpenSSH service.

**What is SSH?**

SSH stands for Secure Shell.

It is a network protocol used to establish encrypted remote connections to another computer.

**Why was this important?**

SSH provided a potential way to access the target machine remotely.

SSH commonly uses port 22, but PumpkinGarden was configured to use port 3535.

I recorded this port because I would need it when connecting to the machine later.

---

## 7. What is a Port?

A port is a logical communication endpoint used by applications and services on a computer.

Different services can use different port numbers to communicate over a network.

Some commonly known ports are:

| Port | Common service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

In this challenge, the target used ports 1515 and 3535 instead of the commonly associated HTTP and SSH ports.

This demonstrated that services do not always have to run on their default ports.

---

## 8. Understanding TCP

TCP stands for **Transmission Control Protocol**.

It is a transport-layer protocol that establishes a connection between communicating devices and provides reliable, ordered data delivery.

In my Nmap output, the suffix `/tcp` indicated that the discovered ports were TCP ports.

For example:

```text
21/tcp
```

This means TCP port 21.

---

## 9. Why Was This Step Necessary?

This scan was important because it helped establish a direction for the investigation.

Before scanning, I did not know which services were available on the target machine.

After scanning, I had identified three services:

1. FTP – Potential file access.
2. HTTP – A website that could be investigated.
3. SSH – A remote login service.

Each discovery suggested a different path for further enumeration.

Rather than attempting random commands, I could now investigate each exposed service systematically.

---

## 10. Key Findings

The Nmap scan provided the following information:

| Finding | Observation |
|---|---|
| Target IP | 192.168.56.107 |
| Host status | Up |
| FTP port | 21 |
| HTTP port | 1515 |
| SSH port | 3535 |
| FTP software | vsftpd |
| Web server | Apache 2.4.7 (Ubuntu) |
| SSH software | OpenSSH |

The scan completed successfully and reported that one host was scanned.

---

## 11. Cybersecurity Concepts Learned

Through this step, I learned:

- **Network reconnaissance:** Gathering information about a target before further investigation.
- **Port scanning:** Identifying open communication ports.
- **Service detection:** Identifying services running on discovered ports.
- **Version detection:** Attempting to identify the software versions of services.
- **Nmap scripting:** Using automated scripts to collect additional service information.
- **TCP:** Understanding the transport protocol used by the scanned ports.
- **Non-standard ports:** Understanding that services can operate on ports other than their common defaults.

---

## 12. Conclusion

The initial Nmap scan was an important step in the PumpkinGarden investigation.

It confirmed that the target machine was active and identified three accessible services: FTP, HTTP and SSH.

These findings provided the foundation for the next stages of the challenge.

The most important lesson was that reconnaissance helps a security analyst understand the target before deciding where and how to investigate further.

**Next Step:** FTP Enumeration – Investigating anonymous access and discovering files on the target machine.

## 13. Evidence – Actual Nmap Scan

The following screenshot shows the Nmap command executed in Kali Linux and the results obtained during the investigation.

![Nmap Scan](../screenshots/02-nmap-scan.png)
