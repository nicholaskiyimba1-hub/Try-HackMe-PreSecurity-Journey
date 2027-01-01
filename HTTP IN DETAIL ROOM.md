# HTTP (HYPER TEXT TRANSFER PROTOCOL)

This refers to a set of rules used for communication with the web servers for transmiting of web page data whether imgages, and vidoess  

## HTTPS (HYPER TEXT TRANSFER PROTOCOL SECURE)

This is the secure version of the **HTTP** through encryption. On top of  providing a secure connection, it also provides assurenece that the user is accessing the actual requsted page.

# 🔗 URLs, Uniform Resource Locators

**Author:** Nicholas Kiyimba | BSc Cybersecurity & Digital Forensics, Nkumba University
**Topic:** URL Structure & Cybersecurity Relevance
**Source:** TryHackMe + Personal Study Notes
**Last Updated:** June 2026

---

## What is a URL?

A **URL (Uniform Resource Locator)** is the full address you type into a browser to visit a specific place on the internet.

> Like a physical address, it tells your browser exactly where to go and how to get there.

---

## Anatomy of a URL

```
https://www.tryhackme.com:443/room/dns?search=dns&page=2#results
  │        │        │      │    │              │            │
Protocol Subdomain Domain Port Path         Query        Fragment
```

**Part:** **Protocol**; **Example:** `https://`; **Purpose:** How to communicate with the server.
**Part:** **Subdomain**; **Example:** `www.`; **Purpose:** Which section or server of the site.
**Part:** **Domain**; **Example:** `tryhackme.com`; **Purpose:** The main registered address.
**Part:** **Port**; **Example:** `:443`; **Purpose:** Which door to connect through.
**Part:** **Path**; **Example:** `/room/dns`; **Purpose:** Which specific page or resource.
**Part:** **Query**; **Example:** `?search=dns&page=2`; **Purpose:** Extra filters sent to the server.
**Part:** **Fragment**; **Example:** `#results`; **Purpose:** Jump to a section within the page (browser only).

---

## Key Parts Explained

### Protocol
Defines how the browser communicates with the server.

**Protocol:** `http://`; **Use:** Unencrypted web traffic.
**Protocol:** `https://`; **Use:** Encrypted with TLS — secure.
**Protocol:** `ftp://`; **Use:** File transfers.
**Protocol:** `ssh://`; **Use:** Secure remote access.

### Subdomain
Sits before the main domain and points to a specific server or section.
Common examples: `www`, `mail`, `api`, `admin`, `blog`

### Port
Acts like a door number. Usually hidden because browsers fill it in automatically.

**Port:** 80; **Service:** HTTP.
**Port:** 443; **Service:** HTTPS.
**Port:** 22; **Service:** SSH.
**Port:** 53; **Service:** DNS.
**Port:** 21; **Service:** FTP.

### Query Parameters
Start with `?` and pass extra data to the server.
```
?search=dns&page=2
 └─ key=value pairs separated by &
```

---

## HTTP vs HTTPS

```
HTTP  → Data travels in PLAINTEXT → vulnerable to interception
HTTPS → Data is ENCRYPTED with TLS → safe for sensitive data
```

> Always look for HTTPS and the padlock icon. HTTP is a red flag in cybersecurity.

---

## URL-Based Attacks

**Attack:** **Phishing**; **Description:** Fake URLs mimicking real ones e.g. `paypa1.com` vs `paypal.com`.
**Attack:** **Open Redirect**; **Description:** `example.com/redirect?url=evil.com` silently sends you to a malicious site.
**Attack:** **SQL Injection**; **Description:** Malicious code injected via query params e.g. `?id=1' OR '1'='1`.
**Attack:** **Directory Traversal**; **Description:** Path manipulation to access restricted files e.g. `/../../../etc/passwd`.
**Attack:** **URL Spoofing**; **Description:** Hiding malicious links behind legitimate-looking anchor text.

---

## Study Checklist

[ ] Be able to label every part of a URL; [ ] Know the difference between HTTP and HTTPS; [ ] Understand what ports are and why they matter; [ ] Recognise common URL-based attack patterns; [ ] Practice inspecting URLs on TryHackMe rooms.

---

# 📡 Making a Request, HTTP Requests & Responses

**Author:** Nicholas Ssemakula | BSc Cybersecurity & Digital Forensics, Nkumba University
**Topic:** HTTP Request & Response Cycle
**Source:** TryHackMe + Personal Study Notes
**Last Updated:** June 2026

---

## What is a Request?

When you type a URL and press Enter, your browser sends an **HTTP request** to a web server. The server sends back a **response**.

```
CLIENT (Browser) ──── HTTP REQUEST ────> SERVER
CLIENT (Browser) <─── HTTP RESPONSE ─── SERVER
```

> Like ordering food, you place an order (request), the kitchen prepares it and sends it back (response).

---

## A Raw HTTP Request

```
GET /index.html HTTP/1.1
Host: www.tryhackme.com
User-Agent: Mozilla/5.0
Accept-Language: en-US
Cookie: session=abc123
```

**Part:** **Method**; **Example:** `GET`; **Meaning:** What action you want.
**Part:** **Path**; **Example:** `/index.html`; **Meaning:** Which resource you want.
**Part:** **HTTP Version**; **Example:** `HTTP/1.1`; **Meaning:** Protocol version.
**Part:** **Headers**; **Example:** `Host`, `Cookie` etc.; **Meaning:** Extra metadata.

---

## HTTP Methods

**Method:** **GET**; **Action:** Fetch / retrieve data.
**Method:** **POST**; **Action:** Send data to the server.
**Method:** **PUT**; **Action:** Update existing data.
**Method:** **DELETE**; **Action:** Remove data.
**Method:** **PATCH**; **Action:** Partially update data.

> GET and POST are the most important to understand first.

---

## Common Request Headers

**Header:** `Host`; **Purpose:** Which website you are requesting.
**Header:** `User-Agent`; **Purpose:** Identifies your browser and OS.
**Header:** `Cookie`; **Purpose:** Sends saved cookies to the server.
**Header:** `Authorization`; **Purpose:** Sends credentials or tokens.
**Header:** `Content-Type`; **Purpose:** Type of data being sent in the body.
**Header:** `Referer`; **Purpose:** The page you came from.

---

## HTTP Response

```
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session=abc123; HttpOnly

<!DOCTYPE html>
<html><body>Welcome</body></html>
```

---

## Status Codes

**Range:** **2xx**; **Meaning:** Success.
**Range:** **3xx**; **Meaning:** Redirect.
**Range:** **4xx**; **Meaning:** Client error (your fault).
**Range:** **5xx**; **Meaning:** Server error (server's fault).

### Most Important Ones

**Code:** **200**; **Meaning:** OK — success.
**Code:** **201**; **Meaning:** Created — new resource made.
**Code:** **301**; **Meaning:** Moved Permanently.
**Code:** **302**; **Meaning:** Temporary Redirect.
**Code:** **400**; **Meaning:** Bad Request.
**Code:** **401**; **Meaning:** Unauthorised — login required.
**Code:** **403**; **Meaning:** Forbidden — no permission.
**Code:** **404**; **Meaning:** Not Found.
**Code:** **500**; **Meaning:** Internal Server Error.

---

## GET vs POST

**:** Data location; **GET:** In the URL; **POST:** In the request body.
**:** Visible; **GET:** Yes — in address bar; **POST:** No — hidden.
**:** Bookmarkable; **GET:** Yes; **POST:** No.
**:** Use for; **GET:** Fetching pages, searching; **POST:** Login forms, file uploads.
**:** Safe for passwords; **GET:** No; **POST:** Yes.

---

## Cookies

HTTP is **stateless**, the server forgets you after every request. Cookies solve this.

```
Server sends:  Set-Cookie: session=abc123; HttpOnly; Secure
Browser stores it and sends it automatically on every request
Server reads:  Cookie: session=abc123 → "This user is logged in"
```

**Flag:** **HttpOnly**; **Meaning:** JavaScript cannot access the cookie — prevents XSS theft.
**Flag:** **Secure**; **Meaning:** Only sent over HTTPS.
**Flag:** **SameSite**; **Meaning:** Prevents cross-site request forgery (CSRF).

---

## Full Request Cycle

```
1. You type https://tryhackme.com
2. DNS resolves domain to IP address
3. Browser opens TCP connection (port 443)
4. TLS handshake — encryption established
5. Browser sends HTTP GET request
6. Server processes and responds with 200 OK + HTML
7. Browser renders the page
```

---

## Security Relevance

**Attack:** **SQL Injection**; **What It Exploits:** Query parameters or POST body.
**Attack:** **XSS**; **What It Exploits:** Response content rendered in browser.
**Attack:** **CSRF**; **What It Exploits:** Cookies sent automatically with requests.
**Attack:** **IDOR**; **What It Exploits:** Manipulating path or parameters to access others' data.
**Attack:** **Man-in-the-Middle**; **What It Exploits:** Intercepting unencrypted HTTP traffic.

---

## Study Checklist

[ ] Understand the difference between a request and a response; [ ] Know all HTTP methods and when to use them; [ ] Memorise the key status codes; [ ] Understand the difference between GET and POST; [ ] Know what cookies are and the security flags; [ ] Intercept a real HTTP request using Burp Suite on Kali Linux.

---

> Part of my Cybersecurity and Digital Forensics learning journey at Nkumba University
> Connect: LinkedIn | GitHub
