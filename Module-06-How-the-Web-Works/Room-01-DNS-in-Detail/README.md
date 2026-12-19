# Room 01 – DNS in Detail

## Overview
This room introduces the Domain Name System (DNS) and explains how domain names are translated into network addresses. It covers domain hierarchy, DNS record types, the DNS resolution process, and practical DNS queries.

## Topics Covered

### 1. What is DNS?
- **DNS (Domain Name System)** translates human-readable domain names into IP addresses that computers use to communicate.
- It allows users to access services using domain names instead of remembering IP addresses.

### 2. Domain Hierarchy
A domain name consists of different levels, including:

- **Top-Level Domain (TLD):** The final part of a domain name, such as `.com` or `.org`.
- **Second-Level Domain:** The main registered name before the TLD.
- **Subdomain:** An additional name placed before the main domain.

**Example:** `shop.website.thm`

- `shop` – Subdomain
- `website` – Second-Level Domain
- `.thm` – Top-Level Domain

### 3. DNS Record Types

DNS records store information about domain names and their services.

| Record | Purpose                                            |
|--------|----------------------------------------------------|
| A      | Maps a domain name to an IPv4 address.             |
| AAAA   | Maps a domain name to an IPv6 address.             |
| CNAME  | Points one hostname to another canonical hostname. |
| MX     | Identifies mail servers and their priorities.      |
| TXT    | Stores text information associated with a domain.  |

### 4. What Happens During a DNS Request?
DNS resolution follows a hierarchical process to find the requested record.

Important concepts:

- **Recursive Resolver:** Handles DNS lookups on behalf of the client and follows the DNS hierarchy to find an answer.
- **Authoritative DNS Server:** Provides the official DNS records for a domain.
- **TTL (Time To Live):** Specifies how long a DNS record can be cached, measured in seconds.

Resolvers can cache DNS records to reduce repeated lookups and improve performance.

### 5. Practical – DNS Queries
**Practical Experience:**

Used the room's DNS query tool to look up different DNS records for `website.thm` and its subdomains.

Queries performed:

| Hostname           | Record Type | Purpose                      |
|--------------------|-------------|------------------------------|
| `shop.website.thm` | CNAME       | Find the canonical hostname. |
| `website.thm`      | TXT         | Retrieve text records.       |
| `website.thm`      | MX          | Identify mail servers.       |
| `www.website.thm`  | A           | Find the IPv4 address.       |

**What I practised:**
- Selecting the correct DNS record type.
- Entering the appropriate hostname.
- Running DNS queries.
- Reading the returned record values.
- Distinguishing record data from other output, such as TTL values and MX hostnames.

## Key Learning Outcomes
After completing this room, I understood:

- What DNS is and why it is important.
- How domain names are organized into different levels.
- The purpose of common DNS record types.
- How recursive resolvers and authoritative servers work.
- How TTL-based caching improves DNS lookup efficiency.
- How to perform and interpret basic DNS queries.

## Conclusion
This room provided a foundation in DNS and domain name resolution. Understanding DNS records, domain hierarchy, and the resolution process is important for networking, web technologies, and cybersecurity.

**Platform:** TryHackMe  
**Module:** How the Web Works  
**Room:** DNS in Detail
