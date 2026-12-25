# 09 – Final Key Retrieval and CTF Completion

## 1. Objective

The previous stage involved investigating the goblin account and identifying its sudo permissions.

The investigation revealed that goblin could execute commands with root privileges, subject to the configured restrictions.

The objective of this final stage was to:

- Access the root-owned challenge key.
- Understand the command used to retrieve it.
- Examine the returned information.
- Understand the significance of the final key.
- Summarise the complete PumpkinGarden CTF investigation.

---

## 2. Revisiting the Previous Discovery

During the goblin investigation, I executed:

```bash
sudo -l
```

This command displayed the sudo permissions assigned to the goblin account.

The output indicated a broad command allowance with an explicit restriction on `/bin/su`.

This was important because it showed that the account had access to elevated command execution.

I used this information to investigate the root-owned challenge key.

---

## 3. Retrieving the Final Key

### Command Executed

```bash
sudo cat /root/PumpkinGarden_Key
```

This command was used to retrieve the contents of the final challenge key file.

### Breaking Down Every Component

**A. `sudo`**

Stands for Superuser Do.

It allows an authorized user to execute a command with elevated privileges.

In this investigation, it allowed the command to access a file that was otherwise restricted to ordinary users.

**B. `cat`**

A Linux command used to display the contents of a file directly in the terminal.

For example:

```bash
cat example.txt
```

This displays the contents of `example.txt`.

**C. `/root/`**

This is the home directory of the root user.

The root account is the administrative superuser in Linux.

**D. `PumpkinGarden_Key`**

This is the filename containing the challenge's final key.

### Understanding the Complete Command

The command can be divided into four operations:

1. `sudo` requests elevated privileges.
2. `cat` starts the file-reading utility.
3. `/root/PumpkinGarden_Key` identifies the file to read.
4. The contents are displayed in the terminal.

### Why Was This Command Necessary?

The file was located inside the root user's home directory.

Ordinary users generally cannot access protected root-owned files.

The sudo permissions discovered during the previous investigation allowed the command to execute with the necessary privileges.

---

## 4. Understanding the Final Key

The output of the command contained the final challenge key.

A challenge key or flag is a piece of information used to demonstrate that a participant has successfully reached a particular objective.

In Capture The Flag exercises, flags are commonly used to verify progress or successful completion.

The key was important because it provided evidence that I had successfully reached the final objective of the PumpkinGarden challenge.

**Security note:** The actual key is intentionally not reproduced in this public documentation.

---

## 5. Understanding the Role of Base64

Base64 encoding was an important concept in the earlier stages of this challenge.

It is important to distinguish between retrieving encoded information and decoding it.

If the final key is Base64-encoded, it can be decoded using:

```bash
echo 'ENCODED_TEXT' | base64 -d
```

### Understanding the Command

| Component | Meaning |
|---|---|
| `echo` | Outputs the supplied text. |
| `'ENCODED_TEXT'` | Contains the encoded information. |
| `\|` | Passes the output to another command. |
| `base64` | Starts the Base64 utility. |
| `-d` | Enables decoding. |

The output is the decoded representation of the supplied text.

**Important:** Base64 is an encoding mechanism, not encryption. It does not protect information from someone who can access the encoded text.

Only include this decoding step if the final key output actually requires it.

---

## 6. Understanding Why the Final Stage Matters

This stage brought together several concepts learned throughout the challenge.

The investigation began with identifying an exposed machine and its available services.

I then discovered hidden information through web enumeration, decoded the information and used it to obtain SSH access.

After obtaining access to scarecrow, I investigated the available files and discovered instructions directing me towards goblin.

Finally, I examined goblin's sudo permissions and used the permitted elevated execution to retrieve the root-owned challenge key.

This demonstrated how multiple small discoveries can contribute towards reaching a larger security objective.

---

## 7. Security Lessons Learned

### A. Excessive Sudo Permissions

Broad sudo permissions can expose a system to privilege-escalation risks.

Administrators should carefully restrict which commands users can execute with elevated privileges.

### B. Sensitive File Protection

Important files should be protected through appropriate ownership and permission settings.

### C. Information Disclosure

Publicly accessible files can unintentionally expose credentials and other sensitive information.

### D. Authentication Security

Passwords should never be stored in easily accessible locations or exposed through unprotected applications.

### E. Principle of Least Privilege

Users should receive only the minimum permissions necessary to perform their responsibilities.

---

## 8. Evidence and Screenshot

### Screenshot – Final Key Retrieval

The screenshot demonstrates the final stage of the PumpkinGarden investigation.

It provides evidence of the root-owned challenge key being accessed through the permitted sudo command.

![Final Key Retrieval](../screenshots/10-final-key.png)

**Security note:** The actual key and any credentials should be redacted if you do not want to disclose the challenge solution publicly.

---

## 9. Complete Commands Used Throughout the Investigation

The following table summarises the important commands used during the challenge.

| Command | Purpose |
|---|---|
| `nmap` | Identifying open ports and services. |
| `curl` | Making HTTP requests to the target. |
| `echo` | Displaying text in the terminal. |
| `base64 -d` | Decoding Base64 information. |
| `ssh` | Establishing a remote connection. |
| `ls -la` | Listing visible and hidden files with details. |
| `cat` | Reading file contents. |
| `sudo -l` | Enumerating sudo permissions. |
| `sudo cat` | Reading an accessible protected file with elevated privileges. |

---

## 10. Complete Investigation Timeline

| Stage | Investigation | Outcome |
|---|---|---|
| 01 | Target identification | Identified the challenge machine. |
| 02 | Nmap scanning | Identified exposed ports and services. |
| 03 | FTP enumeration | Investigated the FTP service and retrieved information. |
| 04 | Web enumeration | Discovered hidden web directories and files. |
| 05 | Base64 decoding | Discovered credentials for scarecrow. |
| 06 | SSH access | Successfully accessed the scarecrow account. |
| 07 | Linux enumeration | Discovered the note directing the investigation towards goblin. |
| 08 | Goblin access | Investigated goblin's sudo permissions. |
| 09 | Final key retrieval | Accessed the root-owned PumpkinGarden key. |

---

## 11. Overall Learning Outcomes

Through this CTF, I gained practical exposure to:

- Linux command-line operations.
- Network scanning and service enumeration.
- FTP service investigation.
- Web directory enumeration.
- HTTP requests using curl.
- Base64 encoding and decoding.
- SSH remote authentication.
- Linux users and file permissions.
- Sudo privilege enumeration.
- Privilege escalation concepts.
- Sensitive information discovery.
- Security misconfiguration analysis.

---

## 12. Final Conclusion

PumpkinGarden was a valuable hands-on cybersecurity exercise that helped me understand how different stages of a security investigation connect with one another.

Starting with target identification and network scanning, I progressed through FTP and web enumeration, discovered hidden information, decoded credentials and obtained remote access to the target machine.

I then investigated Linux users, explored file permissions, examined sudo privileges and retrieved the final root-owned challenge key.

The most important takeaway was understanding the reasoning behind each command rather than simply executing commands to obtain an answer.

This exercise strengthened my understanding of Linux, networking, enumeration, authentication and privilege management.

It also helped me appreciate how small security misconfigurations can combine to expose sensitive information and system resources.

**PumpkinGarden CTF – Investigation completed.**
