# DNS in Detail

## Introduction

In this room, I studied the Domain Name System (DNS) and how it allows people and applications to use domain names instead of having to remember IP addresses. DNS is a distributed naming system. It provides records that applications and network services can use to locate hosts and other services.

For example, a person may enter `tryhackme.com` into a browser. The browser needs an IP address or other connection information to reach the service. DNS provides a way to obtain that information.

## Domain Name Structure

A domain name is made up of labels separated by dots. The top-level domain (TLD) is the rightmost label. In `tryhackme.com`, `.com` is the TLD and `tryhackme` is the second-level label.

A generic top-level domain (gTLD) is a TLD such as `.com`, `.org`, or `.info`. Country-code top-level domains (ccTLDs) are associated with countries or territories, such as `.ca` for Canada, `.ug` for Uganda, and `.uk` for the United Kingdom. A name such as `co.uk` is a structured domain beneath the `.uk` ccTLD, rather than itself being a ccTLD.

A subdomain is a label to the left of another domain name. For example, in `admin.tryhackme.com`, `admin` is a subdomain of `tryhackme.com`. Organisations can create subdomains to separate services, environments, or parts of their namespace.

## DNS Record Types

DNS is used for more than resolving website names. Different record types provide different kinds of information.

An **A record** associates a hostname with an IPv4 address. An **AAAA record** associates a hostname with an IPv6 address.

A **CNAME record** identifies another domain name as the canonical name for an alias. For example, `store.example.com` might be configured as an alias of `shops.example.net`. A resolver follows the alias to obtain the relevant address records.

An **MX record** identifies the mail exchangers responsible for receiving email for a domain. When someone sends a message to an address such as `user@example.com`, the sending mail system can query the MX records for `example.com` to determine which mail servers accept mail for that domain. MX records include preference values that help determine the order in which mail exchangers should be tried.

A **TXT record** stores text data associated with a domain. TXT records are commonly used for domain verification and email-security policies such as SPF, although they can serve other purposes. A TXT record does not by itself prove that a domain or service is trustworthy.

## What Happens During a DNS Lookup

When I enter a domain name into a browser, the system may first check locally available information, including browser and operating-system caches. If a usable answer is already cached, the system may use it without needing a new recursive lookup.

If the answer is not available locally, the client normally sends a query to a recursive DNS resolver. This resolver may be operated by an internet service provider or by another DNS provider. Examples of public recursive resolvers include Google's `8.8.8.8` and Cloudflare's `1.1.1.1`.

The recursive resolver checks its cache. If it has a valid cached answer, it can return that answer to the client. If it does not, it performs the resolution process on the client's behalf.

The resolver may first contact a root name server. Root servers do not normally provide the final address for an ordinary hostname. Instead, they return a referral directing the resolver to the appropriate top-level-domain name servers. For a name ending in `.com`, the referral identifies the relevant `.com` TLD name servers.

The resolver then queries a TLD name server. The TLD server provides delegation information identifying the authoritative name servers for the domain. The resolver can then query an authoritative name server for the requested record.

The authoritative name server holds the DNS records for the relevant zone and can return the requested record or an appropriate response. The recursive resolver caches the response according to the record's TTL and returns the answer to the original client.

A simplified lookup can be represented as:

```text
Client checks available local caches
              |
              v
       Recursive resolver
              |
        Cache available?
          /       \
        Yes        No
         |          |
         v          v
    Return answer  Root name server
                      |
                      v
                 TLD name server
                      |
                      v
              Authoritative server
                      |
                      v
              Resolver caches answer
                      |
                      v
                Client receives answer
```

This is a simplified example. Real DNS resolution can involve cached delegations, referrals, additional records, aliases, multiple queries, and other details. Not every lookup requires the resolver to contact root, TLD, and authoritative servers because caching may satisfy some or all of the request.

## The Main DNS Components

The **client or stub resolver** is the component on the user's device that requests DNS information. It may use browser or operating-system caches before sending a query to a recursive resolver.

The **recursive resolver** performs DNS resolution on behalf of the client and returns the result. It also caches answers according to their TTL values.

A **root name server** provides referrals to the appropriate TLD name servers. A **TLD name server** provides delegation information for domains beneath that TLD. An **authoritative name server** provides authoritative DNS records for the relevant domain or zone.

## TTL and DNS Caching

TTL means Time To Live. A DNS record's TTL is expressed in seconds and indicates how long a resolver may cache that record before it should be queried again. For example, a TTL of 300 seconds is five minutes, a TTL of 3600 seconds is one hour, and a TTL of 86400 seconds is one day.

A lower TTL can allow changes to be reflected in caches sooner, but it can also lead to more DNS queries. A higher TTL can reduce repeated queries, but cached information may remain in use for longer after a record changes. TTL does not guarantee that every client will refresh at exactly the same moment because different systems and applications can have their own caching behaviour.

## DNS Lookup Tools

The `nslookup` command can be used to query DNS information. For example:

```bash
nslookup www.example.com
```

The response may include IPv4 or IPv6 information, depending on the records returned and the query performed. Other tools, such as `dig`, can provide more detailed DNS query and response information.

WHOIS is different from DNS resolution. WHOIS or related registration-data services can provide information about domain registration, such as the registrar, registration dates, and nameserver details, subject to privacy rules and the registry's available data. WHOIS does not translate a domain name into an IP address.

## DNS and Cybersecurity

DNS information can support reconnaissance and investigation. An analyst may examine which domains a host queried, which answers were returned, and whether the host later communicated with the returned IP addresses. DNS records can also provide information about mail infrastructure and domain-verification settings.

A DNS query alone does not prove that a connection was established or that a domain is malicious. A response may be cached, may contain multiple records, or may return an error or referral rather than an address. I need to correlate DNS evidence with connection records, packet captures, endpoint information, and other logs before drawing conclusions.

DNS can also be abused or manipulated. Examples include malicious domains, DNS spoofing, cache poisoning, and the use of DNS for command-and-control or data transfer. These possibilities make DNS useful during investigations, but unusual DNS activity must still be interpreted in context.

## What I Learned

This room helped me understand that DNS is a distributed naming system rather than one central phone book. A client commonly asks a recursive resolver for information, and the resolver may use cached data or query root, TLD, and authoritative DNS infrastructure to obtain an answer.

I also learned to distinguish the roles of A, AAAA, CNAME, MX, and TXT records, and to understand how TTL values influence caching. The most important point for my later network-forensics work is that DNS provides evidence about name lookups and returned records, but it does not independently prove that a host connected to an address or was compromised.

**Platform:** TryHackMe

**Path:** Pre Security

**Room:** DNS in Detail
