# DNS and Related Network Concepts

**Author:** Nicholas Kiyimba

**Topic:** DNS fundamentals and related email-security records

## 1. What DNS Is

The Domain Name System (DNS) is a distributed naming system. It allows people and applications to use domain names, such as `www.example.com`, while network communication can use IP addresses to locate the relevant hosts and services.

DNS is often compared to a phone book, but it provides more than IP address lookups. It also stores information about mail exchangers, aliases, authoritative name servers, and other domain-related data.

## 2. Domain Name Structure

A domain name is made up of labels separated by dots. The top-level domain (TLD) is the rightmost label. In `example.com`, `.com` is the TLD and `example` is the second-level label.

Generic top-level domains include names such as `.com`, `.org`, and `.info`. Country-code top-level domains are associated with countries or territories, such as `.ca` for Canada, `.ug` for Uganda, and `.uk` for the United Kingdom. A name such as `co.uk` is a structured domain beneath the `.uk` ccTLD, rather than itself being a ccTLD.

A subdomain is a label to the left of another domain name. For example, `admin.example.com` is a subdomain of `example.com`.

## 3. DNS Records

DNS records are data stored in DNS zones. Different record types provide different information.

An **A record** associates a hostname with an IPv4 address. For example, an A record for `example.com` could return `93.184.216.34`.

An **AAAA record** associates a hostname with an IPv6 address.

A **CNAME record** identifies another domain name as the canonical name for an alias. A resolver follows the alias to obtain the relevant records for the canonical name.

An **MX record** identifies the mail exchangers responsible for receiving email for a domain. MX records include preference values. A lower preference number is tried before a higher one, so a domain can publish multiple mail exchangers for fallback.

A **TXT record** stores text data associated with a DNS name. TXT records are commonly used for domain verification and email-security mechanisms such as SPF, DKIM, and DMARC. The location of the TXT record depends on the mechanism. For example, DMARC policy is normally published at `_dmarc.example.com`, while DKIM public keys are published under a selector-specific name beneath `_domainkey`.

## 4. How a DNS Request Works

When I enter a domain name into a browser, the browser or operating system may first check locally available DNS cache information. If a usable answer is already cached, a new recursive lookup may not be needed.

If the answer is not available locally, the client normally sends a query to a recursive DNS resolver. The resolver checks its own cache. If it does not have a valid cached answer, it may contact DNS infrastructure to obtain the requested information.

A root name server provides a referral to the appropriate top-level-domain name servers. The TLD name server provides delegation information identifying the authoritative name servers for the domain. The resolver then queries an authoritative name server for the requested record.

The authoritative server returns the relevant record or response. The recursive resolver can cache the answer according to its TTL and return the response to the client. This is a simplified model because cached delegations, referrals, aliases, and additional records can change the exact sequence. A resolver does not need to contact root, TLD, and authoritative servers for every lookup.

The main components have different roles. The client or stub resolver requests DNS information. The recursive resolver performs resolution on behalf of the client. Root servers refer resolvers to TLD servers. TLD servers provide delegation information. Authoritative servers provide the records for their DNS zones.

## 5. TTL and DNS Caching

TTL means Time To Live. A DNS record's TTL is measured in seconds and indicates how long a resolver may cache that record before it should query again.

A TTL of 3600 seconds is one hour. A TTL of 86400 seconds is one day. A TTL of 300 seconds is five minutes.

A lower TTL can allow DNS changes to be reflected in caches sooner, but it can also increase the number of DNS queries. A higher TTL can reduce repeated queries, but cached information may remain in use for longer after a record changes. Different clients and applications may also have their own caching behaviour.

## 6. Email Security Through DNS

SPF, DKIM, and DMARC are related email-authentication mechanisms that use DNS records.

**SPF**, or Sender Policy Framework, allows a domain to publish which mail servers are authorised to send email using that domain in the SMTP envelope sender identity. An SPF record is published as a TXT record. For example, a Google Workspace configuration commonly uses an include mechanism referencing Google's published SPF infrastructure, such as:

```text
v=spf1 include:_spf.google.com ~all
```

This is an illustrative example only. A domain must publish an SPF policy that matches its actual sending services. SPF does not directly verify the visible From header by itself.

**DKIM**, or DomainKeys Identified Mail, allows an outgoing mail system to attach a cryptographic signature to a message. The receiving system can retrieve the sender domain's public key from DNS and use it to verify the signature. The public key is commonly published in a TXT record beneath a selector-specific name such as `selector._domainkey.example.com`.

**DMARC**, or Domain-based Message Authentication, Reporting, and Conformance, allows a domain owner to publish how receiving systems should handle messages that fail DMARC alignment checks. DMARC uses SPF and DKIM results together with identifier alignment. A DMARC policy can request monitoring, quarantine, or rejection of messages that fail the policy. A DMARC record is commonly published at `_dmarc.example.com`.

A simplified example is:

```text
SPF: Is the sending infrastructure authorised for the envelope domain?
DKIM: Does the message have a valid signature associated with a signing domain?
DMARC: Do SPF or DKIM pass with the required alignment, and what policy applies?
```

These mechanisms help receiving systems evaluate email authenticity. They do not guarantee that every message passing the checks is harmless, and they do not replace other email-security controls.

## 7. DNS and Cybersecurity

DNS information can support reconnaissance and incident investigation. An analyst may examine which domains a host queried, which answers were returned, and whether the host later communicated with the returned IP addresses.

DNS can also be abused. Examples include malicious domains, DNS spoofing, cache poisoning, and using DNS as part of command-and-control or data-transfer activity. A query to an unusual domain is an investigative lead, not automatic proof of compromise. It should be correlated with packet captures, endpoint information, and other logs.

## 8. Related PPP and Tunnelling Concepts

Point-to-Point Protocol (PPP) is a data-link protocol used to carry network-layer traffic over point-to-point links. It is not a DNS protocol and is not itself a general VPN technology, but it is relevant to some older remote-access and tunnelling designs.

PPTP is an older tunnelling protocol that carries PPP traffic over IP using GRE and a separate TCP control connection. PPTP is considered insecure and should not be selected for modern deployments.

L2TP can tunnel PPP traffic over IP. L2TP by itself does not provide the same encryption as a secure VPN, so it is commonly paired with IPsec to provide confidentiality and integrity.

PPPoE means PPP over Ethernet. It is used by some broadband access providers to carry PPP sessions over Ethernet. PPPoE is not a VPN protocol.

PPP authentication methods include PAP, CHAP, MS-CHAPv2, and EAP. PAP sends credentials in a form that does not provide adequate protection on its own. CHAP uses a challenge-response exchange but should not be assumed secure in every configuration. MS-CHAPv2 has known weaknesses. EAP is an authentication framework that supports multiple methods, including certificate-based methods, rather than being one specific authentication algorithm.

Modern VPN deployments commonly use technologies such as WireGuard, OpenVPN, or IPsec-based solutions, depending on the environment and requirements.

## 9. Tools and Further Reading

The `nslookup` and `dig` utilities can be used to query DNS records. MXToolbox provides web-based DNS lookup tools. The DNS protocol and record formats are described in technical standards including RFC 1035.

Useful resources include the [TryHackMe DNS room](https://tryhackme.com), [Cloudflare's DNS learning material](https://www.cloudflare.com/learning/dns/), [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035), and [MXToolbox](https://mxtoolbox.com).

## What I Learned

These notes helped me connect DNS resolution with domain structure, DNS record types, caching, and email authentication. I also learned that SPF, DKIM, and DMARC have different roles and that their DNS records must be published at the correct names.

The PPP material is related networking context rather than part of DNS itself. Keeping that distinction clear helps me avoid treating unrelated protocols as though they belong to the same service.
