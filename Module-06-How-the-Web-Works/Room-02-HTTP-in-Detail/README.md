# Room 02 – HTTP in Detail

## Overview
This room introduces the **Hypertext Transfer Protocol (HTTP)** and explains how web browsers and clients communicate with web servers.

It covers HTTP methods, request paths, query parameters, request bodies, HTTPS certificates, and server responses through practical exercises.

## Topics Covered

### 1. HTTPS Certificate Issue
- HTTPS uses certificates to help browsers verify a server's identity and establish a trusted connection.
- Browsers display certificate warnings when they detect certificate trust or validation problems.

**Practical Experience:**
- Inspected the certificate indicator on the mock webpage.
- Opened the certificate details and identified the certificate issue.

**Key Takeaway:** HTTPS does not automatically mean that a certificate is trusted. Certificate warnings should always be examined.

### 2. HTTP GET Request
- **GET** is used to request and retrieve resources from a web server.
- The request path specifies which resource the client wants.

**Practical Experience:**
- Sent a GET request to `/room`.
- Examined the server's response.

### 3. GET Request with Query Parameters
- Query parameters pass additional information through a URL.
- The `?` symbol introduces the query string.

**Example:**
```http
/blog?id=1
```

- `/blog` – Requested resource.
- `id=1` – Query parameter used to identify the requested blog entry.

**Practical Experience:**
- Requested `/blog` using the `id=1` query parameter.
- Inspected the returned response.

### 4. HTTP DELETE Request
- **DELETE** requests the removal of a specified resource from a server.
- The request path identifies the resource.

**Practical Experience:**
- Sent a DELETE request to `/user/1`.
- Observed the server's response.

**Key Takeaway:** Real applications generally require proper authorization before allowing resource deletion.

### 5. HTTP PUT Request
- **PUT** is commonly used to create or replace a resource at a specified location.
- Data is generally sent through the request body.

**Practical Experience:**
- Sent a PUT request to `/user/2`.
- Included the body parameter `username=admin`.
- Examined the server's response.

### 6. HTTP POST Request
- **POST** sends data to a server.
- It is commonly used for form submissions, login requests, and other actions.

**Practical Experience:**
- Sent a POST request to `/login`.
- Included the supplied username and password in the request body.
- Examined the server's response.

**Key Takeaway:** Sensitive login information should not be placed in URL query parameters.

## HTTP Methods – Quick Reference

| Method | Purpose                         |
|--------|---------------------------------|
| GET    | Retrieves a resource.           |
| POST   | Submits data to a server.       |
| PUT    | Creates or replaces a resource. |
| DELETE | Requests removal of a resource. |

## Key Learning Outcomes
After completing this room, I understood:

- How HTTP allows clients and web servers to communicate.
- Why HTTPS certificates are important for server identity verification.
- How GET, POST, PUT, and DELETE methods work.
- How request paths identify server resources.
- How query parameters pass values through URLs.
- How request bodies carry data to a server.
- How to examine server responses to understand request results.

## Conclusion
This room provided a practical introduction to HTTP communication and the methods used to interact with web servers. Understanding HTTP requests, responses, and HTTPS certificates is essential for learning web technologies and web application security.

**Platform:** TryHackMe  
**Module:** How the Web Works  
**Room:** HTTP in Detail
