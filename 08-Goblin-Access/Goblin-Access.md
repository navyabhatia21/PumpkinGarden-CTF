# 08 – Goblin Access and Sudo Privilege Enumeration

## 1. Objective

During the previous stage, I investigated the `scarecrow` user's home directory and discovered a note containing instructions to contact another user named `goblin`.

The note also indicated that the final keys were associated with `LordPumpkin`, the root user.

The objective of this stage was to:

- Establish an SSH connection using the goblin account.
- Explore the goblin user's home directory.
- Understand Linux user permissions.
- Investigate sudo privileges.
- Identify commands that the goblin user was allowed to execute with elevated privileges.
- Investigate access to the root-owned challenge key.

---

## 2. Connecting to the Goblin Account

The note discovered during the previous stage provided the information needed to investigate the goblin account.

I used the following command from my existing SSH session:

```bash
ssh goblin@192.168.56.107 -p 3535
```

### Understanding Every Component

**A. `ssh`**

Starts the Secure Shell client.

SSH allows a user to establish an encrypted remote connection to another computer.

**B. `goblin`**

This is the username of the account I wanted to access.

Linux supports multiple user accounts, each with potentially different permissions.

**C. `@`**

Separates the username from the destination address.

**D. `192.168.56.107`**

The IP address of the PumpkinGarden target machine.

**E. `-p`**

An SSH option used to specify the destination port.

**F. `3535`**

The port number on which the target's SSH service was running.

### Understanding the Complete Command

The command instructed the SSH client to:

1. Connect to the target machine.
2. Use the SSH protocol.
3. Authenticate as the `goblin` user.
4. Connect through port 3535.

### Why Did I Use This Command?

The `scarecrow` note specifically instructed me to contact goblin.

Since SSH was already identified as an accessible service, I used the discovered account information to establish another remote session.

---

## 3. Successful Authentication

After executing the command, SSH requested the password associated with the goblin account.

I entered the credential provided by the previous challenge clue.

The authentication succeeded, and the terminal displayed the Mission-Pumpkin welcome banner.

The prompt changed to:

```text
goblin@Pumpkin:~$
```

### Understanding the Prompt

| Component | Meaning |
|---|---|
| `goblin` | Currently logged-in username. |
| `@` | Separates username and hostname. |
| `Pumpkin` | Hostname of the remote machine. |
| `~` | Goblin's home directory. |
| `$` | Regular user shell prompt. |

This confirmed that I was now operating under the goblin account rather than scarecrow.

---

## 4. Exploring Goblin's Home Directory

After successfully logging in, I executed:

```bash
ls -la
```

This was the same command used during the scarecrow investigation.

### Understanding the Command

- `ls`: Lists files and directories.
- `-l`: Displays detailed information about each entry.
- `-a`: Includes hidden files and directories.

### Why Did I Use It?

I wanted to understand the contents of goblin's home directory and identify any potentially useful files.

The output displayed several files, including:

```text
.bash_history
.bash_logout
.bashrc
note
.profile
```

### What Did I Learn?

The command allowed me to examine the account's directory and understand its file structure.

It also demonstrated that different Linux accounts have their own home directories and user-specific configuration files.

---

## 5. Understanding Linux Users and Permissions

Linux is a multi-user operating system.

Different users can have different permissions depending on their roles and the system's configuration.

For example:

| User | Role |
|---|---|
| scarecrow | Initial account accessed during the challenge. |
| goblin | Additional account used for privilege investigation. |
| root | Administrative superuser. |

### What is the Root User?

The root account is the superuser account in Linux.

It generally has extensive permissions to:

- Access protected files.
- Modify system configurations.
- Manage user accounts.
- Install software.
- Change file permissions.
- Perform administrative operations.

A regular user does not automatically have these privileges.

This separation is an important part of Linux security.

---

## 6. Understanding Sudo

Before investigating the goblin account's privileges, it is important to understand sudo.

`sudo` stands for **Superuser Do**.

It allows an authorized user to execute commands with the privileges of another user, commonly root.

For example:

```bash
sudo command
```

This requests permission to execute the specified command with elevated privileges.

### Why is sudo Important?

Linux uses privilege separation to prevent ordinary users from automatically having complete administrative access.

Sudo provides a controlled way of granting administrative permissions.

System administrators can configure exactly which commands particular users are allowed to execute.

In this challenge, I investigated the sudo permissions assigned to goblin.

---

## 7. Investigating Sudo Permissions Using sudo -l

### Command Executed

```bash
sudo -l
```

This was one of the most important commands in the entire challenge.

### Breaking Down the Command

**A. `sudo`**

Requests permission to execute an operation with elevated privileges.

**B. `-l`**

The lowercase letter `l` stands for list.

It tells sudo to list the commands that the current user is permitted to execute.

### What Does sudo -l Do?

It displays the sudo privileges configured for the currently logged-in user.

It can reveal:

- Which commands the user can execute.
- Which user the commands can run as.
- Whether restrictions have been configured.
- Whether the user has broad or limited administrative privileges.

### Why Did I Use It?

I wanted to understand the permissions available to goblin.

Instead of assuming that goblin had administrative access, I used `sudo -l` to inspect the actual sudo configuration.

This is a common enumeration technique during Linux security assessments.

---

## 8. Understanding the Sudo Output

The terminal displayed information similar to:

```text
User goblin may run the following commands on Pumpkin:

(root) ALL, !/bin/su
```

This output is particularly important.

Let's understand each component.

### A. `User goblin`

Identifies the account whose sudo permissions are being displayed.

### B. `may run the following commands`

Indicates that the following section contains the commands permitted by the sudo configuration.

### C. `(root)`

This identifies the user account under whose privileges the permitted command can be executed.

Here, the specified user is root.

### D. `ALL`

`ALL` is a sudoers specification that represents all commands in the applicable command context.

It is a very broad permission.

### E. `!/bin/su`

The exclamation mark `!` represents a negation in the sudoers command specification.

It indicates an explicit exclusion for `/bin/su`.

`/bin/su` is the path to the Linux `su` utility.

The `su` command is used to switch users.

### What Does This Mean?

The output indicates a broad sudo command allowance with an explicit exclusion for `/bin/su`.

This is a significant security finding because broad sudo permissions can allow a user to perform operations that would normally require administrative privileges.

The exact impact depends on the sudoers configuration and any additional restrictions.

---

## 9. Understanding the Sudo Password Prompt

When I executed:

```bash
sudo -l
```

the terminal requested:

```text
[sudo] password for goblin:
```

### Why Was a Password Required?

Sudo can request the current user's password before allowing a privileged operation.

This helps verify that the person using the account is authorized to perform the requested action.

In this case, I supplied the goblin account's password.

The command then displayed the sudo permission information.

---

## 10. Understanding Privilege Escalation

Privilege escalation is the process of obtaining access to permissions beyond those initially assigned to a user.

There are two broad categories:

### A. Vertical Privilege Escalation

Moving from a lower-privileged account to a higher-privileged account.

Example:

```text
Regular User → Root
```

### B. Horizontal Privilege Escalation

Accessing another account with similar privilege levels.

Example:

```text
User A → User B
```

### What Happened in This Challenge?

I initially accessed the machine as scarecrow.

I then obtained access to goblin.

By investigating the sudo configuration, I discovered that goblin had permission to execute commands with root privileges, subject to the listed restriction.

This provided a route to investigate the root-owned challenge key.

---

## 11. Accessing the Root-Owned Challenge Key

The next command visible in my terminal screenshot was:

```bash
sudo cat /root/PumpkinGarden_Key
```

This command was used to read the challenge key stored in the root directory.

### Understanding Every Component

**A. `sudo`**

Requests elevated privileges to execute the command.

In this case, it allows the operation to be performed with root privileges, as permitted by the sudo configuration.

**B. `cat`**

A Linux command used to display the contents of a file.

**C. `/root/`**

This is the home directory of the root user.

Unlike ordinary users, the root user's home directory is generally located at:

```text
/root/
```

**D. `PumpkinGarden_Key`**

This is the filename containing the challenge key.

### Understanding the Complete Command

The command instructed Linux to:

1. Request elevated privileges through sudo.
2. Execute the `cat` utility.
3. Open the file located at `/root/PumpkinGarden_Key`.
4. Display its contents in the terminal.

### Why Was sudo Necessary?

The file was stored inside the root user's home directory.

Ordinary users generally do not have permission to read protected root-owned files.

Using sudo allowed the command to execute with the required elevated privileges.

---

## 12. Understanding the Security Implications

The ability of a regular user to execute broadly permitted commands with root privileges can create a serious security risk.

Sudo is intended to provide controlled administrative access.

However, overly broad permissions can allow users to perform operations beyond their intended responsibilities.

### Important Security Lessons

- Apply the principle of least privilege.
- Grant users only the permissions they actually need.
- Avoid unrestricted sudo permissions.
- Review sudoers configurations regularly.
- Monitor privileged command execution.
- Protect sensitive files in root-owned directories.

The principle of least privilege means that every user should receive only the minimum permissions required to perform their tasks.

---

## 13. Evidence and Screenshots

### Screenshot 1 – Goblin SSH Access and Sudo Enumeration

This screenshot demonstrates:

- SSH connection using goblin.
- Successful authentication.
- Listing the home directory.
- Executing `sudo -l`.
- Discovering the user's sudo permissions.

![Goblin Access](../screenshots/09-goblin-access.png)

### Screenshot 2 – Root-Owned Challenge Key Access

This screenshot demonstrates:

- The sudo permission output.
- The command used to read the root-owned challenge key.
- The returned encoded key.

![Goblin Root Key Access](../screenshots/09-goblin-access2.png)

**Security note:** Do not publish actual passwords or the complete challenge key if you want to keep the solution undisclosed. Redact sensitive values in public screenshots.

---

## 14. Key Commands Learned

| Command | Purpose |
|---|---|
| `ssh` | Establishes a remote SSH connection. |
| `ls -la` | Lists all files with detailed information. |
| `sudo` | Executes an authorized command with elevated privileges. |
| `sudo -l` | Lists the current user's sudo permissions. |
| `cat` | Displays file contents. |
| `/root/` | Root user's home directory. |

---

## 15. Conclusion

The goblin investigation was one of the most important stages of the PumpkinGarden CTF.

After following the instructions in the scarecrow note, I successfully connected to the goblin account through SSH.

I then explored the account's home directory and used `sudo -l` to investigate its privileges.

The output revealed a broad sudo command allowance with an explicit restriction on `/bin/su`.

Using the permitted elevated execution, I accessed the root-owned `PumpkinGarden_Key` file.

This stage demonstrated the importance of Linux privilege enumeration and the security risks associated with excessive sudo permissions.

**Next Step:** Final Key Extraction and Base64 Decoding – Understanding the final challenge output and documenting the successful completion of PumpkinGarden.
