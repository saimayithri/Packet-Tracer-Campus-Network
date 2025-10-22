# Campus Network Topology in Cisco Packet Tracer

This repository contains a Cisco Packet Tracer (`.pkt`) file that simulates a comprehensive network for a campus or a small enterprise. The topology demonstrates a hierarchical network design with manually configured static routes, making it an excellent resource for learning and practicing core networking concepts.


## Key Features

*   **Hierarchical Design:** The network is structured with core routers connecting various departmental LANs.
*   **Manual Static Routing:** All routes between the different network segments have been configured manually. This project serves as a clear example of static routing implementation without relying on dynamic routing protocols.
*   **Departmental Segmentation:** The campus is divided into logical areas, each with its own dedicated subnet to enhance security and manage traffic.
*   **Diverse Network Areas:** Includes academic, administrative, and recreational areas such as:
    *   Server Room
    *   Engineering Faculty
    *   Computer Labs (Lab 1, Lab 2)
    *   Classrooms (Classroom 1, 2, 3, 4)
    *   Office 1
    *   Canteen
    *   Student Lounge (Wireless)
*   **Mixed Device Environment:** The topology features a variety of end devices, including PCs, laptops, servers, printers, and smartphones.
*   **Wired and Wireless Connectivity:** Demonstrates the integration of both traditional Ethernet LANs and a Wireless LAN (WLAN) for mobile devices.

## Network Segments

The network is segmented into the following IP subnets:

| Department / Area | Network Address |
| :---------------- | :-------------- |
| Server Room       | `1.0.0.0`       |
| Lab 1             | `192.168.2.0`   |
| Lab 2             | `192.168.1.0`   |
| Office 1          | `192.168.3.0`   |
| Classroom 1       | `128.168.0.0`   |
| Classroom 2       | `192.168.5.0`   |
| Classroom 3 & 4   | `192.168.4.0`   |
| Canteen           | `192.168.6.0`   |
| Student Lounge    | Wireless LAN    |
| Router Interlinks | `10.10.0.0`, `20.20.0.0` |

## Technologies Demonstrated

This project is a practical example for studying:
*   IPv4 Subnetting and IP Addressing
*   **Static Routing:** Manually configured routes to enable communication between all subnets. No dynamic routing protocols (like RIP, OSPF, or EIGRP) are used.
*   Layer 2 Switching and basic VLAN concepts (implied by segmentation).
*   Wireless LAN (WLAN) configuration with an Access Point.
*   Basic device configuration (PCs, servers, routers).
*   Network simulation and packet tracing using ICMP (ping).

## How to Use

1.  **Prerequisites:** You must have **Cisco Packet Tracer** (version 7.3 or newer recommended) installed on your system. You can download it from the [Cisco Networking Academy](https://www.netacad.com/courses/packet-tracer).
2.  **Get the file:** Clone this repository or download the `.pkt` file directly.
    ```bash
    git clone <your-repository-url>
    ```
3.  **Open in Packet Tracer:** Launch Cisco Packet Tracer and open the `.pkt` file.
4.  **Explore and Simulate:**
    *   Click on the routers to inspect their routing tables using the CLI (`show ip route`).
    *   Switch to **Simulation Mode** to visualize how static routes direct packets.
    *   Use the **Add Simple PDU (P)** tool to test connectivity between devices in different subnets.

## Learning Objectives

By exploring this file, you can:
-   Understand the structure of a multi-department campus network.
-   Learn how to plan and implement an IP addressing scheme.
-   Practice configuring static routes in a multi-router environment.
-   Trace the path of a packet and analyze routing tables to understand how static routes direct traffic.
-   Examine the basic configuration of routers, switches, and end devices.

## Contribution

Feel free to fork this repository, make improvements, and create a pull request. You can suggest adding more advanced features like VLANs, ACLs, or converting the static routes to a dynamic routing protocol.
