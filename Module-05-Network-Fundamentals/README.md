# TryHackMe – Module 5: Network Fundamentals

## Overview
This module introduces the fundamentals of computer networking and explains how devices communicate within and beyond a network.

Throughout these five rooms, I explored network identification, LAN topologies, subnetting, the OSI model, packets and frames, TCP and UDP, network ports, firewalls, VPNs, and routers.

## Rooms Completed

### 1. What is Networking?
Learned the basic concepts of computer networks and how connected devices communicate.

**Topics Covered:**
- Introduction to computer networks and the Internet.
- IP addresses and MAC addresses.
- MAC-based access control.
- Ping and ICMP.
- Basic network connectivity testing.

**Practical Experience:**
- Explored MAC-based access control using the interactive lab.
- Used the Ping feature to test network responsiveness.

### 2. Intro to LAN
Explored how devices communicate within a Local Area Network (LAN).

**Topics Covered:**
- LAN topologies: Star, Bus, and Ring.
- Switches and routers.
- IPv4 addressing and subnet masks.
- Network addresses, host addresses, and default gateways.
- ARP (Address Resolution Protocol).
- DHCP (Dynamic Host Configuration Protocol).
- DHCP DORA process: Discover, Offer, Request, ACK.

**Practical Experience:**
- Used the LAN topology simulator to observe the impact of network failures.
- Explored how different network arrangements affect connectivity.

### 3. OSI Model
Studied the seven-layer OSI Model and the responsibilities of each layer in network communication.

**Topics Covered:**

| Layer | Name         | Main Function                          |
|-------|--------------|----------------------------------------|
| 7     | Application  | User-facing network services           |
| 6     | Presentation | Data representation and translation    |
| 5     | Session      | Manages communication sessions         |
| 4     | Transport    | Data transport using TCP and UDP       |
| 3     | Network      | IP addressing and routing              |
| 2     | Data Link    | Local communication and MAC addressing |
| 1     | Physical     | Physical transmission of signals       |

**Practical Experience:**
- Completed the OSI Dungeon game to practise identifying the seven layers and remembering their order.

### 4. Packets & Frames
Learned how data is structured and transmitted across networks.

**Topics Covered:**
- Packets at Layer 3 (Network).
- Frames at Layer 2 (Data Link).
- Data encapsulation.
- TCP three-way handshake: SYN, SYN-ACK, ACK.
- TCP and UDP differences.
- Network ports and service identification.

**Practical Experience:**
- Arranged TCP handshake messages in the interactive lab.
- Used the browser-based connection form to explore port-based communication.

### 5. Extending Your Network
Explored technologies that extend network connectivity and help protect network communication.

**Topics Covered:**
- Firewalls and traffic filtering.
- Firewall rules and port-based filtering.
- Port forwarding.
- Virtual Private Networks (VPNs).
- Routers and network communication.
- TCP connection establishment.
- OSI Layer 3 and Layer 4 responsibilities.

**Practical Experience:**
- Configured a firewall rule to block HTTP traffic in the simulator.
- Used the network simulator to send TCP traffic from `computer1` to `computer3`.
- Examined Network Logs and identified TCP handshake events.

## Key Tools and Technologies

| Tool / Technology | Purpose                                          |
|-------------------|--------------------------------------------------|
| Ping              | Tests network responsiveness using ICMP          |
| IP Address        | Identifies a device for network communication    |
| MAC Address       | Identifies a network interface at the link layer |
| ARP               | Resolves local IPv4 addresses to MAC addresses   | 
| DHCP              | Automatically provides network configuration     |
| TCP               | Provides reliable, ordered data delivery         |
| UDP               | Provides connectionless data transmission        |
| Network Ports     | Identify service endpoints                       |
| Router            | Connects different networks                      |
| Switch            | Connects devices within a LAN                    |
| Firewall          | Controls incoming and outgoing traffic           |
| VPN               | Creates a secure network communication tunnel    |

## Key Learning Outcomes
After completing this module, I strengthened my understanding of:

- How computer networks and the Internet operate.
- How IP and MAC addresses identify devices.
- How LAN topologies affect network connectivity.
- How subnetting organizes IPv4 networks.
- How ARP and DHCP support local network communication.
- The seven layers of the OSI Model.
- The difference between packets and frames.
- How TCP and UDP handle data transmission.
- How TCP establishes connections through its three-way handshake.
- How network ports identify specific services.
- How routers, firewalls, port forwarding, and VPNs extend and protect networks.

## Conclusion
Completing this module strengthened my networking fundamentals and helped me understand how devices communicate, how network traffic travels, and how different technologies manage and secure network connections.

These concepts provide an important foundation for further studies in cybersecurity, particularly penetration testing, network security, and network traffic analysis.

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module:** Network Fundamentals  
**Rooms Completed:** 5 / 5
