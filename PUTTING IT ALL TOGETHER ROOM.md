# 🧩 Putting It All Together, Web & Networking Fundamentals

**Author:** Nicholas Kiyimba | BSc Cybersecurity & Digital Forensics, Nkumba University
**Topic:** Complete Web & Networking Fundamentals Summary
**Source:** TryHackMe + Personal Study Notes
**Last Updated:** June 2026

---

## Table of Contents

[DNS — Domain Name System](#1-dns--domain-name-system); [URLs — Uniform Resource Locators](#2-urls--uniform-resource-locators); [HTTP Requests & Responses](#3-http-requests--responses); [How Websites Work](#4-how-websites-work); [Load Balancers](#5-load-balancers); [CDN — Content Delivery Network](#6-cdn--content-delivery-network); [Databases](#7-databases); [WAF — Web Application Firewall](#8-waf--web-application-firewall); [The Complete Picture](#9-the-complete-picture); [Study Checklist](#10-study-checklist).

---

## 1. DNS, Domain Name System

DNS translates human-readable domain names into IP addresses computers can use.

**How a DNS request travels:**

```
Your Browser → Recursive Resolver → Root Server → TLD Server → Authoritative Server → IP returned
```

**Key DNS Records:**

**Record:** **A**; **Purpose:** Maps domain to IPv4 address.
**Record:** **MX**; **Purpose:** Directs incoming email to the right server.
**Record:** **TXT**; **Purpose:** Stores verification info and email security (SPF, DKIM, DMARC).
**Record:** **CNAME**; **Purpose:** Alias — points one domain to another.

**TTL (Time To Live)**, controls how long a DNS answer is cached in seconds before it must be looked up again.

---

## 2. URLs, Uniform Resource Locators

A URL is the full address used to locate a specific resource on the internet.

```
https://www.tryhackme.com:443/room/dns?search=dns&page=2#results
  │        │        │      │     │            │             │
Protocol Subdomain Domain Port  Path        Query        Fragment
```

**Part:** **Protocol**; **Purpose:** How to communicate (`http`, `https`, `ftp`).
**Part:** **Subdomain**; **Purpose:** Section of the site (`www`, `mail`, `api`).
**Part:** **Domain**; **Purpose:** The main registered address.
**Part:** **Port**; **Purpose:** Which door to connect through (80=HTTP, 443=HTTPS).
**Part:** **Path**; **Purpose:** Which page or resource.
**Part:** **Query**; **Purpose:** Extra parameters sent to the server.
**Part:** **Fragment**; **Purpose:** Jump to a section within the page (browser only).

> HTTPS = encrypted. HTTP = plaintext. Always look for the padlock.

---

## 3. HTTP Requests & Responses

HTTP is the language browsers and servers use to communicate.

**A basic request:**
```
GET /index.html HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0
Cookie: session=abc123
```

**HTTP Methods:**

**Method:** **GET**; **Action:** Fetch data.
**Method:** **POST**; **Action:** Send data.
**Method:** **PUT**; **Action:** Update data.
**Method:** **DELETE**; **Action:** Remove data.

**Key Status Codes:**

**Code:** **200**; **Meaning:** OK — success.
**Code:** **301**; **Meaning:** Moved Permanently.
**Code:** **401**; **Meaning:** Unauthorised.
**Code:** **403**; **Meaning:** Forbidden.
**Code:** **404**; **Meaning:** Not Found.
**Code:** **500**; **Meaning:** Internal Server Error.

**GET vs POST:**

GET requests commonly place parameters in the URL query string, while POST requests commonly carry submitted data in the request body. A POST body is not hidden from browser developer tools, proxies, or server-side logging. HTTPS protects data in transit but does not make request data invisible at the endpoints.

**Cookies** keep you logged in across requests. Key security flags:
`HttpOnly` — blocks JavaScript from reading the cookie; `Secure` — only sent over HTTPS; `SameSite` — protects against CSRF attacks.

---

## 4. How Websites Work

Every website is built from three layers:

**Layer:** Structure; **Technology:** HTML; **Role:** Content and skeleton.
**Layer:** Design; **Technology:** CSS; **Role:** Colours, fonts, layout.
**Layer:** Behaviour; **Technology:** JavaScript; **Role:** Interactivity and logic.

**Static websites**, same files sent to everyone. No database needed.
**Dynamic websites**, pages built on the fly from a database per user.

**The Full Stack:**
```
┌─────────────────────────────────┐
│  FRONTEND — HTML + CSS + JS     │  ← Runs in your browser
├─────────────────────────────────┤
│  BACKEND — PHP / Python / Node  │  ← Business logic
├─────────────────────────────────┤
│  DATABASE — MySQL / MongoDB     │  ← Stores all data
└─────────────────────────────────┘
```

---

## 5. Load Balancers

When a website gets millions of visitors, one server cannot handle it all. A **load balancer** sits in front of multiple servers and **distributes incoming traffic** across them.

```
                  ┌─────────────┐
                  │             │──► Server 1
User Request ───► │ Load        │
                  │ Balancer    │──► Server 2
                  │             │
                  └─────────────┘──► Server 3
```

**What load balancers do:**

**Function:** **Traffic distribution**; **Description:** Spreads requests so no single server is overwhelmed.
**Function:** **Health checks**; **Description:** Periodically checks whether a server or service is responding according to configured criteria. A failed health check can cause the load balancer to stop sending new traffic to that backend.
**Function:** **Failover**; **Description:** Automatically removes failed servers from the rotation.
**Function:** **Session persistence**; **Description:** Ensures the same user always hits the same server if needed.

**Load balancing methods:**

**Method:** **Round Robin**; **How it works:** Sends each request to the next server in turn.
**Method:** **Least Connections**; **How it works:** Sends to whichever server has fewest active connections.
**Method:** **IP Hash**; **How it works:** Uses a hash of the client IP address to select a backend. This can provide persistence in some configurations, but it does not guarantee that every request from a user always reaches the same server in all circumstances.

> Load balancers improve **availability**, **reliability**, and **scalability** of websites.

---

## 6. CDN, Content Delivery Network

A **CDN** is a distributed network of edge locations that can cache and deliver content closer to users. It commonly caches static resources such as images, CSS, JavaScript, and video, and can also accelerate some dynamic content depending on the service and configuration.

```
Without CDN:
User in Kampala ──────────────────────► Server in USA (high latency)

With CDN:
User in Kampala ──► CDN Node in Nairobi ──► Content delivered fast ✅
```

**What CDNs do:**

**Function:** **Caching**; **Description:** Stores static files at edge locations globally.
**Function:** **Speed**; **Description:** Can deliver cached content from a suitable nearby edge location, reducing latency and load on the origin.
**Function:** **Reduces load**; **Description:** Origin server only handles dynamic requests.
**Function:** **DDoS mitigation**; **Description:** Some CDN providers offer distributed traffic filtering and DDoS mitigation, but protection depends on the provider's service and configuration.
**Function:** **Availability**; **Description:** Distributed edge infrastructure can improve resilience, but availability depends on the CDN design, origin availability, and failover configuration.

**Popular CDNs:** Cloudflare, AWS CloudFront, Akamai, Fastly

A CDN can improve performance and may provide additional security services. A CDN is not automatically a WAF, although some providers offer WAF functionality as a separate or integrated service.

---

## 7. Databases

A **database** stores all the persistent data a website needs, user accounts, posts, messages, transactions.

**Two main types:**

### Relational (SQL)
Data is stored in structured tables with rows and columns.

```sql
SELECT * FROM users WHERE username = 'nicholas';
```

**Database:** **MySQL**; **Notes:** Most common for web apps.
**Database:** **PostgreSQL**; **Notes:** Advanced features, highly reliable.
**Database:** **SQLite**; **Notes:** Lightweight, used in small apps.

### Non-Relational (NoSQL)
Data stored as flexible documents, key-value pairs, or graphs.

```json
{ "username": "nicholas", "role": "admin", "joined": "2024" }
```

**Database:** **MongoDB**; **Notes:** Document-based, very flexible.
**Database:** **Redis**; **Notes:** Key-value store, used for caching and sessions.

**How a database fits in a request:**
```
Browser sends request
      ↓
Backend receives it
      ↓
Backend queries database ("Get user with ID 5")
      ↓
Database returns data
      ↓
Backend builds response and sends back to browser
```

SQL injection can occur when an application incorporates untrusted input into SQL statements in a way that allows the input to alter query structure. Parameterized queries are the primary defence for user-supplied values; input filtering alone is not a reliable substitute.

---

## 8. WAF, Web Application Firewall

A **WAF (Web Application Firewall)** is deployed in front of or alongside a web application to inspect HTTP traffic and apply rules intended to detect or block selected application-layer attacks. It may not inspect every request in every architecture, and it cannot reliably block all malicious activity.

```
Internet ──► WAF (inspects traffic) ──► Web Server
                    │
              Blocks attacks:
              SQL Injection
              XSS
              DDoS
              Bad bots
```

**What a WAF does:**

**Function:** **Filters requests**; **Description:** Inspects headers, cookies, query strings, and body.
**Function:** **Attack detection and filtering**; **Description:** Uses rules and other detection methods to identify some patterns associated with attacks such as SQL injection and cross-site scripting. A WAF is not a complete defence against these vulnerabilities and does not replace secure application code or dedicated CSRF protections.
**Function:** **Rate limiting**; **Description:** Can restrict requests that exceed configured thresholds. Rate limiting may reduce some abusive traffic but is not, by itself, comprehensive DDoS protection.
**Function:** **Geo-blocking**; **Description:** Can block traffic from specific countries.
**Function:** **Logging**; **Description:** Records all traffic for analysis and incident response.

**WAF vs Firewall:**

**:** Operates at; **Firewall:** Network layer (Layer 3/4); **WAF:** Application layer (Layer 7).
**:** Understands; **Firewall:** IP addresses and ports; **WAF:** HTTP requests and responses.
**:** Protects against; **Firewall:** Port scans, network attacks; **WAF:** SQLi, XSS, web app attacks.

**Popular WAFs:** Cloudflare WAF, AWS WAF, ModSecurity, Imperva

A WAF is one layer in a defence-in-depth strategy. It should complement secure coding, authentication and authorisation controls, patching, monitoring, and other network and application protections.

---

## 9. The Complete Picture

When you visit a website, here is everything working together:

```
You type https://www.example.com
              │
              ▼
        DNS Resolution
        (Domain → IP address)
              │
              ▼
        CDN Check
        (Is a cached copy nearby? Serve it fast)
              │
              ▼
        Load Balancer
        (Which server should handle this request?)
              │
              ▼
        WAF
        (Is this request safe? Block if malicious)
              │
              ▼
        Web Server (Apache / Nginx)
        (Receives the HTTP request)
              │
              ▼
        Backend (PHP / Python / Node.js)
        (Processes logic, queries database)
              │
              ▼
        Database (MySQL / MongoDB)
        (Returns requested data)
              │
              ▼
        Response travels back through the stack
              │
              ▼
        Your browser renders HTML + CSS + JS ✅
```

---

## 10. Study Checklist

**DNS**
I use this section to review DNS resolution, common DNS record types, TTL, and caching.

**URLs**
I use this section to review URL components, HTTP and HTTPS, and common URL-related attack patterns.

**HTTP**
I use this section to review HTTP methods, status codes, GET and POST behavior, and cookie handling.

**Websites**
I use this section to review front-end technologies, static and dynamic websites, and application sessions.

**Infrastructure**
I use this section to review load balancing, CDN behavior, relational and non-relational databases, and the role of a WAF.

**Practical (Kali Linux)**
I use this section to review DNS lookups with `nslookup` and `dig`, HTTP inspection with Burp Suite, browser developer tools, and further authorised web fundamentals practice.

---

> Part of my Cybersecurity and Digital Forensics learning journey at Nkumba University
> Connect: LinkedIn | GitHub
