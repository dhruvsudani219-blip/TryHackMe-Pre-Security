# TryHackMe – Module 6: How the Web Works

## Overview
This module explains how websites work and how browsers communicate with web servers to access online resources.

Throughout these four rooms, I explored DNS, HTTP, domain names, website structure, JavaScript, web security vulnerabilities, and the technologies involved in delivering websites.

## Rooms Completed

### 1. DNS in Detail
Learned how the Domain Name System (DNS) translates human-readable domain names into IP addresses and helps users access online services.

**Topics Covered:**
- Introduction to DNS.
- Domain hierarchy: TLDs, second-level domains, and subdomains.
- DNS record types: A, AAAA, CNAME, MX, and TXT.
- Recursive resolvers and authoritative DNS servers.
- TTL (Time To Live) and DNS caching.
- DNS queries and record lookup.

**Practical Experience:**
- Used the DNS query tool to look up different records.
- Retrieved CNAME, TXT, MX, and A records.
- Practised selecting the correct hostname and DNS record type.

### 2. HTTP in Detail
Explored how browsers and other clients communicate with web servers using HTTP and HTTPS.

**Topics Covered:**
- HTTP and HTTPS.
- HTTPS certificates and certificate validation.
- HTTP request methods: GET, POST, PUT, and DELETE.
- Request paths and query parameters.
- HTTP request bodies.
- Server responses.

**Practical Experience:**
- Inspected an HTTPS certificate issue.
- Sent GET requests to retrieve resources.
- Used query parameters to request specific content.
- Practised DELETE and PUT requests.
- Submitted login data using a POST request.
- Examined server responses.

### 3. How Websites Work
Learned how websites are structured and how front-end and back-end components work together.

**Topics Covered:**
- Front-end and back-end development.
- HTML (HyperText Markup Language).
- JavaScript and webpage interactivity.
- HTML elements and image resources.
- Sensitive data exposure.
- HTML injection.
- Safe handling of user input.

**Practical Experience:**
- Edited HTML using the embedded editor.
- Added and corrected image resource paths.
- Used JavaScript to modify webpage content.
- Created an interactive button using a click handler.
- Inspected webpage source code to identify exposed information.
- Tested HTML injection using a webpage input field.

### 4. Putting It All Together
Connected the concepts of DNS, HTTP, websites, and web servers to understand the complete website-loading process.

**Topics Covered:**
- The website-loading process.
- DNS resolution and HTTP communication.
- HTML, CSS, JavaScript, and image resources.
- CDN (Content Delivery Network).
- Load balancers.
- WAF (Web Application Firewall).
- Virtual hosts.
- Static and dynamic content.

**Practical Experience:**
- Completed a sequencing quiz to understand the correct order of website communication.
- Reviewed how supporting technologies improve website performance, availability, and security.

## Website Loading Process

A simplified website-loading process involves the following steps:

1. **Browser Request:** The user enters a website's domain name.
2. **DNS Resolution:** DNS finds the IP address associated with the domain.
3. **HTTP Request:** The browser sends a request to the web server.
4. **Server Response:** The server returns the requested resources.
5. **Browser Rendering:** The browser processes the resources and displays the webpage.


## Key Tools and Technologies

| Technology | Purpose |
|---|---|
| DNS | Resolves domain names into IP addresses. |
| HTTP | Enables communication between web clients and servers. |
| HTTPS | Secures HTTP communication using TLS. |
| HTML | Defines webpage structure. |
| CSS | Controls webpage presentation and styling. |
| JavaScript | Adds interactivity and dynamic behaviour. |
| CDN | Delivers content from distributed locations. |
| Load Balancer | Distributes requests across multiple servers. |
| WAF | Filters potentially harmful web traffic. |
| Virtual Hosts | Allow multiple websites on one web server. |

## Key Learning Outcomes
After completing this module, I strengthened my understanding of:

- How DNS resolves domain names and handles different DNS records.
- How HTTP requests and responses work.
- The differences between GET, POST, PUT, and DELETE methods.
- How HTTPS certificates help establish server identity and trust.
- How HTML and JavaScript build interactive webpages.
- How sensitive information can be exposed through client-side source code.
- How HTML injection can affect webpage content.
- How web servers host and deliver website resources.
- How CDNs, load balancers, and WAFs support web applications.
- How different technologies work together to load a website.

## Conclusion
Completing this module helped me understand the technologies and processes behind modern websites. From DNS resolution and HTTP communication to website development and basic web security vulnerabilities, each room provided an important piece of the overall picture.

These fundamentals provide a strong foundation for further learning in **Web Application Security, Web Penetration Testing, and Ethical Hacking**.

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module:** How the Web Works  
**Rooms Completed:** 4 / 4
