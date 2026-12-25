# 05 – Hidden Clue Discovery and Base64 Decoding

## 1. Objective

During web enumeration, I discovered a publicly accessible directory named:

`/img/hidden_secret/`

Inside this directory, I found a text file named:

`clue.txt`

The objective of this stage was to:

- Access the discovered clue file.
- Examine its contents.
- Understand Base64 encoding.
- Decode the encoded information using Kali Linux.
- Identify the information needed for the next stage of the challenge.

---

## 2. Revisiting the Previous Discovery

During the previous investigation, I discovered the following directory structure:

```text
/img/
    |
    └── hidden_secret/
            |
            └── clue.txt
```

The file was accessible through the following URL:

```text
http://192.168.56.107:1515/img/hidden_secret/clue.txt
```

### Understanding the URL

| Component | Meaning |
|---|---|
| `http://` | Communication protocol used to access the webpage. |
| `192.168.56.107` | IP address of the target machine. |
| `:1515` | HTTP service port. |
| `/img/` | Image directory on the web server. |
| `/hidden_secret/` | Subdirectory inside the image directory. |
| `clue.txt` | Name of the text file being requested. |

The browser successfully opened the file and displayed an encoded string.

This was the next clue in the investigation.

---

## 3. What is Base64?

Base64 is an encoding method used to represent binary data using a set of 64 characters.

It is commonly used when data needs to be represented in a text-based format.

The Base64 character set contains:

- Uppercase letters: A–Z
- Lowercase letters: a–z
- Numbers: 0–9
- Two additional characters: `+` and `/`

The `=` character can also be used as padding.

### Why is Base64 used?

Base64 makes it possible to represent data in a format that can be easily handled by text-based systems.

It is commonly used in:
- Email attachments.
- Data transmission.
- Web applications.
- Encoding binary information into text.

### Is Base64 encryption?

No.

This is an important distinction.

**Encoding:** Changes the representation of information.

**Encryption:** Uses a cryptographic process and a key to protect information from unauthorized access.

Base64 does not provide confidentiality or password protection.

Anyone with the encoded text and a suitable decoder can decode it.

In this challenge, Base64 was used to represent the hidden clue in an encoded format.

---

## 4. Understanding the Decoding Process

After opening `clue.txt`, I copied the encoded text and moved to the Kali Linux terminal.

I used the Base64 utility to decode the information.

### Command Executed

The command structure used was:

```bash
echo 'ENCODED_STRING' | base64 -d
```

`ENCODED_STRING` is a placeholder for the actual string copied from `clue.txt`.

The original encoded string is visible in my screenshot. I have used a placeholder here to avoid publishing the challenge password in the public repository.

---

## 5. Breaking Down the Command

Understanding each component helps explain exactly how the decoding process works.

### A. `echo`

`echo` is a Linux command used to display text in the terminal.

For example:

```bash
echo "Hello World"
```

Output:

```text
Hello World
```

In my investigation, echo was used to send the copied Base64 string into the next command.

### B. Single Quotes `' '`

The encoded string was placed inside single quotation marks.

Example:

```bash
echo 'SGVsbG8='
```

Single quotes tell the shell to treat the enclosed text literally.

This is useful when the text contains characters that might otherwise have special meanings to the shell.

### C. The Pipe Symbol `|`

The vertical bar is called a **pipe operator**.

It connects two commands by sending the standard output of the first command to the standard input of the second command.

In this case:

```bash
echo 'ENCODED_STRING' | base64 -d
```

The process works as follows:

1. `echo` outputs the encoded string.
2. The pipe `|` passes that output to the next command.
3. `base64 -d` receives the encoded text.
4. The Base64 utility decodes it.
5. The decoded result is displayed in the terminal.

The pipe allows multiple commands to work together without needing an intermediate file.

### D. `base64`

`base64` is a command-line utility available on Linux systems.

It can encode and decode data using Base64.

For example:

```bash
echo 'Hello' | base64
```

This encodes the text.

To reverse the process, the decoding option is required.

### E. `-d`

The `-d` option tells the Base64 utility to decode the supplied data.

Without this option, the utility normally performs encoding instead.

Therefore:

```bash
base64 -d
```

means to decode Base64 data.

---

## 6. Understanding the Complete Command

The complete command can be understood as three main operations:

```text
echo → Pipe → Base64 decoding
```

| Component | Function |
|---|---|
| `echo` | Outputs the encoded text. |
| `'ENCODED_STRING'` | Contains the Base64 data. |
| `|` | Passes the output to another command. |
| `base64` | Starts the Base64 utility. |
| `-d` | Enables decoding. |

This is an example of Linux command chaining using a pipe.

---

## 7. Result of Decoding

After executing the command, the terminal displayed the decoded information.

The result revealed:

- Username: `scarecrow`
- A password associated with the account.

This was a significant discovery because the target machine also had an SSH service running on port 3535.

The decoded information provided the credentials needed to investigate remote access.

**Security note:** The actual password is intentionally redacted from this public walkthrough. The original screenshot should also be edited to hide the password before publishing it.

---

## 8. Why Was This Discovery Important?

Before decoding the clue, I knew that:

- SSH was available on the target.
- The SSH service was running on port 3535.
- A user named `scarecrow` had not yet been accessed.

After decoding the information, I had the credentials required to attempt SSH authentication.

This connected two earlier discoveries:

1. The Nmap scan identified the SSH service.
2. The hidden web file provided the login information.

The next logical step was to attempt a remote SSH connection.

---

## 9. Security Implications

This stage demonstrates why sensitive information should not be stored in publicly accessible files, even if it is Base64-encoded.

Base64 is not a security mechanism.

If credentials are placed inside an accessible file, anyone who discovers the file may be able to decode them.

### Security lessons:

- Avoid storing passwords in publicly accessible directories.
- Do not assume encoded information is protected.
- Restrict access to sensitive files.
- Use proper authentication and access controls.
- Avoid exposing credentials through web applications.
- Use secure secret-management practices.

---

## 10. Evidence and Screenshots

### Screenshot 1 – Hidden Clue File

The screenshot shows the accessible `clue.txt` file inside the hidden directory.

![Hidden Clue](../screenshots/05-hidden-clue1.png)

### Screenshot 2 – Base64 Decoding

The screenshot shows the Base64 decoding command executed in Kali Linux and the resulting information.

**Important:** Redact the actual password before making this screenshot publicly accessible.

![Base64 Decoding](../screenshots/06-base64-decoding.png)

---

## 11. Key Concepts Learned

| Concept | What I learned |
|---|---|
| Base64 | Encoding and decoding text data. |
| `echo` | Displaying text through the terminal. |
| Pipe `|` | Passing the output of one command into another. |
| `base64` | Using the Linux Base64 utility. |
| `-d` | Decoding Base64 data. |
| Credentials | Information used to authenticate a user. |
| Information disclosure | Exposure of information through accessible files. |

---

## 12. Conclusion

The discovery of `clue.txt` was an important turning point in the PumpkinGarden CTF.

By investigating the hidden directory and decoding its contents, I recovered the login information associated with the `scarecrow` account.

This demonstrated how information discovered during web enumeration can be used to progress towards investigating another exposed service.

The most important lesson was that encoding does not equal encryption and that publicly accessible files can expose sensitive information.

**Next Step:** SSH Access – Establish
