# Room 02 – Intro to LAN

## Overview
This room introduces Local Area Networks (LANs) and explains how devices communicate within a network. It covers LAN topologies, subnetting, ARP, and DHCP.

## Topics Covered

### 1. LAN Topologies
- **LAN Topology:** Describes how devices and network links are arranged within a network.
- **Switch:** Connects devices within a LAN.
- **Router:** Connects different networks.

**Topologies and Failures:**
- **Star Topology:** Failure of the central device can disrupt the network.
- **Bus Topology:** A break in the backbone can affect connectivity.
- **Ring Topology:** A break in the ring path can disrupt communication.
- Redundant links can help reduce the impact of individual link failures.

**Practical Experience:**
- Explored the interactive LAN topology lab.
- Changed failure points and observed which devices lost connectivity.
- Reset the practical between unclear attempts to understand the effect of each failure.

### 2. A Primer on Subnetting
- An IPv4 address contains **32 bits**, divided into four 8-bit groups called octets.
- A **Subnet Mask** separates the network portion from the host portion of an IP address.
- A **Network Address** identifies a subnet.
- **Host Addresses** identify devices within that subnet.
- A **Default Gateway** provides a route to other networks.

### 3. ARP (Address Resolution Protocol)
- ARP maps a local IPv4 address to its corresponding MAC address.
- A device sends an ARP request as a broadcast to ask which device owns a particular IP address.
- The matching device replies with its MAC address.

**Key Difference:**
- **IP Address:** Logical identifier used for network communication.
- **MAC Address:** Identifies a network interface at the local-link level.

ARP helps devices use IP and MAC addresses together when communicating on a LAN.

### 4. DHCP (Dynamic Host Configuration Protocol)
- DHCP automatically provides network configuration to client devices.
- It reduces the need to configure network settings manually.

**DHCP Process – DORA:**

1. **Discover:** The client searches for a DHCP server.
2. **Offer:** The server offers network configuration.
3. **Request:** The client requests the offered configuration.
4. **ACK:** The server acknowledges the assignment.

### 5. Continue Learning – OSI Model
- This task introduces the OSI Model room as the next learning step.
- The OSI Model helps build a deeper understanding of network communication.

## Key Learning Outcomes
After completing this room, I understood:

- How LAN topologies arrange network devices and connections.
- How network failures can affect different topologies.
- The basic purpose of subnet masks, network addresses, host addresses, and default gateways.
- How ARP resolves local IPv4 addresses into MAC addresses.
- How DHCP automatically assigns network configuration using the DORA process.

## Conclusion
This room strengthened my understanding of Local Area Networks and their basic communication mechanisms. LAN topologies, subnetting, ARP, and DHCP are important foundations for further networking and cybersecurity studies.

**Platform:** TryHackMe  
**Module:** Network Fundamentals  
**Room:** Intro to LAN
