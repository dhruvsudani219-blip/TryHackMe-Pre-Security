# Room 04 – Putting It All Together

## Overview
This room brings together the concepts of DNS, HTTP, websites, and web servers to explain how a website loads in a browser.

It also introduces supporting technologies such as CDNs, load balancers, and Web Application Firewalls (WAFs).

## Topics Covered

### 1. Putting It All Together
When a user visits a website, several components work together to display the webpage.

**Basic Website Loading Process:**

1. The browser requests a website using its domain name.
2. DNS resolves the domain name into an IP address.
3. The browser communicates with the web server using HTTP.
4. The server processes the request and returns resources such as HTML, CSS, JavaScript, and images.
5. The browser uses these resources to render and display the webpage.

**Key Takeaway:** Website loading involves DNS, HTTP, web servers, and browser rendering working together.

### 2. Other Components
Several technologies help improve website performance, availability, and security.

- **CDN (Content Delivery Network):** Delivers website resources from distributed locations to improve loading speed.
- **Load Balancer:** Distributes incoming requests across multiple servers to improve performance and availability.
- **WAF (Web Application Firewall):** Filters potentially harmful web traffic to help protect web applications.

### 3. How Web Servers Work
Web servers host websites and deliver content to users.

**Important Concepts:**

- **Virtual Hosts:** Allow a single web server to host multiple websites.
- **Static Content:** Fixed content that is served without being dynamically generated for each request.
- **Dynamic Content:** Content that can change based on user requests, application logic, or other factors.

**Key Takeaway:** The browser receives the server's response, not the server-side backend source code itself.

### 4. Practical – Quiz
**Practical Experience:**
- Opened the quiz using the **View Site** option.
- Arranged the website-loading sequence in the correct order.
- Used the quiz feedback to verify the sequence.

**Website Loading Sequence:**

DNS Resolution → HTTP Request → Server Response → Browser Rendering

## Key Learning Outcomes
After completing this room, I understood:

- How DNS and HTTP work together when accessing a website.
- How browsers request and render website resources.
- The roles of HTML, CSS, JavaScript, and images in webpage display.
- How CDNs improve content delivery.
- How load balancers distribute incoming requests.
- How WAFs help protect web applications.
- How virtual hosts allow multiple websites on one web server.
- The difference between static and dynamic content.

## Conclusion
This room connected the concepts learned throughout the module and provided a broader understanding of how websites work. It demonstrated how DNS, HTTP, web servers, and supporting technologies work together to deliver websites efficiently and securely.

**Platform:** TryHackMe  
**Module:** How the Web Works  
**Room:** Putting It All Together
