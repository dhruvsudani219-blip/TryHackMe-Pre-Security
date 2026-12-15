# Room 05 – Extending Your Network

## Overview
This room explores technologies that extend network connectivity and allow devices to communicate beyond a local network. It covers firewalls, port forwarding, VPNs, routers, and TCP communication through interactive practical labs.

## Topics Covered

### 1. Firewall
- A **Firewall** controls incoming and outgoing network traffic.
- It uses rules to decide which traffic should be allowed or blocked.
- Rules can filter traffic based on details such as destination addresses and service ports.

**Practical Experience:**
- Used the room's firewall simulator.
- Configured and applied a rule to block HTTP traffic to the specified web server.
- Observed how applying the correct firewall rule affects network access.

### 2. Network Simulator
- A **Router** connects different networks and forwards data between them.
- TCP establishes a connection using a three-way handshake before exchanging data.

**Practical Experience:**
- Simulated TCP traffic from `computer1` to `computer3`.
- Examined the Network Log to observe connection events.
- Identified entries labelled `HANDSHAKE` to understand the connection-establishment process.

### 3. Port Forwarding
- Port forwarding directs incoming network connections to the appropriate device or service inside a network.
- It allows external devices to reach specific services hosted within a private network.

### 4. Virtual Private Network (VPN)
- A **VPN** creates a secure tunnel between devices or networks over the Internet.
- It helps protect network communication and allows devices on separate networks to communicate securely.

### 5. OSI Layers and TCP Handshake
Two important OSI layers related to network communication are:

- **Layer 3 – Network:** Handles IP addressing and routing.
- **Layer 4 – Transport:** Handles communication between applications using protocols such as TCP and UDP.

**TCP Three-Way Handshake:**

1. **SYN:** Client requests a connection.
2. **SYN-ACK:** Server acknowledges and responds.
3. **ACK:** Client acknowledges the response.

## Key Learning Outcomes
After completing this room, I understood:

- How firewalls control incoming and outgoing network traffic.
- How firewall rules can block specific services.
- How routers connect different networks.
- How port forwarding directs connections to internal services.
- How VPNs create secure communication tunnels.
- How TCP establishes connections using the three-way handshake.
- How network simulators and logs help understand network communication.

## Conclusion
This room helped me understand how different technologies extend and protect networks. Practical experience with firewall rules and network simulation strengthened my understanding of network security and communication.

**Platform:** TryHackMe  
**Module:** Network Fundamentals  
**Room:** Extending Your Network
