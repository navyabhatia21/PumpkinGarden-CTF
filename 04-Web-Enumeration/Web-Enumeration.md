# 04 – Web Enumeration and Hidden Directory Discovery

## 1. Objective

After completing FTP enumeration, I moved to investigating the HTTP service discovered during the initial Nmap scan.

The target machine was running an Apache web server on TCP port 1515.

The objective of this stage was to:

- Understand how HTTP works.
- Identify the web server running on the target.
- Access the website through the command line and browser.
- Inspect the website's HTML source code.
- Explore publicly accessible directories.
- Identify potentially interesting files and folders.
- Discover the hidden clue that would help progress through the challenge.

---

## 2. Understanding HTTP

HTTP stands for **HyperText Transfer Protocol**.

It is an application-layer protocol used for communication between web browsers and web servers.

Whenever someone opens a website, the browser sends an HTTP request to the web server, and the server responds with the requested content.

For example:

1. A browser requests a webpage.
2. The web server receives the request.
3. The server processes the request.
4. The server sends a response containing webpage content.
5. The browser displays that content.

In this challenge, I used HTTP to communicate with the web server running on PumpkinGarden.

### What is a web server?

A web server is software that receives requests from clients and delivers webpages or other resources.

In this challenge, the web server software identified by Nmap was Apache.

---

## 3. Understanding Apache HTTP Server

Apache HTTP Server is an open-source web server software.

It is used to host websites and deliver web content to users.

During the initial Nmap scan, the following information was identified:

```text
Apache httpd 2.4.7 (Ubuntu)
```

Breaking it down:

- `Apache`: Name of the web server software.
- `httpd`: Stands for HTTP daemon, the server process that handles HTTP requests.
- `2.4.7`: Version of Apache identified by Nmap.
- `Ubuntu`: Operating system information associated with the service identification.

Why is this information useful?

Knowing which web server software is running provides useful context during security assessments.

Security analysts can investigate its configuration, version and exposed functionality.

However, identifying a software version alone does not prove that the server is vulnerable.

---

## 4. Accessing the Web Server Using curl

### Command Executed

```bash
curl http://192.168.56.107:1515/
```

I used this command in the Kali Linux terminal to communicate with the target's web server.

### What is curl?

`curl` is a command-line tool used to transfer data to or from servers using different network protocols.

It can communicate with web servers without requiring a graphical browser.

It is particularly useful during web enumeration because it allows security analysts to inspect server responses directly from the terminal.

### Word-by-Word Command Explanation

#### A. `curl`

Starts the curl utility.

It tells Kali Linux that I want to send a request to a specified URL.

#### B. `http://`

This specifies the communication protocol.

- `http` means HyperText Transfer Protocol.
- `://` separates the protocol from the address.

HTTP is used to request and transfer webpage content.

#### C. `192.168.56.107`

This is the IP address of the PumpkinGarden target machine.

It identifies the server to which the request is being sent.

#### D. `:1515`

The colon separates the IP address from the port number.

`1515` is the port on which the target's HTTP service was running.

A web server commonly uses port 80 for HTTP, but this challenge used the non-standard port 1515.

#### E. `/`

This represents the root path of the website.

It requests the main page available at the root of the web server.

### Why Did I Use curl?

I wanted to inspect the response returned by the web server.

Using curl allowed me to view the webpage's HTML directly in the terminal.

This helped me understand what information the server was providing.

---

## 5. Understanding the HTML Response

After executing the curl command, the terminal displayed HTML code.

This indicated that the server had returned the webpage's HTML content.

### What is HTML?

HTML stands for **HyperText Markup Language**.

It is the standard markup language used to structure content on webpages.

HTML uses tags to define different elements such as:

- Headings.
- Paragraphs.
- Images.
- Links.
- Page titles.
- Other webpage content.

### Understanding Some HTML Elements Found During Investigation

#### A. `<html>`

This is the root element of an HTML document.

It contains the entire webpage structure.

#### B. `<head>`

Contains information about the webpage that is not normally displayed as the main page content.

It can include the page title, metadata, stylesheets and other resources.

#### C. `<title>`

Defines the title of the webpage.

The source contained:

```html
<title>Mission-Pumpkin</title>
```

This identified the webpage as Mission-Pumpkin.

#### D. `<link>`

The source included:

```html
<link rel="icon" href="/img/favicon.ico" type="image/gif" sizes="16x16">
```

This element links an external resource to the webpage.

In this example:

- `rel="icon"` identifies the resource as the webpage's icon.
- `href="/img/favicon.ico"` specifies the icon's location.
- `type="image/gif"` specifies its declared media type.
- `sizes="16x16"` specifies the intended icon dimensions.

The `/img/` path was an early indication that the website contained an image directory.

#### E. `<style>`

This tag contains CSS styling instructions.

CSS stands for Cascading Style Sheets.

It controls the visual appearance of webpages, including colours, fonts, spacing and layout.

#### F. `<body>`

Contains the main visible content of the webpage.

For example, text, images and other elements displayed to visitors are generally placed inside the body.

#### G. `<img>`

This tag displays an image on a webpage.

The source contained:

```html
<img src="img/pumpkin.gif" class="center" />
```

Breaking it down:

- `<img>`: Defines an image element.
- `src`: Specifies the image location.
- `"img/pumpkin.gif"`: The relative path to the image.
- `class="center"`: Associates the image with a CSS class named `center`.
- `/>`: Closes the image element.

This provided another indication that the website used resources stored in the `img` directory.

---

## 6. Understanding the Website's Message

The HTML source also contained the text displayed on the webpage.

The message included:

```text
My dear friend, I ♥ to sit on a pumpkin and have it all to myself,
rather than sitting with a crowd on a velvet cushion.

So, is it better you get one for yourself.

Please Don't disturb me...

I can't help you in getting your pumpkin.
But, I found the route map to PumpkinGarden somewhere under the hood.
```

### Interpreting the Message

The message was written as part of the challenge.

The important phrase was:

```text
I found the route map to PumpkinGarden somewhere under the hood.
```

The expression "under the hood" suggested that additional information might be available behind the visible webpage.

This encouraged me to investigate the website's underlying files and directories rather than relying only on the displayed content.

---

## 7. Opening the Website in Firefox

After inspecting the HTML response through curl, I opened the website using Firefox.

The browser displayed the Mission-Pumpkin webpage.

The visible page contained:

- A pumpkin-themed image.
- The heading "Taste a pumpkin".
- A message about finding the route map.
- A hint suggesting that additional information was available somewhere underneath the visible website.

### Why Use Both curl and Firefox?

Both tools helped investigate the same web server, but they served different purposes.

**curl:**
- Displays the server response in the terminal.
- Allows direct inspection of HTML.
- Helps identify information in the returned source.

**Firefox:**
- Displays the webpage visually.
- Makes it easier to explore links and directories.
- Helps understand how the website appears to a normal visitor.

Using both provided a better understanding of the website.

---

## 8. Discovering the /img Directory

While inspecting the webpage, I noticed that the HTML referenced an image directory named:

```text
/img
```

I opened the following URL in Firefox:

```text
http://192.168.56.107:1515/img/
```

The browser displayed a directory listing.

### What is a Directory Listing?

A directory listing is a webpage that displays the files and folders contained within a particular server directory.

It may appear when:

- A user requests a directory.
- The directory does not contain a default index page.
- The web server is configured to allow directory indexing.

Directory listings can be useful for legitimate file browsing.

However, when improperly configured, they may expose files and folders that reveal information about a website.

### What Did I Discover?

The `/img/` directory displayed the following entries:

```text
Index of /img

PumpkinGarden.jpeg
favicon.ico
hidden_secret/
pumpkin.gif
pumpkins1.jpg
pumpkins2.jpeg
```

### Understanding the Findings

| Entry | Meaning |
|---|---|
| `PumpkinGarden.jpeg` | JPEG image file. |
| `favicon.ico` | Website icon file. |
| `hidden_secret/` | Directory that appeared interesting for further investigation. |
| `pumpkin.gif` | GIF image file. |
| `pumpkins1.jpg` | JPEG image file. |
| `pumpkins2.jpeg` | JPEG image file. |

The most interesting discovery was:

```text
hidden_secret/
```

Its name suggested that it might contain additional information relevant to the challenge.

I decided to investigate it further.

---

## 9. Investigating the hidden_secret Directory

I opened:

```text
http://192.168.56.107:1515/img/hidden_secret/
```

The server displayed another directory listing.

This time, it contained:

```text
Index of /img/hidden_secret

clue.txt
```

### What Did This Mean?

I had discovered another accessible directory inside the website.

The directory contained a text file named `clue.txt`.

This was important because the challenge had already suggested that a route map was hidden somewhere within the website.

The discovery of a file explicitly named `clue.txt` made it the next logical resource to investigate.

---

## 10. Understanding Directory Paths

It is important to understand how the discovered paths relate to one another.

The directory structure was:

```text
/
└── img/
    ├── PumpkinGarden.jpeg
    ├── favicon.ico
    ├── hidden_secret/
    │   └── clue.txt
    ├── pumpkin.gif
    ├── pumpkins1.jpg
    └── pumpkins2.jpeg
```

### What is a Directory?

A directory is a location used to organize files and other directories.

It is similar to a folder on a Windows computer.

### What is a Subdirectory?

A subdirectory is a directory located inside another directory.

In this example:

- `/img/` is a directory.
- `/img/hidden_secret/` is a subdirectory inside `/img/`.
- `clue.txt` is a file inside that subdirectory.

Understanding directory structures makes it easier to navigate websites and investigate exposed resources.

---

## 11. Why Was This Stage Important?

This stage demonstrated how a seemingly ordinary webpage can contain additional information that is not immediately visible to visitors.

The investigation progressed through several observations:

1. Nmap identified an HTTP service.
2. curl retrieved the HTML response.
3. The HTML revealed information about the webpage and its image resources.
4. Firefox displayed the webpage.
5. The `/img/` directory exposed a directory listing.
6. The directory listing revealed `hidden_secret/`.
7. The subdirectory contained `clue.txt`.

Each discovery provided a reason to investigate the next resource.

This is an example of systematic web enumeration.

---

## 12. Security Concepts Learned

### Web Enumeration

The process of investigating a web application or server to identify accessible resources, directories and information.

### HTML Inspection

Examining the underlying webpage source to understand its structure and identify referenced resources.

### Directory Listing

A web-server feature that displays the contents of a directory.

### Information Disclosure

The exposure of information that may help an unauthorized person understand or investigate a system.

### Relative Paths

Paths that identify a resource relative to the current webpage or directory.

### Apache Directory Indexing

Apache can be configured to display directory contents when directory indexing is enabled and no default index document takes precedence.

---

## 13. Evidence and Screenshots

### Screenshot 1 – HTML Source Using curl

The screenshot shows the curl command and the HTML response returned by the web server.

![HTML source using curl](../screenshots/04-web-enumeration1.png)

### Screenshot 2 – Mission-Pumpkin Webpage

The screenshot shows the webpage as displayed in Firefox.

![Mission Pumpkin webpage](../screenshots/04-web-enumeration2.png)

### Screenshot 3 – HTML Source in Firefox

The screenshot shows the underlying HTML source of the webpage.

![HTML source in Firefox](../screenshots/04-web-enumeration3.png)

### Screenshot 4 – /img Directory Listing

The screenshot shows the publicly accessible image directory and its contents, including `hidden_secret/`.

![Image directory listing](../screenshots/04-web-enumeration4.png)

---

## 14. Conclusion

Web enumeration was an important stage of the PumpkinGarden CTF.

By examining the web server through curl and Firefox, I identified the webpage's HTML structure and discovered additional resources.

The publicly accessible `/img/` directory revealed a subdirectory named `hidden_secret/`, which contained a file called `clue.txt`.

This demonstrated how directory listings and exposed files can provide useful information during a security investigation.

The discovery of `clue.txt` provided the next direction for the challenge.

**Next Step:** Investigating the hidden clue and understanding Base64 decoding.
