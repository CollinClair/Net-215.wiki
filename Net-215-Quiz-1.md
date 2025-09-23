
-OSI Reference model

- Packet encapsulation

- header details (Destination First then Source)

- We don't like broadcast (ARP, DHCP) so we keep Cache

- 2 Paragraphs on security concerns abt MAC spoofing

- ARP poisoning (not spoofing MAC) tells ppl its the mac of a diff IP

- OUI (organizational  Identifier, 6 characters in mac)

- ttl

- pcap 

- subnetting

- Router using RIP, west to east = ADE

- Basic steps to creat arp request when it ha

-Bonus = True




Network Protocol
A set of rules and conventions that define how devices communicate over a network.

Protocol Suite
A collection of related network protocols that work together to enable communication, such as the TCP/IP suite.

Network Layer Models: Types and Benefits
Examples: OSI Model, TCP/IP Model.
Benefits: Standardization, modular design, easier troubleshooting, interoperability.

OSI Model: Order and Basic Purpose of the 7 Layers

1. Physical – Transmits raw bits over a medium

2. Data Link – Handles error detection and MAC addressing

3. Network – Handles routing and logical addressing (IP)

4. Transport – Provides reliable delivery (TCP/UDP)

5. Session – Manages sessions between applications

6. Presentation – Translates, encrypts, compresses data

7. Application – Provides network services to end-user apps

Circuit Switching vs. Packet Switching
Circuit Switching: Establishes a dedicated path (e.g., traditional telephone).
Packet Switching: Data is broken into packets and sent independently (e.g., internet).

Encapsulation: The Role of Headers
Each layer adds a header to the data from the layer above, containing addressing and control information.

Ethernet and ARP
Ethernet: Layer 2 protocol that uses MAC addresses to identify devices.
ARP (Address Resolution Protocol): Resolves IP addresses to MAC addresses.

Ethernet Frame Format
Fields include: Preamble, Destination MAC, Source MAC, Type, Payload, Frame Check Sequence (FCS).

MAC Address Format and OUI
MAC Address: 48-bit (e.g., 00:1A:2B:3C:4D:5E).
OUI (Organizationally Unique Identifier): First 24 bits identify the manufacturer.

Need for Layer 2 - Layer 3 Address Resolution
To send a frame, devices need the MAC address, but they usually only have the IP address. ARP is used to resolve this.

ARP – Order of Request

Device sends ARP Request (broadcast)

Target device sends ARP Reply (unicast) with its MAC address

ARP General Message Format
Fields: Hardware Type, Protocol Type, Hardware Size, Protocol Size, Opcode, Sender MAC/IP, Target MAC/IP

ARP and Default Gateways
When sending data outside the local network, the host uses ARP to find the MAC address of the default gateway (router), not the final destination.

ARP Bandwidth and Performance Issues
Frequent ARP broadcasts can congest the network and reduce performance, especially in large subnets.

ARP Caching
Devices temporarily store IP-to-MAC mappings in ARP cache to avoid repeated ARP requests.

Security Concerns with MAC Spoofing
An attacker fakes a MAC address to bypass security controls or impersonate another device.

Security Concerns with ARP Spoofing
An attacker sends fake ARP replies to redirect traffic to their device, enabling eavesdropping or data manipulation (Man-in-the-Middle).

General ARP Spoofing Mitigation Methods

Use static ARP entries where possible

Enable Dynamic ARP Inspection (DAI) on switches

Use port security features

Implement encryption (e.g., IPsec) to secure communication

Layer 3 – Internet Protocol (IP) and Supporting Protocols (ICMP)

IP Important Functions
Provides logical addressing, routing, and fragmentation of data packets.

IP Header Fields
Includes: Version, Header Length, Type of Service, Total Length, Identification, Flags, Fragment Offset, TTL, Protocol, Header Checksum, Source IP, Destination IP.

Time-to-Live (TTL)
Limits a packet's lifespan. It is decreased by 1 at each router hop. If it reaches 0, the packet is discarded.

ICMP – General Purpose
Used for error messages and network diagnostics (e.g., unreachable hosts, ping, traceroute).

ICMP Support of IPv4
ICMPv4 helps IPv4 by reporting errors like unreachable destinations, time exceeded, and echo requests/replies.

Routing Principles
Routers forward packets based on the destination IP address using routing tables.

Routing Tables
A database in routers containing routes to various network destinations. Each entry includes destination network, next hop, interface, and metric.

Need for Routing Protocols
Manual route configuration doesn't scale. Routing protocols automatically discover and maintain best paths (e.g., RIP, OSPF, BGP).




