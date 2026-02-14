# Linux Networking Assignment

## Overview
This repository contains my submission for the Comprehensive Linux Networking Assignment.  
The assignment covers Linux networking fundamentals including TCP/IP, routing mechanisms, firewall tools, WAN protocols, and network security concepts.

---

# Part I: Short Answer Questions

### 1. What is the primary function of the `arp` command?
The `arp` command is used to view and manage the ARP cache in a Linux system. It maps IP addresses to their corresponding MAC addresses to enable proper communication on Ethernet networks.

### 2. How do `routed` and `gated` differ?
`routed` primarily implements the RIP protocol for simple distance-vector routing. `gated` supports multiple routing protocols and offers more advanced routing configuration options.

### 3. How does `traceroute` identify gateways?
`traceroute` sends packets with increasing TTL values. Each router that reduces the TTL to zero returns an ICMP “Time Exceeded” message, revealing the path taken.

### 4. Three physical variations of Ethernet
The three variations are Thick Ethernet (10Base5), Thin Ethernet (10Base2), and Twisted Pair Ethernet (10BaseT). The first two use coaxial cables, while twisted pair uses a star topology with hubs or switches.

### 5. What information is in `/etc/services` and `/etc/protocols`?
`/etc/services` maps service names to port numbers.  
`/etc/protocols` maps protocol names to protocol numbers used by the kernel.

### 6. Purpose of the loopback interface (127.0.0.1)
The loopback interface allows a system to communicate with itself. It is used for testing and internal service communication.

### 7. Difference between TCP and UDP
TCP is connection-oriented and ensures reliable, ordered delivery. UDP is connectionless and faster but does not guarantee delivery or order.

### 8. What is IP Masquerade?
IP Masquerade allows multiple devices on a private network to share a single public IP address, enabling internet access while conserving IP resources.

### 9. Address Resolution process
When sending data on Ethernet, ARP is used to broadcast a request for a MAC address corresponding to a known IP address. The target host replies, and the mapping is stored in the ARP cache.

### 10. What is a gateway?
A gateway is a host that connects multiple networks and forwards packets between them. It requires an IP address for each connected network interface.

---

# Part II: Essay Questions

## 1. Evolution of Linux Networking
Linux networking evolved from early Net-1 implementations providing basic TCP/IP functionality to more stable Net-2 and Net-3 versions. Modern Net-4 networking includes advanced routing, firewalling, NAT, VLAN support, and high-performance protocol handling.

## 2. IP Addressing and Subnetting
IP addresses are divided into Class A, B, and C categories based on the size of the network and host portions. Subnetting allows administrators to divide a larger network into smaller logical sub-networks by borrowing bits from the host portion, improving management and reducing broadcast traffic.

## 3. Network Security and Firewalls
Linux firewall tools evolved from `ipfwadm` to `ipchains`, and later to `iptables`. `iptables` introduced stateful packet inspection and advanced filtering capabilities.  
Older r-commands transmit data in plain text and rely on trust-based authentication, making them insecure. SSH encrypts communication and provides secure authentication mechanisms.

## 4. UUCP, SLIP, and PPP
UUCP is mainly used for batch processing and store-and-forward communication.  
SLIP provides simple IP connectivity over serial lines but lacks authentication and flexibility.  
PPP improves upon SLIP by supporting authentication, dynamic IP assignment, and multiple protocols.

## 5. Linux Networking Resources
Administrators rely on resources such as the Linux Documentation Project (LDP), HOWTO guides, manual pages, and community forums. These resources are essential for troubleshooting, configuration guidance, and maintaining secure network environments.

---

# Part III: Glossary

| Term | Definition |
|------|------------|
| ARP | Maps IP addresses to MAC addresses. |
| Broadcast Address | Address used to send data to all hosts in a network. |
| Datagram | A packet of data transmitted across a network. |
| Default Route | Routing entry used when no specific match is found. |
| Gateway | Device that forwards packets between networks. |
| ICMP | Protocol used for error reporting and diagnostics. |
| IP Masquerade | Allows private networks to share a public IP address. |
| Loopback Interface | Virtual interface (127.0.0.1) for internal communication. |
| MTU | Maximum size of a packet that can be transmitted. |
| Netmask | Defines network and host portions of an IP address. |
| TCP | Reliable, connection-oriented transport protocol. |
| UDP | Fast, connectionless transport protocol. |

---
