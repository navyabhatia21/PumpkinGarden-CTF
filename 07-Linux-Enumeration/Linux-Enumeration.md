# 07 – Linux Enumeration and Investigation of Scarecrow

## 1. Objective

After successfully connecting to PumpkinGarden through SSH using the `scarecrow` account, I began investigating the internal Linux environment.

The objective was to understand the files available to the current user and identify information that could help progress through the challenge.

The investigation focused on:

- Understanding the Linux home directory.
- Listing visible and hidden files.
- Understanding Linux file permissions.
- Identifying interesting files.
- Reading the contents of `note.txt`.
- Following the instructions provided in the note.

---

## 2. What is Linux Enumeration?

Linux enumeration is the process of systematically gathering information about a Linux system after obtaining access to it.

It involves investigating:

- User accounts.
- Files and directories.
- File ownership.
- File permissions.
- Running processes.
- System configuration.
- Available privileges.

In penetration testing, enumeration helps identify how a system is configured and what actions are permitted to the current user.

In this challenge, I performed basic enumeration after obtaining SSH access as `scarecrow`.

---

## 3. Understanding the Linux Home Directory

After logging in through SSH, my terminal displayed:

```text
scarecrow@Pumpkin:~$
```

This indicated that I was operating as the `scarecrow` user on the remote machine named `Pumpkin`.

The `~` symbol represents the current user's home directory.

A Linux home directory is a personal directory assigned to a user. It normally contains personal files and user-specific configuration settings.

For example:

```text
/home/scarecrow/
```

This is the typical location of the scarecrow user's home directory.

---

## 4. Listing Files Using ls -la

### Command Executed

```bash
ls -la
```

This was one of the first commands I executed after obtaining SSH access.

### Understanding Every Component

#### A. `ls`

`ls` stands for list.

It displays the files and directories available in the current directory.

#### B. `-l`

The `-l` option enables long listing format.

Instead of displaying only filenames, it provides additional information, including:

- File permissions.
- Number of hard links.
- Owner.
- Group.
- File size.
- Modification date.
- Filename.

#### C. `-a`

The `-a` option means all.

It displays hidden files and directories as well.

In Linux, filenames beginning with a dot (`.`) are generally treated as hidden files.

For example:

```text
.bashrc
.bash_history
.profile
```

These files may contain user-specific configuration and shell information.

### Why Did I Use ls -la?

I wanted to inspect the contents of the current user's home directory thoroughly.

Using `ls -la` allowed me to see both ordinary files and hidden configuration files.

---

## 5. Understanding the Output

The command displayed several files:

```text
.bash_history
.bash_logout
.bashrc
note.txt
.profile
```

Let's understand the purpose of each.

| File | Purpose |
|---|---|
| `.bash_history` | Stores a history of commands entered in Bash, subject to shell configuration. |
| `.bash_logout` | Contains commands that may execute when a Bash login shell exits. |
| `.bashrc` | Contains configuration commands executed when an interactive non-login Bash shell starts. |
| `note.txt` | A text file that contained an important challenge clue. |
| `.profile` | Contains user-specific login shell configuration. |

### Why Were Hidden Files Important?

Hidden files often contain configuration information that is not immediately visible when using a basic `ls` command.

This is why `ls -la` is useful during Linux enumeration.

It provides a more complete view of the current directory.

---

## 6. Understanding Linux File Permissions

The `ls -la` output also displayed permission information.

For example:

```text
-rw-r--r--
```

This is a Linux file permission string.

Let's break it down.

The first character indicates the file type.

- `-` means a regular file.
- `d` means a directory.

The remaining nine characters represent permissions for three categories:

1. Owner.
2. Group.
3. Others.

The three basic permissions are:

| Symbol | Meaning |
|---|---|
| `r` | Read permission. |
| `w` | Write permission. |
| `x` | Execute permission. |
| `-` | Permission not granted. |

For example:

```text
-rw-r--r--
```

Means:

- Owner: Read and write.
- Group: Read only.
- Others: Read only.

Understanding permissions is important because Linux uses them to control access to files and directories.

---

## 7. Understanding File Ownership

The long listing also displayed usernames and groups.

For example:

```text
root root
```

The first `root` represents the file owner.

The second `root` represents the group associated with the file.

Linux uses ownership and permissions together to control who can access or modify a file.

During the investigation, I noticed that `note.txt` was owned by root rather than scarecrow.

This was an interesting finding because it demonstrated that files inside a user's accessible directory can have different ownership settings.

---

## 8. Investigating note.txt

Among the listed files, `note.txt` appeared particularly interesting.

I decided to inspect its contents.

### Command Executed

```bash
cat note.txt
```

### Understanding the Command

**A. `cat`**

`cat` is a Linux command used to display the contents of files in the terminal.

Its name comes from concatenate.

It can also combine multiple files and display their contents.

**B. `note.txt`**

This is the filename of the text document I wanted to read.

### Why Did I Use cat?

The filename suggested that the document might contain information relevant to the challenge.

Using `cat` allowed me to read the file directly without opening a graphical text editor.

---

## 9. Important Discovery: The Scarecrow Note

The note displayed the following message:

```text
Oops!!! I just forgot; keys to the garden are with LordPumpkin (ROOT user)!

Reach out to goblin and share this [REDACTED] to secretly get keys from LordPumpkin.
```

The note contained two important pieces of information.

### A. LordPumpkin – Root User

The message indicated that the final keys were associated with `LordPumpkin`, who was identified as the root user.

In Linux, root is the superuser account.

It has extensive administrative privileges over the operating system.

### B. Goblin User

The message instructed me to reach out to another account named:

```text
goblin
```

It also provided an additional authentication clue.

I have intentionally redacted the sensitive challenge credential from this public documentation.

### Why Was This Important?

Until this point, I had accessed the target as `scarecrow`.

The note revealed that another user account, `goblin`, was involved in reaching the final objective.

This indicated that the investigation needed to continue beyond the current user's account.

---

## 10. Understanding Root in Linux

Root is the administrative superuser account in Linux.

It generally has permission to:

- Access protected files.
- Modify system configurations.
- Manage user accounts.
- Install and remove software.
- Change file ownership and permissions.
- Perform administrative operations.

Normal Linux users usually have restricted permissions.

This separation helps protect the operating system from unauthorized changes.

In this challenge, the note identified `LordPumpkin` as the root user associated with the final key.

---

## 11. What is a Multi-User Linux System?

Linux is designed to support multiple user accounts.

Different accounts can have different permissions and access levels.

For example:

| Account | Role |
|---|---|
| `scarecrow` | Initial account accessed through SSH. |
| `goblin` | Additional account identified through the note. |
| `root` / `LordPumpkin` | Administrative account associated with the final key. |

This structure allows Linux to separate users and control access to system resources.

It also demonstrates why identifying the current user and understanding their permissions is important during enumeration.

---

## 12. Why Was This Stage Important?

This stage changed the direction of my investigation.

The earlier stages had helped me:

1. Identify the target machine.
2. Discover its exposed services.
3. Find hidden information through web enumeration.
4. Decode the information.
5. Obtain SSH access as scarecrow.

Linux enumeration then revealed that the next step involved another user account.

The note provided a clear direction towards investigating `goblin` and understanding the permissions available to that account.

---

## 13. Evidence and Screenshots

### Screenshot 1 – Scarecrow Note

This screenshot shows the contents of `note.txt` and the instructions directing the investigation towards goblin and LordPumpkin.

![Scarecrow Note](../screenshots/08-scarecrow-note.png)

**Security note:** Any password or secret visible in the screenshot should be blurred before public upload.

---

## 14. Cybersecurity Concepts Learned

| Concept | What I learned |
|---|---|
| Linux enumeration | Systematically gathering information about a Linux system. |
| Home directory | The personal directory assigned to a user. |
| Hidden files | Files beginning with a dot. |
| `ls -la` | Listing all files with detailed information. |
| `cat` | Displaying file contents. |
| File permissions | Controlling read, write and execute access. |
| File ownership | Identifying the user and group associated with a file. |
| Root account | The Linux administrative superuser. |
| Multi-user system | Linux supports multiple accounts with different privileges. |

---

## 15. Conclusion

Linux enumeration helped me understand the internal structure of the PumpkinGarden machine after obtaining SSH access.

By using `ls -la`, I explored the `scarecrow` home directory, identified hidden configuration files and discovered an interesting text file.

Reading `note.txt` revealed that the final key was associated with the root user, LordPumpkin, and that I needed to investigate the `goblin` account.

This demonstrated how basic Linux commands can reveal important information and help determine the next stage of a security investigation.

**Next Step:** Goblin Access and Privilege Investigation.
