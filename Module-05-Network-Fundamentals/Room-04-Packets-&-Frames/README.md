# Room 04 – Packets & Frames

## Overview
This room introduces how data travels across networks using packets and frames. It also explains TCP, UDP, the TCP three-way handshake, and network ports.

## Topics Covered

### 1. What are Packets and Frames?
Packets and frames are data units used at different OSI layers.

- **Frame (Layer 2 – Data Link):** Carries data across a local network link.
- **Packet (Layer 3 – Network):** Contains network-layer information, including source and destination IP addresses.

**Key Concept:**
Network data is encapsulated as it moves through different networking layers. Each layer adds its own relevant header information.

### 2. TCP/IP – The Three-Way Handshake
- **TCP (Transmission Control Protocol)** establishes a connection before transferring data.
- TCP uses checksums to help detect data corruption.
- The connection is established through three steps:

**TCP Three-Way Handshake:**

1. **SYN:** The client requests a connection.
2. **SYN-ACK:** The server acknowledges the request and responds.
3. **ACK:** The client acknowledges the server's response.

### 3. Practical – Handshake
**Practical Experience:**
- Used the room's static lab to arrange the TCP handshake messages.
- Followed the correct SYN → SYN-ACK → ACK sequence.
- Observed the lab's success feedback after completing the sequence.

### 4. UDP/IP
UDP and TCP are transport-layer protocols, but they handle data differently.

| TCP                              | UDP                                 |
|----------------------------------|-------------------------------------|
| Connection-oriented              | Connectionless                      |
| Reliable delivery                | Delivery is not guaranteed          |
| Maintains data order             | Does not guarantee data order       |
| Commonly used for file transfers | Commonly used for real-time traffic |

- **TCP:** Suitable when reliable and ordered data delivery is important.
- **UDP:** Suitable when low delay and low overhead are important.

### 5. Ports 101
- A **Port** identifies a specific service or application endpoint on a device.
- An IP address identifies the destination host, while the port identifies the intended service.
- Together, an IP address and port help direct network communication to the correct endpoint.

**Practical Experience:**
- Used the browser-based lab connection form.
- Entered the target details provided in the task.
- Observed the connection result.

### 6. Continue Learning – Extending Your Network
- The room introduces **Extending Your Network** as the next learning step.
- This room continues the study of networking concepts.

## Key Learning Outcomes
After completing this room, I understood:

- The difference between Layer 2 frames and Layer 3 packets.
- How data is encapsulated across networking layers.
- How TCP establishes connections using the three-way handshake.
- The differences between TCP and UDP.
- How ports identify services on a host.
- How IP addresses and ports work together during network communication.

## Conclusion
This room strengthened my understanding of network data transmission, transport protocols, and port-based communication. These concepts are important for understanding network traffic, troubleshooting, and cybersecurity.

**Platform:** TryHackMe  
**Module:** Network Fundamentals  
**Room:** Packets & Frames
