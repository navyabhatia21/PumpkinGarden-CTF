# 06 – SSH Access and Remote Authentication

## 1. Objective

After discovering the login credentials through Base64 decoding, the next step was to investigate remote access to the PumpkinGarden machine.

During the initial Nmap scan, I had identified SSH running on TCP port 3535.

The decoded information provided the username `scarecrow` and its associated password.

The objectives of this stage were:

- Understand the SSH protocol.
- Establish a remote connection to the target.
- Understand SSH authentication.
- Verify the server's identity using its host-key fingerprint.
- Authenticate using the discovered credentials.
- Obtain access to the remote Linux terminal.

---

## 2. What is SSH?

SSH stands for **Secure Shell**.

It is a network protocol used to establish encrypted connections between computers over a network.

SSH allows users to remotely access and manage another computer through a command-line interface.

For example, a system administrator can use SSH to:
- Access a remote Linux server.
- Execute commands remotely.
- Manage files and directories.
- Monitor system activity.
- Perform administrative tasks, subject to their permissions.

### How SSH Works

SSH follows a client-server architecture.

**SSH Client:** The computer initiating the connection.

**SSH Server:** The computer accepting remote connections.

In this investigation:

- Kali Linux acted as the SSH client.
- PumpkinGarden acted as the SSH server.
- The `scarecrow` account was the account I attempted to access.

SSH encrypts communication between the client and server, helping protect transmitted information.

---

## 3. Why Did I Use SSH?

During reconnaissance, Nmap identified:

```text
3535/tcp open ssh
```

This indicated that the target machine was accepting SSH connections on port 3535.

Later, the Base64 decoding stage revealed credentials associated with the `scarecrow` account.

I now had two important pieces of information:

1. The target had an accessible SSH service.
2. I had discovered credentials for a user account.

The next logical step was to attempt remote authentication.

---

## 4. SSH Command Executed

The following command was executed in Kali Linux:

```bash
ssh scarecrow@192.168.56.107 -p 3535
```

This command attempted to establish an SSH connection to the PumpkinGarden machine using the `scarecrow` account.

---

## 5. Breaking Down the SSH Command

Understanding each component is important because the command contains information about the protocol, username, destination and port.

### A. `ssh`

This starts the SSH client.

It tells Kali Linux that I want to establish a Secure Shell connection with another computer.

### B. `scarecrow`

This is the username of the account I wanted to access on the target machine.

Linux systems support multiple user accounts, each of which can have different permissions.

In this challenge, `scarecrow` was the account identified through the previous Base64 decoding stage.

### C. `@`

The `@` symbol separates the username from the destination address.

The general format is:

```text
username@IP_ADDRESS
```

In my command:

```text
scarecrow@192.168.56.107
```

This means that I wanted to connect to the machine at `192.168.56.107` using the username `scarecrow`.

### D. `192.168.56.107`

This is the IP address of the PumpkinGarden target machine.

It identifies the remote computer to which the SSH client should connect.

### E. `-p`

This is an SSH option used to specify the destination port.

The letter `p` stands for port.

SSH commonly uses TCP port 22 by default.

However, the PumpkinGarden machine used a non-standard SSH port.

Therefore, I needed to specify the correct port manually.

### F. `3535`

This is the port number on which the target's SSH service was running.

I discovered this port during the initial Nmap scan.

### Understanding the Complete Command

| Component | Meaning |
|---|---|
| `ssh` | Starts the SSH client. |
| `scarecrow` | Username on the remote machine. |
| `@` | Separates username and destination. |
| `192.168.56.107` | Target machine's IP address. |
| `-p` | Specifies the destination port. |
| `3535` | SSH service port. |

---

## 6. First Connection and Host Authentication

When I executed the SSH command, the terminal displayed a message similar to:

```text
The authenticity of host
'[192.168.56.107]:3535' can't be established.
```

It also displayed an ED25519 host-key fingerprint.

### What is a Host Key?

An SSH host key is a cryptographic key used by an SSH server to identify itself.

It helps an SSH client verify that it is connecting to the expected server.

### What is a Fingerprint?

A fingerprint is a shortened representation of a cryptographic key.

It can be used to compare the identity of an SSH server against a previously trusted fingerprint.

### Why Did This Warning Appear?

This was the first time my Kali Linux system was connecting to this SSH server.

Therefore, Kali did not yet have a previously stored host key for this destination.

The warning was asking whether I trusted the server's identity.

### What Did I Do?

The terminal asked:

```text
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

I entered:

```text
yes
```

The SSH client then displayed a message indicating that the host had been permanently added to the list of known hosts.

### What is known_hosts?

`known_hosts` is a file maintained by the SSH client.

It stores host keys for servers that the user has previously accepted or verified.

This helps SSH identify unexpected changes to a server's host key during future connections.

**Security note:** In a professional environment, the host-key fingerprint should be verified through a trusted source before accepting it. Blindly accepting an unknown key can expose a connection to a man-in-the-middle attack.

---

## 7. SSH Password Authentication

After accepting the host key, the SSH client requested the password for the `scarecrow` account.

The terminal displayed:

```text
scarecrow@192.168.56.107's password:
```

This indicated that the SSH server was requesting authentication for the specified account.

I entered the password obtained during the Base64 decoding stage.

### Understanding the Password Prompt

The password prompt is generated by the SSH client.

An important Linux terminal behaviour is that passwords generally do not appear as visible characters while being entered.

For example:
- No letters are displayed.
- No asterisks are displayed.
- The password is still being entered.

This is an intentional security feature that prevents someone looking at the screen from easily seeing the password length or contents.

### First Authentication Attempt

My screenshot shows the following response:

```text
Permission denied, please try again.
```

This means that the first authentication attempt was not accepted.

A failed authentication can occur because of incorrect credentials or other authentication restrictions.

I attempted authentication again.

### Subsequent Authentication

The subsequent attempt was accepted, and the terminal displayed the previous login information.

This indicated that I had successfully authenticated to the remote machine.

---

## 8. Understanding the Login Banner

After successful authentication, the terminal displayed:

```text
Welcome to Mission-Pumpkin
All remote connections to this machine are monitored and recorded
```

### What is a Login Banner?

A login banner is a message displayed when a user connects to a system.

It may contain:
- Welcome messages.
- System information.
- Security warnings.
- Authorized-use notices.

In this challenge, the banner identified the machine as Mission-Pumpkin and displayed a monitoring warning.

---

## 9. Understanding the Remote Terminal

After authentication, the terminal prompt changed to:

```text
scarecrow@Pumpkin:~$
```

This was an important indication that I was now interacting with the remote Linux machine.

Let's break it down.

### A. `scarecrow`

This identifies the currently logged-in username.

It means the active account was `scarecrow`.

### B. `@`

Separates the username from the hostname.

### C. `Pumpkin`

This is the hostname of the remote machine.

A hostname is a human-readable name assigned to a computer on a network.

### D. `:`

Separates the hostname from the current directory information.

### E. `~`

The tilde represents the current user's home directory.

In this case, it referred to the home directory of `scarecrow`.

### F. `$`

This indicates a regular, non-root shell prompt on many Linux systems.

A root shell commonly uses `#` instead.

**Important:** The prompt symbol is a convention, not a complete security guarantee. Actual permissions should be checked separately.

---

## 10. Verifying Access Using Linux Commands

After successfully connecting, I executed:

```bash
ls -la
```

This command displayed the contents of the current directory, including hidden files.

### What does `ls` mean?

`ls` stands for list.

It displays the names of files and directories.

### What does `-l` mean?

The `-l` option enables long listing format.

It displays additional information such as:
- Permissions.
- Number of links.
- File owner.
- Group.
- File size.
- Modification date.
- File or directory name.

### What does `-a` mean?

The `-a` option means all.

It displays hidden files and directories as well as ordinary files.

In Linux, filenames beginning with a dot are generally treated as hidden.

### Why Did I Use `ls -la`?

I wanted to examine the contents of the `scarecrow` home directory and identify any files that might contain useful information.

The command revealed entries including:

```text
.bash_history
.bash_logout
.bashrc
note.txt
.profile
```

The presence of `note.txt` was particularly interesting because it could contain additional information relevant to the challenge.

This led to the next stage of investigation.

---

## 11. Understanding the Home Directory

Every Linux user normally has a home directory.

It is the user's personal directory where files and configuration settings are stored.

For example:

```text
/home/scarecrow/
```

The tilde symbol `~` represents the current user's home directory.

Therefore, when the terminal displayed:

```text
scarecrow@Pumpkin:~$
```

it indicated that I was working inside the `scarecrow` user's home directory.

---

## 12. Key Findings

| Investigation | Result |
|---|---|
| SSH service | Accessible |
| SSH port | 3535 |
| Target IP | 192.168.56.107 |
| Username | scarecrow |
| Authentication | Successfully completed |
| Remote hostname | Pumpkin |
| Initial directory | User's home directory |
| Files discovered | `.bash_history`, `.bashrc`, `note.txt`, etc. |

---

## 13. Evidence and Screenshots

### Screenshot – SSH Connection and Remote Login

This screenshot shows:

- The Base64 decoding result.
- The SSH command.
- The host authenticity warning.
- The SSH password prompt.
- The successful remote login.
- The remote Linux terminal.
- The `ls -la` command and its output.

![SSH Scarecrow](../screenshots/07-ssh-scarecrow.png)

**Security note:** Before publishing, ensure the screenshot does not expose your actual password or other sensitive authentication information.

---

## 14. Cybersecurity Concepts Learned

This stage helped me understand:

1. **SSH:** Secure remote communication between computers.
2. **Authentication:** Verifying a user's identity before granting access.
3. **Host keys:** Cryptographic identification of SSH servers.
4. **Fingerprints:** Representations used to verify cryptographic keys.
5. **Non-standard ports:** Connecting to services running on custom ports.
6. **Linux shell:** Interacting with a remote operating system through commands.
7. **User accounts:** Understanding that different accounts have different permissions.
8. **Home directories:** Understanding where Linux users store their personal files.
9. **Linux enumeration:** Exploring files and directories to gather information.

---

## 15. Conclusion

The SSH stage was an important milestone in the PumpkinGarden CTF.

After identifying the SSH service through Nmap and discovering the credentials through Base64 decoding, I successfully established a remote connection using the `scarecrow` account.

This gave me access to the target's Linux shell and allowed me to begin investigating its internal files and user permissions.

The most important lesson was understanding how reconnaissance, information discovery and authentication work together during a security investigation.

**Next Step:** Linux Enumeration – Investigating the files and notes available to the `scarecrow` user.
