# HTTP (HYPER TEXT TRANSFER PROTOCOL)

This refers to a set of rules used for communication with the web servers for transmiting of web page data whether imgages, and vidoess  

## HTTPS (HYPER TEXT TRANSFER PROTOCOL SECURE)

HTTPS is HTTP carried over Transport Layer Security (TLS). TLS protects the confidentiality and integrity of data in transit and helps the browser authenticate the server when certificate and hostname checks succeed. HTTPS does not prove that a website is trustworthy or free from vulnerabilities.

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
**Part:** **Subdomain**; **Example:** `www.`; **Purpose:** A label within the hostname. It does not necessarily identify a separate physical server.
**Part:** **Domain**; **Example:** `tryhackme.com`; **Purpose:** The main registered address.
**Part:** **Port**; **Example:** `:443`; **Purpose:** Which door to connect through.
**Part:** **Path**; **Example:** `/room/dns`; **Purpose:** Which specific page or resource.
**Part:** **Query**; **Example:** `?search=dns&page=2`; **Purpose:** Extra filters sent to the server.
**Part:** **Fragment**; **Example:** `#results`; **Purpose:** Identifies a location or resource fragment handled by the browser. It is generally not sent to the server in the HTTP request.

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
HTTPS → HTTP is protected by TLS in transit when the connection and certificate validation are correctly configured
```

A secure-connection indicator means the browser has established a TLS-protected connection. It does not establish that the website itself is legitimate or safe; phishing sites can also use HTTPS.

---

## URL-Based Attacks

**Attack:** **Phishing**; **Description:** Fake URLs mimicking real ones e.g. `paypa1.com` vs `paypal.com`.
**Attack:** **Open Redirect**; **Description:** `example.com/redirect?url=evil.com` silently sends you to a malicious site.
**Attack:** **SQL Injection**; **Description:** Malicious code injected via query params e.g. `?id=1' OR '1'='1`.
**Attack:** **Directory Traversal**; **Description:** Path manipulation to access restricted files e.g. `/../../../etc/passwd`.
**Attack:** **URL Spoofing**; **Description:** Hiding malicious links behind legitimate-looking anchor text.

---

## Study Checklist

I use this section to review URL components, distinguish HTTP from HTTPS, understand common ports, recognise URL-related attack patterns, and practise inspecting URLs in authorised TryHackMe exercises.

---

# 📡 Making a Request, HTTP Requests & Responses

**Author:** Nicholas Kiyimba | BSc Cybersecurity & Digital Forensics, Nkumba University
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
**Range:** **4xx**; **Meaning:** Client error, such as a malformed request or an access problem. It is not necessarily the user's fault.
**Range:** **5xx**; **Meaning:** Server error (server's fault).

### Most Important Ones

**Code:** **200**; **Meaning:** OK — success.
**Code:** **201**; **Meaning:** Created — new resource made.
**Code:** **301**; **Meaning:** Moved Permanently.
**Code:** **302**; **Meaning:** Temporary Redirect.
**Code:** **400**; **Meaning:** Bad Request.
**Code:** **401**; **Meaning:** Unauthorized — valid authentication credentials are missing or have not been accepted.
**Code:** **403**; **Meaning:** Forbidden — no permission.
**Code:** **404**; **Meaning:** Not Found.
**Code:** **500**; **Meaning:** Internal Server Error.

---

## GET vs POST

GET requests commonly place parameters in the URL query string, while POST requests commonly carry submitted data in the request body. These are common patterns, not absolute rules. A POST body is not hidden from browser developer tools, intercepting proxies, or server-side logging. HTTPS protects data in transit, but it does not make POST data invisible at the endpoints. Passwords should not be placed in URLs because URLs may be retained in browser history and logs. GET is normally bookmarkable, while POST often requires a request body that a bookmark does not preserve.

---

## Cookies

HTTP is stateless at the protocol level. Applications commonly use cookies to carry a session identifier so the server can associate later requests with an authenticated session.

```
Server sends:  Set-Cookie: session=abc123; HttpOnly; Secure
Browser stores it and sends it automatically on every request
Server reads:  Cookie: session=abc123 → "This user is logged in"
```

**Flag:** **HttpOnly**; **Meaning:** JavaScript cannot access the cookie — prevents XSS theft.
**Flag:** **Secure**; **Meaning:** Only sent over HTTPS.
**Flag:** **SameSite**; **Meaning:** Restricts when cookies are sent with cross-site requests and can help mitigate some CSRF attacks. It is not a complete replacement for other CSRF protections.

---

## Full Request Cycle

```
The browser resolves the hostname using DNS or a cached result. It establishes the transport and security connection required by the protocol, then sends an HTTP request. The server processes the request and returns a response, after which the browser interprets the content and may request additional resources. HTTP/1.1 and HTTP/2 normally use TCP, while HTTP/3 uses QUIC over UDP.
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

I use this section to review request and response structure, common HTTP methods and status codes, GET and POST behavior, cookie attributes, and the process of inspecting HTTP traffic in an authorised lab.

---

> Part of my Cybersecurity and Digital Forensics learning journey at Nkumba University
> Connect: LinkedIn | GitHub
