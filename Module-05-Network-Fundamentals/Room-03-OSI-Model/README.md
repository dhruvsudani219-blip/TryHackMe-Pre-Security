# Room 03 – OSI Model

## Overview
This room introduces the **Open Systems Interconnection (OSI) Model**, a conceptual framework that explains how data is handled during network communication.

The model contains seven layers. Each layer represents a different networking function and helps us understand and troubleshoot network communication.

## Topics Covered

### 1. What is the OSI Model?
- The OSI Model is a conceptual framework used to understand network communication.
- It consists of **seven layers**.
- Data is encapsulated as it moves through the layers.
- It provides a common structure for understanding and troubleshooting networking functions.

### 2. Layer 1 – Physical
- Represents the physical medium used to transmit data.
- Handles signals and binary transmission.
- Includes hardware such as Ethernet cables.
- Physical problems, such as damaged cables or ports, can cause connection failures.

### 3. Layer 2 – Data Link
- Organizes data for transmission over a local network link.
- Uses **MAC addresses** for local hardware addressing.
- A **Network Interface Card (NIC)** connects a device to a network.

### 4. Layer 3 – Network
- Handles IP addressing and routing between networks.
- Determines how packets travel toward their destinations.
- Routing protocols include:
  - **OSPF:** Open Shortest Path First.
  - **RIP:** Routing Information Protocol.

### 5. Layer 4 – Transport
This layer handles data transport between applications.

Two important protocols are:

- **TCP (Transmission Control Protocol):** Focuses on reliable data delivery.
- **UDP (User Datagram Protocol):** Provides faster communication with lower overhead, without guaranteeing delivery.

The choice depends on the application's communication requirements.

### 6. Layer 5 – Session
- Responsible for establishing and maintaining communication sessions.
- Manages the communication lifecycle.
- Includes concepts such as session checkpoints.

### 7. Layer 6 – Presentation
- Handles how data is represented and translated between systems.
- Includes concepts such as data translation and encryption.
- Helps ensure that communicating systems can interpret data correctly.

### 8. Layer 7 – Application
- The layer closest to the user.
- Connects network services with user-facing applications.
- The task introduces the **Graphical User Interface (GUI)** as a user-facing concept.

### 9. Practical – OSI Game
- Practised identifying the seven OSI layers and remembering their correct order.
- Used the OSI Dungeon game to reinforce understanding of the model.

### 10. Continue Learning – Packets & Frames
- This task introduces the **Packets & Frames** room as the next learning step.
- It builds on the OSI foundation by exploring the data units used in network communication.

## OSI Model – Quick Reference

| Layer | Name         | Main Function                          |
|-------|--------------|----------------------------------------|
| 7     | Application  | User-facing network services           |
| 6     | Presentation | Data representation and translation    |
| 5     | Session      | Manages communication sessions         |
| 4     | Transport    | Data transport using TCP and UDP       |
| 3     | Network      | IP addressing and routing              |
| 2     | Data Link    | Local communication and MAC addressing |
| 1     | Physical     | Physical transmission of signals       |

**Layer Order (Top to Bottom):**

Application → Presentation → Session → Transport → Network → Data Link → Physical

## Key Learning Outcomes
After completing this room, I understood:

- The purpose and structure of the seven-layer OSI Model.
- The responsibilities of each layer.
- The difference between MAC addressing and IP addressing.
- The roles of TCP and UDP in data transport.
- How the OSI Model provides a structured approach to understanding network communication.
- The importance of the OSI layers in network troubleshooting.

## Conclusion
This room provided a clear foundation for understanding the seven layers of the OSI Model and their responsibilities in network communication. Understanding these layers is essential for learning networking, troubleshooting connectivity issues, and studying cybersecurity.

**Platform:** TryHackMe  
**Module:** Network Fundamentals  
**Room:** OSI Model
