# Room 03 – How Websites Work

## Overview
This room introduces how websites work and explains the roles of front-end and back-end development. It covers HTML, JavaScript, sensitive data exposure, and HTML injection through interactive practical exercises.

## Topics Covered

### 1. How Websites Work
Websites mainly consist of two parts:

- **Front End:** The part of a website that users see and interact with through a browser.
- **Back End:** The server-side part responsible for processing requests, handling application logic, and managing data.

The front end and back end work together to deliver website functionality.

### 2. HTML (HyperText Markup Language)
- HTML is used to create the structure of a webpage.
- It defines elements such as headings, paragraphs, images, and links.
- Image tags connect webpages to external image resources.

**Practical Experience:**
- Edited HTML using the embedded editor.
- Rendered the webpage to observe the changes.
- Fixed a missing image extension to display the image and its associated hidden text.
- Added an image tag to understand how resource paths work.

### 3. JavaScript
- JavaScript adds interactivity and dynamic behaviour to webpages.
- It can modify webpage content and respond to user actions.
- Event handlers allow JavaScript to execute code when an event occurs, such as a button click.

**Practical Experience:**
- Used JavaScript to update an HTML element.
- Added a button with a click handler.
- Changed the displayed text after clicking the button.
- Rendered the page to verify the changes.

### 4. Sensitive Data Exposure
- Sensitive Data Exposure occurs when confidential information is unintentionally accessible.
- Information included in client-side HTML or JavaScript may be visible to visitors through the page source, even when it is not displayed on the webpage.

**Practical Experience:**
- Opened the provided webpage's source code.
- Inspected the source and identified exposed information.

**Security Takeaway:** Never store passwords, API keys, or other secrets in publicly accessible client-side code.

### 5. HTML Injection
- HTML Injection occurs when an application processes user input as HTML instead of treating it as plain text.
- This can allow submitted input to change how webpage content is displayed.

**Practical Experience:**
- Entered an HTML anchor element into the "What's your name" input field.
- Observed how the submitted HTML appeared in the webpage output.

**Security Takeaway:** Applications should safely handle and encode user input to prevent unwanted HTML from being rendered.

## Key Learning Outcomes
After completing this room, I understood:

- The difference between front-end and back-end development.
- How HTML structures webpages.
- How JavaScript adds interactivity to websites.
- How to inspect webpage source code.
- How sensitive information can become exposed in client-side code.
- How HTML injection can affect webpage content.
- Why proper input handling and output encoding are important for web security.

## Conclusion
This room provided a practical introduction to website development and basic web security concepts. Understanding HTML, JavaScript, client-side data exposure, and HTML injection is an important foundation for learning web application security and penetration testing.

**Platform:** TryHackMe  
**Module:** How the Web Works  
**Room:** How Websites Work
