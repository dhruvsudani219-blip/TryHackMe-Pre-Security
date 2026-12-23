# Room 03 – Become a Hacker

## Room Overview

This room introduces offensive security and the hacker mindset. It explains how security professionals identify weaknesses in systems through authorized testing and how these findings help improve security.

The room also provides practical experience with web content discovery and authentication testing using a deliberately vulnerable web application.

## 1. What Is Offensive Security?

Offensive security involves testing systems, applications, and networks to identify security weaknesses before malicious attackers can exploit them.

### Key Concepts
- **Authorized Testing:** Security testing must be performed with proper permission.
- **Hacker Mindset:** Think like an attacker to identify possible weaknesses.
- **Security Improvement:** Findings help organizations understand and fix vulnerabilities.

**Key Learning:** Offensive security helps defenders discover weaknesses before they become real security incidents.

## 2. Finding Weaknesses

Web content discovery is the process of finding hidden or unlinked pages and resources on a website.

### HTTP Response Codes
- **200 OK:** The requested resource was successfully found.
- **404 Not Found:** The requested resource could not be found.

### Tools Introduced

- **Gobuster:** Used to discover directories and files using wordlists.
- **Dirb:** A web content discovery tool.
- **FFUF:** A fast web fuzzer used for discovering web content.

### Practical Experience
- Tested different candidate paths in the browser.
- Observed and interpreted HTTP response codes.
- Discovered the hidden login page used in the next exercise.

**Key Learning:** Content discovery helps identify interesting web resources that may not be linked from the homepage. Results should always be verified.

## 3. Exploiting Weaknesses

This task introduced authentication weaknesses and demonstrated how weak passwords can lead to unauthorized account access.

### Practical Experience
- Used the supplied login details to verify access to the demonstration application.
- Explored Hydra's HTTP form-testing workflow against the lab login page.
- Observed failed login attempts and the successful result using verbose output.

### Tool Introduced – Hydra

**Hydra** is a password-testing tool that supports multiple network services and authentication methods. It can be used to assess password security in authorized testing environments.

### Defensive Measures
- Use strong and unique passwords.
- Apply login rate limiting.
- Use account lockout or additional verification controls where appropriate.
- Monitor repeated failed login attempts.

**Key Learning:** Weak credentials can create serious security risks. Automated authentication testing must only be performed with explicit authorization.

## 4. Where to Go From Here

This room connects three important stages of offensive security:

1. **Reconnaissance:** Identify possible targets and useful information.
2. **Discovery:** Find hidden pages and potential weaknesses.
3. **Testing and Validation:** Verify the impact of weaknesses in an authorized environment.

Continuing to practise web fundamentals, HTTP, content discovery, and authentication security helps build a stronger foundation in ethical hacking.

## 5. Key Learning Outcomes

After completing this room, I learned:

- The purpose of offensive security.
- Why authorization and testing scope are important.
- How web content discovery works.
- How to interpret basic HTTP response codes.
- The purpose of Gobuster, Dirb, and FFUF.
- How weak passwords can affect application security.
- The role of Hydra in authorized authentication testing.
- Basic defensive measures against password attacks.

## 6. Conclusion

This room provided an introduction to the offensive security mindset through practical web discovery and authentication testing.

It helped me understand how security professionals identify weaknesses, verify their impact, and use the findings to strengthen systems.

---

**Platform:** TryHackMe  
**Path:** Pre Security  
**Module:** 07 – Attacks and Defenses  
**Room:** Become a Hacker
