# 🌍 How Websites Work

**Author:** Nicholas Kiyimba| BSc Cybersecurity & Digital Forensics, Nkumba University
**Topic:** Website Structure, Stack & Security
**Source:** TryHackMe + Personal Study Notes
**Last Updated:** June 2026

---

## The Three Building Blocks

Every website is built from three core technologies:

**Layer:** **Structure**; **Technology:** HTML; **Role:** The content and skeleton of the page.
**Layer:** **Design**; **Technology:** CSS; **Role:** How everything looks — colours, fonts, layout.
**Layer:** **Behaviour**; **Technology:** JavaScript; **Role:** Makes the page interactive and dynamic.

```
HTML  →  "There is a button here"
CSS   →  "The button is blue and rounded"
JS    →  "When clicked, show a popup"
```

---

## What Happens When You Visit a Website

```
When I enter a website address, the browser first determines how to reach the hostname, usually by using DNS or a cached address. It then establishes a connection using the protocol required by the website. For HTTP/1.1 and HTTP/2 this normally involves TCP and TLS for HTTPS, while HTTP/3 uses QUIC over UDP. The browser sends an HTTP request, and the server returns a response that may contain HTML. The browser parses the HTML, discovers referenced resources such as stylesheets, scripts, and images, requests those resources when needed, and renders the page. A successful response is not always `200 OK`, and a page may require multiple requests and responses before it is fully displayed.
```

---

## Static vs Dynamic Websites

### Static
Server sends the same pre-written files to everyone.
No database needed; Fast and simple; Examples: portfolios, documentation.

### Dynamic
Server generates a custom page per user based on a database query.
Powered by a backend language; Connected to a database; Examples: Gmail, Facebook, TryHackMe, online banking.

---

## The Full Stack

```
┌──────────────────────────────────┐
│  FRONTEND — HTML + CSS + JS      │  ← Runs in your browser
├──────────────────────────────────┤
│  BACKEND — PHP / Python / Node   │  ← Logic on the server
├──────────────────────────────────┤
│  DATABASE — MySQL / MongoDB      │  ← Stores all data
└──────────────────────────────────┘
```

---

## Web Servers

Software that listens for HTTP requests and sends back responses.

**Server:** **Apache**; **Notes:** Most common, open source.
**Server:** **Nginx**; **Notes:** Fast and lightweight.
**Server:** **IIS**; **Notes:** Microsoft / Windows servers.
**Runtime:** **Node.js**; **Notes:** A JavaScript runtime commonly used to build server-side applications. Node.js is not itself a web server product in the same sense as Apache, Nginx, or IIS.

---

## How a Login Works

```
1. You submit username + password via POST request
2. Server queries database — does this user exist?
3. Server checks the password hash
4. If correct → server creates a session
5. Server sends Set-Cookie: session=abc123
6. Browser stores and sends cookie on every request
7. Server recognises you as logged in ✅
```

---

## Common Web Vulnerabilities

**Vulnerability:** **SQL Injection**; **What Gets Exploited:** User input injected into database queries.
**Vulnerability:** **XSS**; **What Gets Exploited:** JavaScript injected into HTML responses.
**Vulnerability:** **CSRF**; **What Gets Exploited:** Cookies sent automatically with forged requests.
**Vulnerability:** **IDOR**; **What Gets Exploited:** Predictable IDs used to access others' data.
**Vulnerability:** **Broken Authentication**; **What Gets Exploited:** Weak session or password handling.
**Vulnerability:** **File Inclusion**; **What Gets Exploited:** Server loading unintended files.

---

## Study Checklist

I use this room to review the roles of HTML, CSS, and JavaScript, distinguish static and dynamic websites, explain the request-to-render process, describe the roles of web servers and databases, understand login sessions, and recognise common web application vulnerabilities.

---

> Part of my Cybersecurity and Digital Forensics learning journey at Nkumba University
> Connect: LinkedIn | GitHub
