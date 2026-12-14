# PumpkinGarden CTF – Linux Privilege Escalation Walkthrough

## 1. Project Overview

**Challenge:** PumpkinGarden (Mission-Pumpkin)  
**Difficulty:** Beginner  
**Platform:** VirtualBox  
**Attacker Machine:** Kali Linux  
**Target Machine:** Mission-Pumpkin  
**Tools Used:** Nmap, FTP, cURL, SSH, Linux commands, Base64

### Objective

The objective of this Capture The Flag (CTF) challenge was to enumerate a target Linux machine, discover exposed services, investigate available files, obtain SSH access and explore privilege escalation opportunities to retrieve the final challenge key.

This walkthrough documents the commands used, their purpose, observations and the investigation process.

**Note:** This activity was performed in an isolated, intentionally vulnerable CTF lab environment.

---

## 2. Lab Setup and Target Identification

The target machine was running inside Oracle VirtualBox.

Target IP address:

`192.168.56.107`

The Kali Linux machine was used as the attacking machine.

### Step 1: Network Scanning with Nmap

**Command:**

```bash
sudo nmap -sC -sV -p- 192.168.56.107
```

**Explanation:**

- `sudo`: Runs Nmap with administrative privileges.
- `nmap`: Network scanning and enumeration tool.
- `-sC`: Runs Nmap's default script set.
- `-sV`: Detects service versions running on open ports.
- `-p-`: Scans all TCP ports.
- `192.168.56.107`: IP address of the target machine.

**Why did I use this command?**

I started with a full TCP port scan to identify which services were exposed by the target machine.

**Observations:**

The scan identified the following interesting services:

- Port 21 – FTP
- Port 1515 – HTTP
- Port 3535 – SSH

These services provided possible entry points for further enumeration.

**Screenshot:** `Screenshots/01-nmap-scan.png`

---

## 3. FTP Enumeration and Anonymous Access

### Step 2: Connecting to the FTP Service

**Command:**

```bash
ftp 192.168.56.107
```

**Explanation:**

- `ftp`: Starts the FTP client.
- `192.168.56.107`: Connects to the target's FTP service.

During the connection, I discovered that anonymous FTP access was available.

I used the anonymous username to log in.

**Why is this important?**

Anonymous FTP access can expose files without requiring a normal user account. This can provide useful information during reconnaissance.

### Step 3: Downloading the Available File

**Command:**

```bash
get note.txt
```

**Explanation:**

- `get`: Downloads a file from the FTP server.
- `note.txt`: The file I wanted to retrieve.

After downloading the file, I exited FTP.

```bash
ftp> quit
```

### Step 4: Reading the Downloaded File

**Command:**

```bash
cat note.txt
```

**Explanation:**

- `cat`: Displays the contents of a file.
- `note.txt`: The downloaded file.

**Observation:**

The note contained a clue directing me to look for a route map to PumpkinGarden.

This suggested that I needed to investigate the web service further.

**Screenshot:** `Screenshots/02-ftp-access.png`

---

## 4. Web Enumeration

### Step 5: Inspecting the HTTP Service

**Command:**

```bash
curl http://192.168.56.107:1515/
```

**Explanation:**

- `curl`: Makes HTTP requests from the terminal.
- `http://`: Specifies the HTTP protocol.
- `192.168.56.107`: Target IP.
- `1515`: HTTP service port.
- `/`: Requests the website's root page.

**Why did I use curl?**

I wanted to inspect the HTTP response and the HTML source code rather than only viewing the webpage in a browser.

**Observation:**

The website contained a clue about finding the route map to PumpkinGarden somewhere under the hood.

### Step 6: Inspecting the Web Directory

I opened the following URL in the browser:

```text
http://192.168.56.107:1515/img/
```

The directory listing revealed several files and a directory named:

```text
hidden_secret/
```

I then investigated:

```text
http://192.168.56.107:1515/img/hidden_secret/
```

Inside this directory, I discovered:

```text
clue.txt
```

**Why is directory enumeration important?**

Web servers sometimes expose directory listings containing files and folders that are not linked directly from the main webpage.

These resources may contain clues or other useful information.

### Step 7: Retrieving and Decoding the Clue

I opened the discovered `clue.txt` file and found an encoded string.

I used Base64 decoding to understand its contents.

**Command:**

```bash
echo 'BASE64_ENCODED_TEXT' | base64 -d
```

**Explanation:**

- `echo`: Prints the supplied text.
- `|`: Sends the output of one command to another command.
- `base64`: Base64 encoding and decoding utility.
- `-d`: Decodes Base64 input.

**Observation:**

The decoded clue provided information that helped me identify the next SSH investigation step.

**Screenshot:** `Screenshots/03-web-enumeration.png`

---

## 5. SSH Access and User Enumeration

### Step 8: Connecting Through SSH

The challenge revealed SSH access on port 3535.

**Command:**

```bash
ssh scarecrow@192.168.56.107 -p 3535
```

**Explanation:**

- `ssh`: Secure Shell client.
- `scarecrow`: Username.
- `192.168.56.107`: Target machine IP.
- `-p 3535`: Specifies the non-default SSH port.

After authentication, I gained access to the target as the `scarecrow` user.

### Step 9: Listing Hidden and Normal Files

**Command:**

```bash
ls -la
```

**Explanation:**

- `ls`: Lists files and directories.
- `-l`: Displays detailed information such as permissions and ownership.
- `-a`: Includes hidden files.

This helped me inspect the user's home directory, including hidden configuration files.

### Step 10: Checking Sudo Permissions

**Command:**

```bash
sudo -l
```

**Explanation:**

- `sudo`: Runs commands with elevated privileges when authorized.
- `-l`: Lists the commands the current user is allowed to run using sudo.

**Observation:**

The `scarecrow` account was not permitted to execute sudo commands.

This indicated that I needed to investigate another account or privilege path.

**Screenshot:** `Screenshots/04-ssh-scarecrow.png`

---

## 6. Investigating the Second User

### Step 11: Reading the Note

**Command:**

```bash
cat note.txt
```

The note contained another clue mentioning the `goblin` user and a secret key associated with the `LordPumpkin` root user.

This provided a direction for further investigation.

### Step 12: Connecting as Goblin

**Command:**

```bash
ssh goblin@192.168.56.107 -p 3535
```

**Explanation:**

This command establishes an SSH connection using the `goblin` username on port 3535.

After successful authentication, I accessed the target as the `goblin` user.

### Step 13: Checking Goblin's Sudo Permissions

**Command:**

```bash
sudo -l
```

**Observation:**

The output showed that `goblin` had broad sudo permissions, with an exception for `/bin/su`.

This was an important discovery because it revealed that the second user had privileges that the first user did not have.

**Screenshot:** `Screenshots/05-ssh-goblin-sudo.png`

---

## 7. Retrieving the Final Challenge Key

### Step 14: Accessing the Challenge Key File

**Command:**

```bash
sudo cat /root/PumpkinGarden_Key
```

**Explanation:**

- `sudo`: Executes the command with authorized elevated privileges.
- `cat`: Displays the contents of a file.
- `/root/`: Refers to the root user's home directory.
- `PumpkinGarden_Key`: The challenge key file.

Since the `goblin` account had the required sudo permission, I could read the file.

The output was a Base64-encoded value.

### Step 15: Decoding the Final Key

**Command:**

```bash
echo 'BASE64_ENCODED_TEXT' | base64 -d
```

**Explanation:**

I used the Base64 decoder to convert the encoded output into readable text.

**Result:**

The challenge displayed a successful completion message.

**Screenshot:** `Screenshots/06-final-key.png`

---

## 8. Key Learnings

Through this challenge, I practised:

1. Network reconnaissance using Nmap.
2. Identifying exposed services and service versions.
3. Enumerating FTP and identifying anonymous access.
4. Downloading and inspecting files from an FTP server.
5. Inspecting HTTP responses using cURL.
6. Discovering exposed web directories.
7. Decoding Base64-encoded information.
8. Connecting to remote Linux systems using SSH.
9. Inspecting Linux files and permissions.
10. Understanding sudo privileges and user enumeration.
11. Retrieving a protected file through an authorized privilege path.

---

## 9. Conclusion

This CTF helped me understand how different enumeration techniques can be combined to investigate a Linux system.

I followed a systematic approach: starting with network scanning, identifying exposed services, investigating FTP and HTTP resources, following discovered clues, accessing SSH accounts and examining sudo permissions.

The most important lesson was that successful enumeration is not just about running tools. It is about understanding their output, connecting discoveries and deciding what to investigate next.

**Status:** PumpkinGarden CTF completed.

---

*Disclaimer: This walkthrough is for educational purposes and documents activity performed in an authorized CTF environment.*
