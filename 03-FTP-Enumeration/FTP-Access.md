# 03 – FTP Enumeration and Anonymous Access

## 1. Objective

After completing network reconnaissance using Nmap, I identified an FTP service running on the PumpkinGarden target machine on TCP port 21.

The next step was to investigate this service and determine whether files could be accessed through it.

The objectives of this stage were:

- Understand how FTP works.
- Connect to the target's FTP server.
- Investigate anonymous authentication.
- Explore the files available on the server.
- Download an accessible file.
- Read its contents and identify useful clues.

---

## 2. What is FTP?

FTP stands for **File Transfer Protocol**.

It is a standard network protocol used to transfer files between a client and a server.

In simple terms, FTP allows one computer to upload, download and manage files stored on another computer, depending on the permissions granted by the server.

### How does FTP work?

FTP uses a client-server architecture.

**FTP Client:** The computer or application requesting access to files.

**FTP Server:** The computer providing file-transfer services.

In this challenge:

- Kali Linux acted as the FTP client.
- PumpkinGarden acted as the FTP server.
- The server was accessible through port 21.

### What is an FTP port?

FTP commonly uses TCP port 21 for its control connection.

The control connection is used to send commands and receive responses between the FTP client and server.

FTP may also use a separate data connection to transfer files or directory listings.

---

## 3. Why Did I Investigate FTP?

During the Nmap scan, I discovered:

```text
21/tcp open ftp
```

This indicated that the FTP service was accepting connections.

An accessible FTP service does not automatically indicate a vulnerability. However, it provides an opportunity to investigate its authentication settings and accessible files.

I decided to connect to the service and check whether anonymous access was permitted.

---

## 4. Connecting to the FTP Server

### Command Executed

```bash
ftp 192.168.56.107
```

This command was executed in the Kali Linux terminal.

### Word-by-Word Explanation

**A. `ftp`**

This starts the FTP command-line client.

It tells Kali Linux that I want to establish an FTP connection.

**B. `192.168.56.107`**

This is the IP address of the PumpkinGarden target machine.

It tells the FTP client which server to connect to.

### Why Did I Use This Command?

I had already discovered that port 21 was open.

Using the FTP client allowed me to interact directly with the target's FTP service instead of simply knowing that the port was accessible.

### What Happened After Execution?

The terminal displayed a connection message and prompted me for a username.

This indicated that the FTP client had successfully reached the server.

---

## 5. Understanding Anonymous FTP Login

When the server requested a username, I entered:

```text
Name: anonymous
```

The server then requested a password. I submitted the password prompt without providing a personal password.

The server responded with:

```text
230 Login successful.
```

### What is Anonymous FTP?

Anonymous FTP is a configuration that allows users to access an FTP server without using an individually assigned account.

It is sometimes used by organizations to distribute publicly accessible files.

Instead of requiring a normal username and password, the server may accept the special username:

```text
anonymous
```

### Understanding the Server Responses

**Response 1:**

```text
331 Please specify the password.
```

Meaning:

The server accepted the username and requested a password.

The response code `331` indicates that further authentication information is required.

**Response 2:**

```text
230 Login successful.
```

Meaning:

The server accepted the login attempt and granted access to the FTP session.

The response code `230` indicates successful authentication.

### Why Is This Important?

Anonymous FTP access can be useful for legitimate public file distribution.

However, if sensitive files are unintentionally made accessible, anonymous access can result in information disclosure.

In this challenge, anonymous access allowed me to investigate the files available on the FTP server.

---

## 6. Exploring the FTP Server

After successfully logging in, I explored the available files.

The FTP directory listing revealed a file named:

```text
note.txt
```

### What is Directory Listing?

A directory listing displays the files and folders available in a particular directory.

It helps users understand which resources are accessible through the FTP server.

In this investigation, the listing helped me identify a file worth examining.

---

## 7. Downloading the File

### Command Executed

```text
ftp> get note.txt
```

### Understanding Every Component

**A. `ftp>`**

This is the FTP command prompt.

It indicates that I am currently interacting with the FTP server through the FTP client.

It is not a command itself.

**B. `get`**

The `get` command downloads a file from the remote FTP server to the local computer.

**C. `note.txt`**

This is the name of the file I wanted to download.

### Why Did I Use `get`?

The file was available on the remote FTP server.

I wanted to download it so that I could inspect its contents locally.

### What Happened?

The terminal displayed a file-transfer message.

The output indicated that the file transfer completed successfully.

The downloaded file was 88 bytes in size.

This confirmed that the file had been transferred from the target machine to my Kali Linux system.

---

## 8. Exiting the FTP Session

### Command Executed

```text
ftp> quit
```

### Explanation

`quit` is an FTP client command used to terminate the FTP session.

It disconnects the client from the remote FTP server.

### Server Response

```text
221 Goodbye.
```

The response code `221` indicates that the server is closing the control connection.

### Why Did I Exit?

I had successfully downloaded the file.

I no longer needed the active FTP session, so I exited before inspecting the downloaded file locally.

---

## 9. Reading the Downloaded File

After leaving the FTP session, I used:

```bash
cat note.txt
```

### Understanding the Command

**A. `cat`**

`cat` is a Linux command used to display file contents in the terminal.

Its name comes from the word concatenate because it can also combine and output multiple files.

**B. `note.txt`**

This specifies the name of the file whose contents I wanted to display.

### Why Did I Use `cat`?

Downloading a file only transfers it to the local machine.

It does not automatically display its contents.

I used `cat` to read the downloaded note directly in the terminal.

### Actual Finding

The file contained the following message:

```text
Hello Dear,
Looking for route map to PumpkinGarden? I think Jack can help you find it.
```

### Interpreting the Message

This was my first useful clue in the challenge.

The note suggested that another character named Jack could help locate the route map to PumpkinGarden.

Rather than treating this as an ordinary text file, I interpreted it as a hint directing me towards further investigation.

This encouraged me to explore the web server discovered during the initial Nmap scan.

---

## 10. Understanding Information Disclosure

Information disclosure occurs when a system unintentionally exposes information to people who should not necessarily have access to it.

Examples include:

- Publicly accessible configuration files.
- Exposed documents.
- Sensitive information stored in web directories.
- Unrestricted FTP access.
- Files containing internal system information.

In this challenge, anonymous FTP access allowed me to retrieve a note containing information useful for progressing through the investigation.

This demonstrated why access controls and proper FTP server configuration are important.

---

## 11. Important FTP Commands Learned

| Command | Purpose |
|---|---|
| `ftp IP_ADDRESS` | Connects to an FTP server. |
| `ls` | Lists files and directories on the remote server. |
| `get filename` | Downloads a remote file. |
| `quit` | Exits the FTP session. |
| `cat filename` | Displays a local file's contents. |

### Difference Between `get` and `cat`

These commands perform different tasks.

**get:** Transfers a file from the remote FTP server to the local computer.

**cat:** Reads and displays the contents of a file on the local computer.

Understanding this difference is important when working with remote files.

---

## 12. Key Findings

| Investigation | Result |
|---|---|
| FTP service | Accessible |
| FTP port | 21 |
| Authentication | Anonymous access accepted |
| Remote file discovered | `note.txt` |
| File download | Successful |
| File size | 88 bytes |
| Important clue | Jack could help locate the route map |

---

## 13. Security Lessons Learned

This stage helped me understand:

1. How FTP client-server communication works.
2. Why port 21 is commonly associated with FTP.
3. How anonymous authentication works.
4. How to interact with an FTP server using terminal commands.
5. How to identify accessible remote files.
6. How to download files using `get`.
7. How to inspect downloaded files using Linux commands.
8. Why unrestricted file access can create information-disclosure risks.

**Security observation:** Traditional FTP does not encrypt its credentials or data in transit. Secure alternatives such as SFTP or FTPS should be considered when transferring sensitive information.

---

## 14. Conclusion

The FTP enumeration stage was the first successful interaction with the PumpkinGarden target machine.

I discovered that the FTP server permitted anonymous login, which allowed me to access its available files.

I downloaded `note.txt` and examined its contents using the Linux `cat` command.

The note provided a clue mentioning Jack and the route map to PumpkinGarden.
## 15. Evidence – FTP Enumeration

The screenshot below shows the FTP connection, anonymous authentication, file download and the contents of the downloaded note.

![FTP Enumeration](../screenshots/03-ftp-access.png)


This finding guided me towards the next stage of the investigation: exploring the HTTP service and searching for additional information on the website.

**Next Step:** Web Enumeration – Exploring the HTTP service, examining the website and discovering hidden directories and files.
