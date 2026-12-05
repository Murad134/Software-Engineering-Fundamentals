# Army Shorts Course - Exam Preparation Notes

> A structured revision collection covering networking, databases, mobile communication, and object-oriented programming.

## Data Communication and Computer Networking — Exam Preparation
*CSE Written Exam Preparation | 10-Mark Questions with Best Candidate Answers*

This guide covers important Data Communication and Networking (DCN) topics, including the OSI Model, TCP/IP Model, TCP, UDP, IP addressing, routing, switching, network devices, protocols, and network security.
### Part 1: Data Communication Fundamentals
#### Q1. What is Data Communication? Explain its components and characteristics.
**Answer:**
Data Communication is the process of exchanging data between two or more devices through a transmission medium such as cables, optical fiber, or wireless signals.
Five Components of Data Communication
1. Sender: The device that sends the data.
2. Receiver: The device that receives the data.
3. Message: The information being transmitted, such as text, images, audio, or video.
4. Transmission Medium: The physical or wireless path through which data travels.
5. Protocol: A set of rules that controls communication between devices.
##### Data Communication Process
Sender
Medium
Receiver
Protocols define the communication rules between sender and receiver.
##### Characteristics
- Delivery: Data must reach the correct destination.
- Accuracy: Data must arrive without errors.
- Timeliness: Data must arrive at the appropriate time.
- Jitter: Variation in packet arrival time should be controlled, especially for audio and video.
#### Q2. What are the types of Data Transmission Modes?
**Answer:**
Data transmission modes describe the direction in which data flows between two communicating devices.
1. Simplex Mode
Communication occurs in only one direction.

**Example:** Keyboard to computer or traditional TV broadcasting.
2. Half-Duplex Mode
Communication occurs in both directions, but only one direction at a time.

**Example:** Walkie-talkie.
3. Full-Duplex Mode
Communication occurs in both directions simultaneously.

**Example:** Telephone conversation.
##### Comparison
| Feature | Simplex | Half-Duplex | Full-Duplex |
| --- | --- | --- | --- |
| Direction | One-way | Both ways, one at a time | Both ways simultaneously |
| Two-way communication | No | Yes | Yes |
| Example | TV broadcast | Walkie-talkie | Telephone |
#### Q3. What is a Computer Network? Explain its types.
**Answer:**
A Computer Network is a group of interconnected computers and devices that communicate and share data, resources, and services.
##### Types of Computer Networks
1. PAN (Personal Area Network)

A small network around an individual.

**Example:** Bluetooth connection between a mobile phone and headphones.

2. LAN (Local Area Network)

A network covering a small geographical area, such as a home, office, or laboratory.

**Example:** Office computers connected through a switch.

3. MAN (Metropolitan Area Network)

A network covering a city or metropolitan area.

**Example:** A city-wide network connecting multiple offices.

4. WAN (Wide Area Network)

A network covering a large geographical area, such as countries or continents.

**Example:** The Internet.
##### Comparison
| Network | Coverage | Example |
| --- | --- | --- |
| PAN | Personal area | Bluetooth |
| LAN | Building or campus | Office network |
| MAN | City | Metropolitan network |
| WAN | Country or worldwide | Internet |
### Part 2: OSI Model and TCP/IP Model
#### Q4. What is the OSI Model? Explain its seven layers with functions.
> **Very Important — 10 Marks**
**Answer:**
The OSI (Open Systems Interconnection) Model is a seven-layer conceptual framework developed by ISO to explain how data is transmitted between network devices.

Each layer performs a specific function and communicates with the layers above and below it.
##### Seven Layers of the OSI Model
7
Application Layer

Provides network services to user applications.
HTTP, FTP, SMTP, DNS
6
Presentation Layer

Data translation, encryption, and compression.
TLS/SSL concepts, JPEG, ASCII
5
Session Layer

Establishes, manages, and terminates sessions.
Session management, RPC
4
Transport Layer

End-to-end delivery, reliability, and flow control.
TCP, UDP
3
Network Layer

Logical addressing and routing between networks.
IP, ICMP
2
Data Link Layer

Framing, MAC addressing, and link-level error detection.
Ethernet, PPP, 802.11 MAC
1
Physical Layer

Transmits raw bits through a physical medium.
Cables, fiber, radio signals
##### Explanation of Each Layer
1. Physical Layer
- Transmits raw bits (0s and 1s).
- Defines cables, connectors, voltage levels, and signal transmission.
- Example: Ethernet cables and fiber-optic cables.
2. Data Link Layer
- Transfers frames between directly connected devices.
- Uses MAC addresses.
- Performs error detection and media access control.
- Example: Ethernet.
3. Network Layer
- Handles logical addressing and routing.
- Determines the path for packets between different networks.
- Example: IP and routers.
4. Transport Layer
- Provides process-to-process communication.
- Handles segmentation, reliability, flow control, and port numbers.
- Example: TCP and UDP.
5. Session Layer
- Establishes, manages, and terminates communication sessions.
- Coordinates dialog between applications.
6. Presentation Layer
- Handles data translation, encryption, and compression.
- Ensures data is represented in a usable format.
7. Application Layer
- Provides network services to applications.
- Example: HTTP, FTP, SMTP, and DNS.
##### Data Units at Different Layers
| Layer | Data Unit |
| --- | --- |
| Application | Data |
| Presentation | Data |
| Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |
Advantages of OSI Model
- Simplifies network communication.
- Provides a standard reference model.
- Helps identify network problems.
- Supports interoperability between different systems.
- Makes network design and learning easier.
**Conclusion**
The OSI model divides network communication into seven layers, making networking easier to understand, design, and troubleshoot.
#### Q5. What is the TCP/IP Model? Explain its layers.
**Answer:**
The TCP/IP Model is a networking framework that describes how devices communicate over interconnected networks, including the Internet.

TCP/IP stands for Transmission Control Protocol/Internet Protocol.
##### Four Layers of TCP/IP Model
4
Application

Provides services for network applications.
HTTP, HTTPS, DNS, SMTP, FTP
3
Transport

Provides end-to-end process communication.
TCP, UDP
2
Internet

Handles logical addressing and packet routing.
IPv4, IPv6, ICMP
1
Network Access / Link

Handles framing and transmission over the local network.
Ethernet, Wi-Fi
##### Explanation
1. Application Layer: Supports application-level communication, such as web browsing and email.
2. Transport Layer: Provides process-to-process communication using TCP or UDP.
3. Internet Layer: Handles IP addressing and routing.
4. Network Access Layer: Handles local network transmission, framing, and physical access.
##### OSI vs TCP/IP Model
| Feature | OSI Model | TCP/IP Model |
| --- | --- | --- |
| Number of Layers | 7 | 4 |
| Developed by | ISO | DARPA/DoD research |
| Nature | Reference model | Protocol suite and model |
| Session Layer | Separate | Included in Application |
| Presentation Layer | Separate | Included in Application |
| Network Layer | Network | Internet |
| Transport Layer | Transport | Transport |
| Usage | Learning and design reference | Practical Internet communication |
**Conclusion**
The OSI model is mainly a reference framework, while TCP/IP is the practical foundation of Internet communication.
#### Q6. Differentiate between OSI and TCP/IP Models. Explain layer mapping.
**Answer:**
The OSI and TCP/IP models describe network communication using layers, but they differ in structure and practical usage.
##### Layer Mapping
| OSI Model | TCP/IP Model |
| --- | --- |
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |
**Key Differences:**
- OSI has seven layers, while TCP/IP commonly has four layers.
- OSI is a conceptual reference model.
- TCP/IP is based on real communication protocols used on the Internet.
- OSI separates session and presentation functions.
- TCP/IP groups those functions into its application layer.
### Part 3: TCP and UDP
#### Q7. What is TCP? Explain its features and working process.
> **Very Important — 10 Marks**
**Answer:**
TCP (Transmission Control Protocol) is a connection-oriented transport-layer protocol that provides reliable and ordered data transmission between applications.
##### Features of TCP
1. Connection-Oriented: Establishes a connection before data transfer.
2. Reliable Delivery: Uses acknowledgements and retransmission.
3. Ordered Delivery: Delivers data to the application in the correct sequence.
4. Error Detection: Uses checksums to detect corrupted segments.
5. Flow Control: Prevents a fast sender from overwhelming a receiver.
6. Congestion Control: Adjusts transmission according to network congestion.
7. Full-Duplex Communication: Supports simultaneous two-way data transfer.
##### TCP Three-Way Handshake
TCP establishes a connection using three steps:
Client
Server
1. SYN
Client requests a connection.2. SYN-ACK
Server acknowledges and sends its connection request.3. ACK
Client acknowledges. Connection is established.TCP Connection Established
##### TCP Data Transmission Process
1. Application generates data.
2. TCP divides the data into segments.
3. Each segment receives sequence information and a checksum.
4. Segments are transmitted through IP.
5. The receiver checks and acknowledges received data.
6. Lost data can be retransmitted.
7. Data is delivered to the receiving application in order.
##### Applications of TCP
- HTTP/HTTPS web communication.
- Email transmission.
- File transfer.
- SSH remote access.
- Database connections.
**Conclusion**
TCP is suitable for applications where reliable and ordered delivery of data is essential.
#### Q8. What is UDP? Explain its features and working process.
**Answer:**
UDP (User Datagram Protocol) is a connectionless transport-layer protocol that sends data without establishing a connection first.

It provides faster and simpler communication but does not guarantee delivery, ordering, or retransmission.
##### Features of UDP
1. Connectionless communication.
2. Low protocol overhead.
3. No delivery acknowledgement mechanism.
4. No guaranteed packet ordering.
5. No built-in retransmission.
6. No built-in flow or congestion control.
7. Supports broadcast and multicast communication.
##### UDP Working Process
1. Application generates data.
2. UDP adds source and destination port information.
3. It creates UDP datagrams.
4. Datagrams are sent through IP.
5. The receiver passes received datagrams to the appropriate application.
UDP Header
Source Port (16 bits)
Destination Port (16 bits)
Length (16 bits)
Checksum (16 bits)
UDP has a fixed 8-byte header.
##### Applications of UDP
- DNS queries (commonly).
- Live video and audio streaming.
- Online gaming.
- VoIP.
- Real-time communication.
- DHCP.
**Conclusion**
UDP is suitable for applications where low latency is more important than guaranteed delivery.
#### Q9. Differentiate between TCP and UDP.
> **Very Important — 10 Marks**
**Answer:**
TCP and UDP are transport-layer protocols used for communication between applications. However, they differ in reliability, connection establishment, and performance.
| Feature | TCP | UDP |
| --- | --- | --- |
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | No guaranteed delivery |
| Ordering | Preserves byte-stream order | No ordering guarantee |
| Acknowledgement | Yes | No built-in ACK |
| Retransmission | Yes | No built-in retransmission |
| Flow Control | Yes | No |
| Congestion Control | Yes | No built-in mechanism |
| Speed / Overhead | More overhead | Lower overhead |
| Header Size | Minimum 20 bytes | 8 bytes |
| Communication | Unicast | Unicast, multicast, broadcast support in IPv4 |
| Examples | HTTPS, SSH, FTP | DNS, VoIP, gaming |
When to Use TCP?
- File downloads.
- Website communication using HTTP/HTTPS over TCP.
- Email transmission.
- Remote login.
When to Use UDP?
- Online gaming.
- Live audio/video communication.
- Real-time streaming.
- DNS queries.
**Important Note:** Modern HTTP/3 uses QUIC over UDP, with reliability and congestion control implemented by QUIC rather than relying on TCP.
**Conclusion**
TCP prioritizes reliable and ordered delivery, while UDP prioritizes low overhead and low latency.
#### Q10. What is the TCP Connection Termination Process?
**Answer:**
TCP normally terminates a connection using a four-step handshake because each direction of communication is closed independently.
##### Four-Way Handshake
1. FIN: Client sends a FIN segment to indicate it has finished sending data.
2. ACK: Server acknowledges the FIN.
3. FIN: Server sends its own FIN when it is ready to close its sending direction.
4. ACK: Client acknowledges the server's FIN.
Client
Server
FIN
ACK
FIN
ACK
Connection Closed
**Note:** TCP can also terminate connections through an RST (reset) segment in certain situations.
### Part 4: IP Addressing and Network Protocols
#### Q11. What is an IP Address? Explain IPv4 and IPv6.
**Answer:**
An IP (Internet Protocol) Address is a logical address assigned to a network interface to identify it and enable communication across IP networks.
IPv4
IPv4 uses a 32-bit address divided into four 8-bit octets.

**Example:**

192.168.1.10
- Total address size: 32 bits.
- Written in dotted-decimal format.
- Provides approximately 4.3 billion possible addresses.
IPv6
IPv6 uses a 128-bit address.

**Example:**

2001:db8::1
- Total address size: 128 bits.
- Written in hexadecimal notation.
- Provides a significantly larger address space.
- Supports efficient routing and autoconfiguration features.
##### IPv4 vs IPv6
| Feature | IPv4 | IPv6 |
| --- | --- | --- |
| Address Size | 32 bits | 128 bits |
| Format | Decimal | Hexadecimal |
| Example | 192.168.1.1 | 2001:db8::1 |
| Address Space | Smaller | Extremely large |
| Broadcast | Supported | No broadcast; uses multicast instead |
| Header | Variable, 20–60 bytes | Fixed 40 bytes |
| Configuration | Manual or DHCP | SLAAC and/or DHCPv6 |
**Conclusion**
IPv6 was developed primarily to overcome IPv4 address-space limitations and support the continued growth of Internet-connected devices.
#### Q12. What is a MAC Address? Differentiate between MAC and IP Address.
**Answer:**
A MAC (Media Access Control) Address is a link-layer address used to identify a network interface on a local network.

**Example:**

00:1A:2B:3C:4D:5E
MAC Address vs IP Address
| Feature | MAC Address | IP Address |
| --- | --- | --- |
| Layer | Data Link | Network |
| Purpose | Local network interface identification | Logical network addressing |
| Assignment | Usually by manufacturer | Configured or assigned by network |
| Nature | Usually stable | Can change |
| Example | 00:1A:2B:3C:4D:5E | 192.168.1.10 |
| Used By | Switches | Routers |
**Example:** When a computer communicates with another device on the same local network, MAC addresses help deliver Ethernet frames. IP addresses identify the source and destination at the network layer.
#### Q13. What is DNS? Explain how DNS works.
**Answer:**
DNS (Domain Name System) is a distributed naming system that translates human-readable domain names into IP addresses.

**For example:**

www.google.com → IP address of the server.
##### DNS Working Process
1. User enters a domain name in a browser.
2. The device checks its local DNS cache.
3. If no cached answer exists, it queries a DNS resolver.
4. The resolver may query root DNS servers.
5. It follows referrals to the appropriate Top-Level Domain (TLD) server.
6. It queries the authoritative DNS server.
7. The IP address is returned to the resolver.
8. The browser uses the IP address to connect to the destination server.
##### Types of DNS Records
| Record | Purpose |
| --- | --- |
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| CNAME | Creates an alias for another domain name |
| MX | Specifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text information, often used for verification and email security |
**Conclusion**
DNS makes Internet communication easier by allowing users to access services using domain names instead of remembering IP addresses.
#### Q14. What is DHCP? Explain its working process.
**Answer:**
DHCP (Dynamic Host Configuration Protocol) automatically assigns network configuration information to devices.

**It can provide:**
- IP address.
- Subnet mask.
- Default gateway.
- DNS server address.
- Lease duration.
##### DHCP DORA Process
D
Discover

Client broadcasts a request to find DHCP servers.
O
Offer

DHCP server offers an available IP configuration.
R
Request

Client requests the offered configuration.
A
Acknowledge

Server confirms the IP lease and configuration.
DHCP Ports
- Server: UDP port 67.
- Client: UDP port 68.
##### Advantages
- Reduces manual configuration.
- Prevents many IP configuration errors.
- Simplifies network administration.
- Supports automatic address management.
#### Q15. What is HTTP and HTTPS? Differentiate between them.
**Answer:**
HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for transferring web resources between clients and servers.

HTTPS (HTTP Secure) is HTTP communication protected by TLS encryption.
HTTP vs HTTPS
| Feature | HTTP | HTTPS |
| --- | --- | --- |
| Security | No built-in transport encryption | Uses TLS |
| Default Port | 80 | 443 |
| Encryption | No | Yes |
| Data Protection | Not protected by TLS | Protects confidentiality and integrity |
| Authentication | No TLS certificate authentication | Server authentication using certificates |
| Usage | Non-secure web communication | Secure web communication |
How HTTPS Works
1. Browser connects to the web server.
2. A TLS handshake takes place.
3. Server presents its digital certificate.
4. Browser validates the certificate.
5. Client and server establish shared session keys.
6. HTTP data is exchanged through encrypted TLS records.
##### Advantages of HTTPS
- Protects sensitive information.
- Prevents unauthorized reading of transmitted data.
- Helps detect tampering.
- Authenticates the server.
### Part 5: Network Devices and Topologies
#### Q16. Differentiate between Hub, Switch, Router, and Gateway.
**Answer:**
These are networking devices used to connect computers and networks.
| Device | Main Function | OSI Layer (Typical) |
| --- | --- | --- |
| Hub | Broadcasts incoming bits to all ports | Physical |
| Switch | Forwards frames using MAC addresses | Data Link |
| Router | Forwards packets using IP addresses | Network |
| Gateway | Connects systems using different protocols or architectures | Depends on implementation |
##### Explanation
1. Hub
- Connects multiple devices.
- Sends incoming signals to all other ports.
- Does not learn MAC addresses.
- Typically creates one shared collision domain.
2. Switch
- Connects devices in a LAN.
- Learns MAC addresses.
- Forwards frames to the appropriate port.
- Each switch port is typically a separate collision domain.
3. Router
- Connects different IP networks.
- Uses routing tables to forward packets.
- Can connect a LAN to the Internet.
4. Gateway
- Acts as an entry or exit point between networks or systems.
- May translate between different protocols.
- A default gateway is commonly the router used to reach other IP networks.
#### Q17. What is Network Topology? Explain its types.
**Answer:**
Network Topology refers to the physical or logical arrangement of devices and connections in a computer network.
##### Types of Network Topology
1. Bus Topology

All devices share a common communication backbone.
- Simple and inexpensive.
- Backbone failure can affect the whole network.
2. Star Topology

All devices connect to a central hub or switch.
- Easy to manage.
- Central device failure affects connected devices.
3. Ring Topology

Each device connects to two neighboring devices, forming a ring.
- Organized data flow.
- A link failure can disrupt a basic single ring.
4. Mesh Topology

Devices have multiple interconnections.
- High redundancy.
- Expensive and complex.
5. Tree Topology

Devices are arranged hierarchically in branches.
- Suitable for large networks.
- Depends on higher-level links and devices.
6. Hybrid Topology

Combines two or more topology types.
- Flexible and scalable.
- More complex to design.
### Part 6: Routing, Switching, and Network Performance
#### Q18. What is Routing? Explain Static and Dynamic Routing.
**Answer:**
Routing is the process of selecting a path for forwarding IP packets from a source network to a destination network.

Routers use routing tables to make forwarding decisions.
##### Types of Routing
1. Static Routing

Routes are manually configured by a network administrator.

##### Advantages:
- Simple for small networks.
- Predictable.
- No routing protocol overhead.
##### Disadvantages:
- Manual updates are required.
- Difficult to maintain in large networks.
- Does not automatically adapt to topology changes.
2. Dynamic Routing

Routers automatically learn and update routes using routing protocols.

**Examples:**
- RIP.
- OSPF.
- BGP.
##### Advantages:
- Automatically adapts to network changes.
- Suitable for large networks.
- Reduces manual route management.
Static vs Dynamic Routing
| Static Routing | Dynamic Routing |
| --- | --- |
| Manually configured | Automatically learned |
| No routing protocol required | Uses routing protocols |
| Suitable for small networks | Suitable for larger networks |
| Manual updates | Automatically adapts to changes |
#### Q19. What is the difference between a Router and a Switch?
**Answer:**
A switch connects devices within a local network, while a router connects different IP networks.
| Feature | Switch | Router |
| --- | --- | --- |
| Main Function | Connects LAN devices | Connects IP networks |
| Address | MAC Address | IP Address |
| Typical Layer | Layer 2 | Layer 3 |
| Data Unit | Frame | Packet |
| Decision | MAC address table | Routing table |
| Example | Connecting office computers | Connecting office LAN to Internet |
#### Q20. What is Subnetting? Explain with an example.
**Answer:**
Subnetting is the process of dividing a larger IP network into smaller logical networks called subnets.

It improves IP address management, network organization, and traffic isolation.
**Example**
**Suppose we have the network:**

192.168.1.0/24

The /24 prefix means that 24 bits are used for the network portion.

If we divide it into four equal subnets, we borrow two host bits:
\[
2^2=4 \text{ subnets}
\]
**New prefix:**
\[
/26
\]
##### Subnet Table
| Subnet | Network Address | Usable Host Range | Broadcast |
| --- | --- | --- | --- |
| 1 | 192.168.1.0/26 | .1 – .62 | .63 |
| 2 | 192.168.1.64/26 | .65 – .126 | .127 |
| 3 | 192.168.1.128/26 | .129 – .190 | .191 |
| 4 | 192.168.1.192/26 | .193 – .254 | .255 |
Each /26 subnet contains 64 total addresses, of which 62 are normally usable for hosts in traditional IPv4 subnetting.
##### Advantages
- Better IP address management.
- Smaller broadcast domains.
- Improved network organization.
- Easier network administration.
#### Q21. What is Bandwidth, Throughput, Latency, and Jitter?
**Answer:**
These terms describe network performance.
| Term | Meaning | Unit |
| --- | --- | --- |
| Bandwidth | Maximum theoretical data-carrying capacity | bps |
| Throughput | Actual successful data transfer rate | bps |
| Latency | Time taken for data to travel from source to destination | ms |
| Jitter | Variation in packet delay | ms |
**Example**
Suppose an Internet connection has a bandwidth of 100 Mbps but transfers data at 70 Mbps.
- Bandwidth = 100 Mbps.
- Throughput = 70 Mbps.
- Latency = 20 ms.
- Jitter = 3 ms.
##### Importance
- High bandwidth supports large data transfers.
- High throughput indicates effective data transfer.
- Low latency is important for online gaming and video calls.
- Low jitter is important for smooth real-time communication.
### Part 7: Network Security
#### Q22. What is a Firewall? Explain its types and functions.
**Answer:**
A Firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.
##### Functions
- Blocks unauthorized network access.
- Allows permitted communication.
- Filters network traffic.
- Helps protect internal networks.
- Logs network activities.
##### Types of Firewalls
1. Packet Filtering Firewall: Checks packet headers, such as IP addresses, ports, and protocols.
2. Stateful Inspection Firewall: Tracks connection states and makes decisions based on connection context.
3. Proxy Firewall: Acts as an intermediary between clients and servers.
4. Next-Generation Firewall (NGFW): Provides advanced capabilities such as application awareness and intrusion prevention.
**Conclusion**
A firewall is an important security layer that helps protect networks from unauthorized access and malicious traffic.
#### Q23. What is Encryption? Differentiate between Symmetric and Asymmetric Encryption.
**Answer:**
Encryption is the process of converting readable data (plaintext) into an unreadable format (ciphertext) using a cryptographic algorithm and key.
1. Symmetric Encryption
Uses the same secret key for encryption and decryption.

**Example:**

- AES.

##### Advantages:
- Fast.
- Efficient for large amounts of data.
**Disadvantage:**

- Secret key must be shared securely.
2. Asymmetric Encryption
Uses a pair of mathematically related keys:
- Public key.
- Private key.
**Examples:**
- RSA.
- Elliptic Curve Cryptography (ECC).
##### Advantages:
- Supports secure key exchange and digital signatures.
- Public keys can be distributed openly.
##### Disadvantages:

- Generally more computationally expensive than symmetric encryption.
##### Comparison
| Symmetric | Asymmetric |
| --- | --- |
| One shared secret key | Public and private key pair |
| Faster | Generally slower |
| Suitable for bulk encryption | Useful for key exchange and digital signatures |
| Example: AES | Example: RSA, ECC |
**Practical Example:** HTTPS uses asymmetric cryptography and certificates during the TLS handshake, then typically uses symmetric session keys for efficient data encryption.
#### Q24. What is VPN? Explain its working process and benefits.
**Answer:**
VPN (Virtual Private Network) creates an encrypted communication tunnel over an existing network, allowing users or networks to communicate more securely.
##### Working Process
1. User connects to a VPN server.
2. The VPN authenticates the user or device.
3. A secure tunnel is established.
4. Traffic is encrypted according to the VPN protocol.
5. Data travels through the tunnel.
6. The receiving VPN endpoint decrypts and forwards the traffic.
##### Benefits
- Protects data over untrusted networks.
- Supports secure remote access.
- Connects geographically separated office networks.
- Helps protect traffic confidentiality and integrity.
##### Common VPN Technologies
- IPsec.
- OpenVPN.
- WireGuard.
### Part 8: Important Networking Protocols and Ports
#### Q25. What are Network Protocols? Explain common protocols with their port numbers.
**Answer:**
A Network Protocol is a set of rules that defines how devices exchange data over a network.
##### Common Protocols
| Protocol | Purpose | Default Port |
| --- | --- | --- |
| HTTP | Web communication | TCP 80 |
| HTTPS | Secure web communication | TCP 443 |
| FTP | File transfer | TCP 20, 21 |
| SSH | Secure remote login | TCP 22 |
| Telnet | Unencrypted remote login | TCP 23 |
| SMTP | Sending email | TCP 25 |
| DNS | Domain name resolution | UDP/TCP 53 |
| DHCP | Automatic IP configuration | UDP 67, 68 |
| POP3 | Receiving email | TCP 110 |
| IMAP | Email access and synchronization | TCP 143 |
| SNMP | Network management | UDP 161, 162 |
| RDP | Remote desktop | TCP/UDP 3389 |
| NTP | Time synchronization | UDP 123 |
**Important Note:** Some protocols use additional ports or alternative configurations. For example, secure email submission commonly uses TCP 587, and implicit TLS IMAP commonly uses TCP 993.
### Part 9: Additional Important 10-Mark Questions
#### Q26. What is ARP? Explain its working process.
**Answer:**
ARP (Address Resolution Protocol) is used in IPv4 local networks to discover the MAC address associated with a known IPv4 address.
##### Working Process
1. A device checks its ARP cache.
2. If the mapping is unavailable, it broadcasts an ARP Request.
3. The device with the matching IP address sends an ARP Reply.
4. The sender stores the IP-to-MAC mapping in its ARP cache.
5. The sender can now transmit the Ethernet frame to that MAC address.
**Example**
A computer wants to send data to 192.168.1.20 on the same LAN but does not know its MAC address. It sends an ARP Request to discover the corresponding MAC address.

**Note:** IPv6 uses Neighbor Discovery Protocol (NDP), not ARP.
#### Q27. What is Congestion Control and Flow Control in TCP?
**Answer:**
Both are mechanisms used by TCP, but they solve different problems.

**Flow Control:** Prevents the sender from sending more data than the receiver can handle.

TCP uses the receiver's advertised window to control how much unacknowledged data can be sent.

**Congestion Control:** Prevents excessive traffic from overwhelming the network.

TCP uses mechanisms such as congestion windows and congestion avoidance algorithms.
##### Comparison
| Flow Control | Congestion Control |
| --- | --- |
| Protects receiver | Protects network |
| Uses receiver window | Uses congestion window |
| Based on receiver capacity | Based on network conditions |
| Prevents receiver buffer overflow | Helps avoid network congestion |
#### Q28. What is Packet Switching? Differentiate between Packet Switching and Circuit Switching.
**Answer:**
Packet Switching is a communication technique in which data is divided into smaller packets and transmitted through a network. Packets may travel through different routes and are reassembled at the destination.

Circuit Switching establishes a dedicated communication path between two devices for the duration of a communication session.
##### Comparison
| Packet Switching | Circuit Switching |
| --- | --- |
| Data is divided into packets | Dedicated circuit is established |
| Network resources are shared | Resources are reserved |
| Efficient for bursty traffic | Suitable for continuous reserved communication |
| Packets may take different paths | Uses an established circuit |
| Example: Internet | Traditional telephone networks |
#### Q29. What is a Socket in Computer Networking?
**Answer:**
A Socket is a communication endpoint used by applications to send and receive data over a network.

**A socket is commonly identified by:**
- IP address.
- Transport protocol.
- Port number.
**Example**
A web server listens on TCP port 443 for HTTPS connections.

A client connects to the server's IP address and port 443 to communicate.
##### Types
1. TCP Socket: Provides connection-oriented communication.
2. UDP Socket: Provides connectionless datagram communication.
##### Applications
- Web applications.
- Chat applications.
- Multiplayer games.
- Client-server systems.
- Real-time communication.
#### Q30. What is NAT? Explain its working process.
**Answer:**
NAT (Network Address Translation) is a technique used by routers to translate IP addresses between different networks.

It is commonly used to allow multiple private-network devices to share a public IPv4 address.
##### Working Process
1. A device sends a packet from a private IP address.
2. The router receives the packet.
3. The router translates the source address to its public IP address.
4. With PAT, it also tracks the source port.
5. The packet travels to the Internet.
6. When the response returns, the router uses its translation table to forward it to the correct internal device.
##### Types
- Static NAT.
- Dynamic NAT.
- Port Address Translation (PAT).
##### Advantages
- Conserves public IPv4 addresses.
- Allows private networks to access the Internet.
- Hides internal addressing from external networks.
**Note:** NAT is not a replacement for a firewall and does not by itself guarantee network security.
### Part 10: Scenario-Based Networking Questions
| Scenario | Suitable Protocol / Device / Concept |
| --- | --- |
| Accessing a website securely | HTTPS |
| Converting a domain name to an IP address | DNS |
| Automatically assigning an IP address | DHCP |
| Sending files reliably | TCP |
| Real-time voice communication | UDP or QUIC-based solutions |
| Connecting computers within an office | Switch |
| Connecting two different IP networks | Router |
| Finding a MAC address from an IPv4 address | ARP |
| Secure remote server access | SSH |
| Encrypting communication over the Internet | TLS |
| Blocking unauthorized traffic | Firewall |
| Connecting a remote employee securely | VPN |
| Dividing a large network into smaller networks | Subnetting |
| Monitoring network traffic and performance | SNMP |
| Synchronizing system clocks | NTP |
| Translating private IP addresses to public IP | NAT/PAT |
### Part 11: Most Important Questions to Prepare First
> **High Priority**
| Priority | Question / Topic |
| --- | --- |
| 1 | OSI Model — Seven Layers |
| 2 | TCP/IP Model — Four Layers |
| 3 | OSI vs TCP/IP Model |
| 4 | TCP vs UDP |
| 5 | TCP Three-Way Handshake |
| 6 | TCP Four-Way Termination |
| 7 | IPv4 vs IPv6 |
| 8 | IP Address vs MAC Address |
| 9 | DNS and DHCP |
| 10 | Hub vs Switch vs Router vs Gateway |
| 11 | HTTP vs HTTPS |
| 12 | Network Topologies |
| 13 | Static vs Dynamic Routing |
| 14 | Subnetting and CIDR |
| 15 | Firewall and VPN |
| 16 | Network Protocols and Port Numbers |
| 17 | ARP |
| 18 | Flow Control vs Congestion Control |
| 19 | Packet Switching vs Circuit Switching |
| 20 | Bandwidth, Throughput, Latency, and Jitter |
### Exam Writing Strategy for 10 Marks
For a full-mark answer, organize your response in this order:
1. Definition: Explain the concept in 2–3 sentences.
2. Architecture or Diagram: Draw a clear, labeled diagram where applicable.
3. Explanation: Describe the layers, components, or working process.
4. Example: Give a practical networking example.
5. Comparison: Add a table if the question asks for differences.
6. Advantages and Applications: Mention relevant benefits and use cases.
7. Conclusion: Summarize the main purpose in 1–2 sentences.
**My recommendation:** Master OSI, TCP/IP, TCP vs UDP, IP addressing, DNS, DHCP, subnetting, routing, and network devices first. These topics form the foundation for understanding most computer networking questions.

**Database question**
## Database Management System (DBMS) — Exam Preparation
CSE Written Exam Preparation | 10-Mark Questions with Best Candidate Answers

This guide covers important database topics for Software Programmer and Junior Developer written examinations, including DBMS, RDBMS, SQL, normalization, keys, joins, transactions, ACID properties, indexing, stored procedures, and database security.
### Part 1: Database Fundamentals
#### Q1. What is a Database? What is DBMS? Explain its advantages.
**Answer:**
**Database:** A database is an organized collection of related data that can be easily accessed, managed, updated, and retrieved.

**DBMS (Database Management System):** A DBMS is software that allows users to create, store, retrieve, update, and manage data in a database.

**Examples:**
- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server
- MongoDB
##### Main Functions of DBMS
1. Data storage and retrieval.
2. Data insertion, updating, and deletion.
3. Data security and access control.
4. Data integrity management.
5. Backup and recovery.
6. Transaction management.
7. Concurrent user access.
##### Advantages of DBMS
- Reduces data redundancy.
- Improves data consistency.
- Provides data security.
- Supports multiple users.
- Maintains data integrity.
- Provides backup and recovery.
- Makes data management easier.
**Conclusion**
DBMS provides an organized and efficient way to store, manage, and retrieve data securely.
#### Q2. Differentiate between DBMS and RDBMS.
> **Very Important — 10 Marks**
**Answer:**
DBMS is software used to manage databases. It may store data in different structures.

RDBMS (Relational Database Management System) is a type of DBMS that organizes data into related tables consisting of rows and columns.
DBMS vs RDBMS
| Feature | DBMS | RDBMS |
| --- | --- | --- |
| Meaning | Database Management System | Relational Database Management System |
| Data Storage | Different data structures | Tables |
| Relationships | May not support relational tables | Supports relationships between tables |
| Keys | Depends on the system | Uses primary and foreign keys |
| Normalization | Not necessarily based on relational normalization | Supports relational normalization |
| Data Integrity | Depends on implementation | Supports relational constraints |
| Examples | File-based DBMS, some NoSQL systems | MySQL, PostgreSQL, SQL Server, Oracle |
**Example**
A relational database for a university may contain:

Students Table
| student_id | name |
| --- | --- |
| 1 | Murad |
| 2 | Rahim |
Courses Table
| course_id | course_name |
| --- | --- |
| 101 | Database |
| 102 | Networking |
Enrollment Table
| student_id | course_id |
| --- | --- |
| 1 | 101 |
| 2 | 102 |
The Enrollment table connects students with courses using foreign keys.
**Conclusion**
RDBMS is suitable for structured data and applications that require relationships, constraints, and transactions.
#### Q3. Differentiate between SQL and NoSQL Databases.
**Answer:**
**SQL Database:** A relational database that generally stores structured data in tables and uses SQL (Structured Query Language) to manage and query data.

**NoSQL Database:** A category of databases designed to support data models such as documents, key-value pairs, wide-column stores, and graphs.
SQL vs NoSQL
| Feature | SQL | NoSQL |
| --- | --- | --- |
| Data Model | Relational tables | Document, key-value, graph, wide-column |
| Schema | Generally predefined | Often flexible |
| Query Language | SQL | Depends on database |
| Relationships | Supports joins and foreign keys | Depends on the database and data model |
| Scalability | Supports vertical and horizontal scaling | Often designed for distributed horizontal scaling |
| Transactions | Strong relational transaction support | Varies by database |
| Examples | PostgreSQL, MySQL, SQL Server | MongoDB, Redis, Cassandra, Neo4j |
**SQL Example**
SELECT * FROM students
WHERE department = 'CSE';
**NoSQL Example (MongoDB)**
db.students.find({
**department:** "CSE"
});
When to Use SQL?
- Banking systems.
- Financial applications.
- Inventory management.
- School management systems.
- Applications requiring complex relationships and transactions.
When to Use NoSQL?
- Flexible document-based applications.
- Real-time caching.
- Large-scale distributed data systems.
- Applications with rapidly changing data structures.
**Conclusion**
SQL and NoSQL databases serve different requirements. The choice depends on data structure, consistency requirements, scalability, and application needs.
#### Q4. What is a Database Schema? Differentiate between Schema and Instance.
**Answer:**
**Database Schema:** A database schema is the logical structure or blueprint of a database. It defines tables, columns, data types, relationships, and constraints.

**Database Instance:** A database instance refers to the actual data stored in the database at a particular point in time.
##### Comparison
| Schema | Instance |
| --- | --- |
| Defines database structure | Represents current database data |
| Changes less frequently | Changes frequently |
| Blueprint of database | Snapshot of database |
| Defines tables and relationships | Contains actual records |
**Example**
**Schema:**
CREATE TABLE Students (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(50)
);
**Instance:**
| id | name | department |
| --- | --- | --- |
| 1 | Murad | CSE |
| 2 | Rahim | EEE |
The table definition is the schema, while the stored rows form the instance.
### Part 2: Keys and Relationships
#### Q5. What is a Primary Key, Foreign Key, Candidate Key, and Composite Key?
> **Very Important — 10 Marks**
**Answer:**
A Key is an attribute or combination of attributes used to identify records and establish relationships between database tables.
##### Types of Keys
1. Primary Key

A primary key uniquely identifies each row in a table.

**Properties:**
- Must be unique.
- Cannot contain NULL values.
- Only one primary key constraint per table, though it may contain multiple columns.
**Example:**
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100)
);
2. Foreign Key

A foreign key is an attribute or set of attributes that references a candidate key, commonly the primary key, of another or the same table.

It helps maintain referential integrity.
CREATE TABLE Enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id INT,
    FOREIGN KEY (student_id)
        REFERENCES Students(student_id)
);
3. Candidate Key

A candidate key is a minimal set of attributes that can uniquely identify each row.

A table may have multiple candidate keys, but one is selected as the primary key.

4. Composite Key

A composite key consists of two or more columns that together uniquely identify a record.

**Example:**
CREATE TABLE Enrollment (
    student_id INT,
    course_id INT,
    PRIMARY KEY (student_id, course_id)
);
5. Alternate Key

A candidate key that is not selected as the primary key is called an alternate key.

6. Super Key

A super key is any set of one or more attributes that uniquely identifies a row. It may contain unnecessary attributes.
##### Comparison
| Key | Purpose |
| --- | --- |
| Primary Key | Uniquely identifies a row |
| Foreign Key | Establishes relationships |
| Candidate Key | Minimal unique identifier |
| Composite Key | Uses multiple columns |
| Alternate Key | Candidate key not selected as primary |
| Super Key | Any unique identifier, possibly non-minimal |
#### Q6. What are Relationships in a Database? Explain their types.
**Answer:**
A Database Relationship defines how records in one table are associated with records in another table.
##### Types of Relationships
1. One-to-One (1:1)

One record in Table A is associated with at most one record in Table B, and vice versa.

**Example:** Person and Passport.

2. One-to-Many (1:N)

One record in Table A can be associated with multiple records in Table B.

**Example:** One department has many employees.

3. Many-to-Many (M:N)

Multiple records in Table A can be associated with multiple records in Table B.

**Example:** Students can enroll in many courses, and each course can have many students.

This relationship is implemented using a junction or bridge table.
Relationship Diagram
One-to-One
Person
1 ─── 1
Passport
One-to-Many
Department
1 ─── N
Employee
Many-to-Many
Student
N ─── M
Course
Many-to-many relationships are normally implemented using an Enrollment table.
### Part 3: Database Normalization
#### Q7. What is Database Normalization? Explain 1NF, 2NF, 3NF, and BCNF.
> **Very Important — 10 Marks**
**Answer:**
Database Normalization is the process of organizing data in relational tables to reduce data redundancy and prevent insertion, update, and deletion anomalies.
##### Why Is Normalization Needed?
1. Reduces duplicate data.
2. Improves data consistency.
3. Prevents data anomalies.
4. Makes database maintenance easier.
5. Improves logical database design.
1. First Normal Form (1NF)
**A table is in 1NF if:**
- Each column contains atomic (single) values.
- There are no repeating groups or multivalued columns.
- Each row can be uniquely identified.
**Not in 1NF:**
| student_id | name | phone |
| --- | --- | --- |
| 1 | Murad | 01711, 01822 |
**In 1NF:**
| student_id | name | phone |
| --- | --- | --- |
| 1 | Murad | 01711 |
| 1 | Murad | 01822 |
Each phone value is stored separately. A practical design may use a separate StudentPhones table.
2. Second Normal Form (2NF)
**A table is in 2NF if:**
- It is already in 1NF.
- Every non-key attribute is fully dependent on the whole candidate key, meaning there is no partial dependency on a proper subset of a candidate key.
**Example:**
| student_id | course_id | student_name | course_name |
| --- | --- | --- | --- |
| 1 | 101 | Murad | Database |
| 2 | 102 | Rahim | Networking |
If the composite key is (student_id, course_id):
- student_name depends only on student_id.
- course_name depends only on course_id.
This creates partial dependencies.

**Solution:** Divide the table into Students, Courses, and Enrollments.
3. Third Normal Form (3NF)
**A table is in 3NF if:**
- It is already in 2NF.
- No non-key attribute has a transitive dependency on a candidate key.
In simple terms, non-key attributes should depend on the key, the whole key, and nothing but the key.

**Example:**
| student_id | student_name | department_id | department_name |
| --- | --- | --- | --- |
| 1 | Murad | 10 | CSE |
| 2 | Rahim | 20 | EEE |
**Here:**
- student_id → department_id
- department_id → department_name
So department_name depends transitively on student_id.

**Solution:** Separate into Students and Departments tables.
4. Boyce-Codd Normal Form (BCNF)
A table is in BCNF if, for every non-trivial functional dependency:
\[
X \rightarrow Y
\]
X must be a super key.

BCNF is stricter than 3NF.
##### Normalization Summary
| Normal Form | Main Rule |
| --- | --- |
| 1NF | Atomic values; no repeating groups |
| 2NF | 1NF + no partial dependency of non-prime attributes on candidate keys |
| 3NF | 2NF + no transitive dependency of non-prime attributes on candidate keys |
| BCNF | Every determinant of a non-trivial functional dependency is a super key |
**Conclusion**
Normalization improves database structure, reduces redundancy, and maintains data integrity.
#### Q8. What are Insertion, Update, and Deletion Anomalies?
**Answer:**
Database anomalies are problems caused by poorly designed tables and unnecessary data duplication.
1. Insertion Anomaly
Occurs when some information cannot be inserted without adding unrelated information.

**Example:** A new department cannot be stored until at least one employee joins it, because both are stored in one table.
2. Update Anomaly
Occurs when the same information is stored in multiple rows and must be updated in every location.

**Example:** Changing a department name requires updating many employee records.
3. Deletion Anomaly
Occurs when deleting one record unintentionally removes other important information.

**Example:** Deleting the last employee of a department also deletes the only stored information about that department.
##### Solution
Database normalization separates entities into related tables and reduces these anomalies.
### Part 4: SQL Fundamentals
#### Q9. What is SQL? Explain its types of commands.
**Answer:**
SQL (Structured Query Language) is a standard language used to create, manage, retrieve, and manipulate data in relational databases.
##### Types of SQL Commands
1. DDL (Data Definition Language)

Used to define or modify database structures.

**Commands:**
- CREATE
- ALTER
- DROP
- TRUNCATE
**Example:**
CREATE TABLE Students (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);
2. DML (Data Manipulation Language)

Used to insert, update, and delete records.

**Commands:**
- INSERT
- UPDATE
- DELETE
**Example:**
INSERT INTO Students (id, name)
VALUES (1, 'Murad');
3. DQL (Data Query Language)

Used to retrieve data.

**Command:**

- SELECT

**Example:**
SELECT * FROM Students;
4. DCL (Data Control Language)

Used to control database permissions.

**Commands:**
- GRANT
- REVOKE
5. TCL (Transaction Control Language)

Used to manage transactions.

**Commands:**
- COMMIT
- ROLLBACK
- SAVEPOINT
##### Summary
| Category | Purpose | Commands |
| --- | --- | --- |
| DDL | Define structure | CREATE, ALTER, DROP, TRUNCATE |
| DML | Modify data | INSERT, UPDATE, DELETE |
| DQL | Retrieve data | SELECT |
| DCL | Control permissions | GRANT, REVOKE |
| TCL | Manage transactions | COMMIT, ROLLBACK, SAVEPOINT |
#### Q10. What is the difference between DELETE, TRUNCATE, and DROP?
**Answer:**
These SQL commands are used to remove data or database objects, but their behavior is different.
| Feature | DELETE | TRUNCATE | DROP |
| --- | --- | --- | --- |
| Purpose | Removes selected or all rows | Removes all rows | Removes entire database object |
| WHERE Clause | Supported | Not supported | Not supported |
| Table Structure | Remains | Remains | Removed |
| Selective Removal | Yes | No | No |
| Typical Use | Delete specific records | Empty a table | Remove a table |
| Transaction Behavior | Depends on DBMS | Depends on DBMS | Depends on DBMS |
**DELETE Example**
DELETE FROM Students
WHERE id = 1;
Deletes the student whose ID is 1.
**TRUNCATE Example**
TRUNCATE TABLE Students;
Removes all rows while keeping the table structure.
**DROP Example**
DROP TABLE Students;
Removes the table structure and its data.

**Note:** Transaction, rollback, identity-reset, and foreign-key behavior can vary between database systems.
#### Q11. What is a JOIN in SQL? Explain its types with examples.
> **Very Important — 10 Marks**
**Answer:**
A JOIN is an SQL operation used to combine rows from two or more tables based on a related column.

Suppose we have two tables.

Students
| student_id | name | department_id |
| --- | --- | --- |
| 1 | Murad | 10 |
| 2 | Rahim | 20 |
| 3 | Karim | 30 |
Departments
| department_id | department_name |
| --- | --- |
| 10 | CSE |
| 20 | EEE |
| 40 | BBA |
1. INNER JOIN
Returns only matching records from both tables.
SELECT s.name, d.department_name
FROM Students s
INNER JOIN Departments d
    ON s.department_id = d.department_id;
**Result:** Murad-CSE and Rahim-EEE.
2. LEFT JOIN
Returns all rows from the left table and matching rows from the right table. Unmatched right-side values become NULL.
SELECT s.name, d.department_name
FROM Students s
LEFT JOIN Departments d
    ON s.department_id = d.department_id;
**Result:** Murad-CSE, Rahim-EEE, Karim-NULL.
3. RIGHT JOIN
Returns all rows from the right table and matching rows from the left table.
SELECT s.name, d.department_name
FROM Students s
RIGHT JOIN Departments d
    ON s.department_id = d.department_id;
**Result:** Murad-CSE, Rahim-EEE, NULL-BBA.
4. FULL OUTER JOIN
Returns all matching and non-matching rows from both tables.
SELECT s.name, d.department_name
FROM Students s
FULL OUTER JOIN Departments d
    ON s.department_id = d.department_id;
5. CROSS JOIN
Returns the Cartesian product of two tables.
SELECT s.name, d.department_name
FROM Students s
CROSS JOIN Departments d;
If the first table has 3 rows and the second has 3 rows, the result has 9 rows.
JOIN Summary
| JOIN Type | Result |
| --- | --- |
| INNER JOIN | Only matching rows |
| LEFT JOIN | All left rows + matching right rows |
| RIGHT JOIN | All right rows + matching left rows |
| FULL OUTER JOIN | All rows from both tables |
| CROSS JOIN | Every possible combination |
#### Q12. What is the difference between WHERE and HAVING?
**Answer:**
Both WHERE and HAVING are used to filter query results, but they work at different stages.
| WHERE | HAVING |
| --- | --- |
| Filters individual rows | Filters groups |
| Applied before GROUP BY aggregation | Applied after grouping |
| Usually does not use aggregate functions directly | Commonly uses aggregate functions |
| Works without GROUP BY | Commonly used with GROUP BY |
WHERE Example
SELECT *
FROM Employees
WHERE salary > 30000;
Returns employees whose salary is greater than 30,000.
HAVING Example
SELECT department_id, AVG(salary)
FROM Employees
GROUP BY department_id
HAVING AVG(salary) > 40000;
Returns departments whose average salary is greater than 40,000.
#### Q13. What is GROUP BY in SQL? Explain with an example.
**Answer:**
GROUP BY is an SQL clause used to group rows having the same values in specified columns. It is commonly used with aggregate functions.
**Example**
**Employees Table:**
| id | name | department | salary |
| --- | --- | --- | --- |
| 1 | Murad | CSE | 50000 |
| 2 | Rahim | CSE | 60000 |
| 3 | Karim | EEE | 45000 |
| 4 | Hasan | EEE | 55000 |
**Query:**
SELECT department, AVG(salary) AS average_salary
FROM Employees
GROUP BY department;
**Result:**
| department | average_salary |
| --- | --- |
| CSE | 55000 |
| EEE | 50000 |
##### Common Aggregate Functions
| Function | Purpose |
| --- | --- |
| COUNT() | Counts rows or non-NULL values |
| SUM() | Calculates total |
| AVG() | Calculates average |
| MAX() | Returns maximum |
| MIN() | Returns minimum |
### Part 5: SQL Constraints and Functions
#### Q14. What are SQL Constraints? Explain their types.
**Answer:**
SQL Constraints are rules applied to table columns to maintain the accuracy, validity, and integrity of data.
##### Types of Constraints
1. NOT NULL: Prevents NULL values.
2. UNIQUE: Ensures values are unique.
3. PRIMARY KEY: Uniquely identifies each row and does not allow NULL.
4. FOREIGN KEY: Enforces referential integrity.
5. CHECK: Ensures values satisfy a specified condition.
6. DEFAULT: Provides a default value when one is not supplied.
**Example**
CREATE TABLE Employees (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    age INT CHECK (age >= 18),
    salary DECIMAL(10,2) DEFAULT 30000,
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES Departments(department_id)
);
##### Advantages
- Prevents invalid data.
- Maintains data consistency.
- Enforces relationships.
- Reduces application-level validation errors.
#### Q15. What is NULL in SQL? Differentiate between NULL, 0, and an Empty String.
**Answer:**
NULL represents a missing, unknown, or unavailable value in a database.
| Value | Meaning |
| --- | --- |
| NULL | Missing or unknown value |
| 0 | Numeric value zero |
| '' | Empty string with zero characters |
Checking NULL Values
**Correct:**
SELECT *
FROM Employees
WHERE department_id IS NULL;
**Incorrect:**
SELECT *
FROM Employees
WHERE department_id = NULL;
Use IS NULL and IS NOT NULL to check NULL values.
**COALESCE Example**
SELECT name,
       COALESCE(phone, 'Not Provided') AS phone
FROM Employees;
COALESCE returns the first non-NULL expression.
#### Q16. What is an Index in a Database? Explain its types and advantages.
> **Very Important — 10 Marks**
**Answer:**
A Database Index is a data structure that helps the database find records more efficiently without scanning every row in a table.

It works similarly to the index of a book.
**Example**
Without an index, the database may need to scan many employee records to find a particular employee.
SELECT *
FROM Employees
WHERE email = 'murad@example.com';
**Create an index:**
CREATE INDEX idx_employee_email
ON Employees(email);
Now the database may use the index to locate matching records more efficiently.
##### Types of Indexes
1. Primary Index: An index associated with a primary access key; the term has specific meanings in different database systems.
2. Unique Index: Prevents duplicate indexed key values.
3. Composite Index: Uses multiple columns.
4. Clustered Index: Determines or closely controls the physical/logical ordering of table rows, depending on the DBMS.
5. Non-Clustered Index: Maintains a separate index structure pointing to table rows.
6. B-Tree Index: A balanced tree-based index used for many equality and range queries.
##### Advantages
- Improves data retrieval speed.
- Helps query filtering.
- Supports efficient sorting and joins.
- Can enforce uniqueness.
##### Disadvantages
- Requires additional storage.
- Can slow INSERT, UPDATE, and DELETE operations.
- Needs maintenance.
**Conclusion**
Indexes improve query performance, but they should be created based on actual query patterns rather than on every column.
### Part 6: Transactions and ACID Properties
#### Q17. What is a Database Transaction? Explain ACID Properties.
> **Very Important — 10 Marks**
**Answer:**
A Database Transaction is a logical unit of work consisting of one or more database operations that should be completed successfully as a single unit.

A transaction follows the ACID properties to maintain data reliability and consistency.
##### ACID Properties
1. Atomicity

A transaction is completed entirely or not at all.

**Example:** In a bank transfer, money must be deducted from one account and added to another account together.

2. Consistency

A transaction must preserve database rules and constraints, moving the database from one valid state to another.

3. Isolation

Concurrent transactions should not interfere with each other in a way that produces invalid results. The isolation level determines the guarantees provided.

4. Durability

Once a transaction is committed, its changes must survive failures according to the database's durability guarantees.
##### Bank Transfer Example
Suppose account A has 5,000 and account B has 2,000.

Transfer 1,000 from A to B.
BEGIN;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 1;

UPDATE Accounts
SET balance = balance + 1000
WHERE account_id = 2;

COMMIT;
If any operation fails, the transaction can be rolled back instead of leaving a partial transfer.
ROLLBACK;
##### ACID Summary
| Property | Meaning |
| --- | --- |
| Atomicity | All or nothing |
| Consistency | Maintains valid database state |
| Isolation | Controls interference between concurrent transactions |
| Durability | Committed changes persist |
#### Q18. What are COMMIT, ROLLBACK, and SAVEPOINT?
**Answer:**
These are Transaction Control Language (TCL) commands used to manage database transactions.

1. COMMIT

Permanently saves the changes made by the current transaction.
BEGIN;

UPDATE Employees
SET salary = 50000
WHERE id = 1;

COMMIT;
2. ROLLBACK

Cancels uncommitted changes made in the current transaction.
BEGIN;

DELETE FROM Employees
WHERE id = 1;

ROLLBACK;
3. SAVEPOINT

Creates a point inside a transaction to which we can roll back.
BEGIN;

UPDATE Accounts
SET balance = balance - 500
WHERE account_id = 1;

SAVEPOINT transfer_point;

UPDATE Accounts
SET balance = balance + 500
WHERE account_id = 2;

ROLLBACK TO SAVEPOINT transfer_point;

COMMIT;
##### Comparison
| Command | Purpose |
| --- | --- |
| COMMIT | Saves transaction changes |
| ROLLBACK | Cancels uncommitted changes |
| SAVEPOINT | Creates a rollback point |
#### Q19. What is Database Concurrency Control? Explain common problems.
**Answer:**
Concurrency Control is the process of managing simultaneous database transactions to maintain data consistency and isolation.
##### Common Problems
1. Dirty Read

A transaction reads data modified by another transaction that has not yet committed.

2. Non-Repeatable Read

A transaction reads the same row twice and gets different committed values because another transaction updated it.

3. Phantom Read

A transaction repeats a query and finds new or missing rows because another transaction inserted or deleted rows that match the query condition.

4. Lost Update

Two transactions update the same data, and one update unintentionally overwrites the other.
##### Solutions
- Locks.
- MVCC (Multi-Version Concurrency Control).
- Appropriate transaction isolation levels.
- Optimistic concurrency control.
- Pessimistic concurrency control.
**Conclusion**
Concurrency control ensures reliable database operations when multiple users access or modify data simultaneously.
#### Q20. What are Transaction Isolation Levels?
**Answer:**
Transaction isolation levels define how much one transaction is isolated from changes made by other concurrent transactions.
##### Four Common SQL Isolation Levels
| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
| --- | --- | --- | --- |
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Standard permits it; DBMS behavior may differ |
| Serializable | Prevented | Prevented | Prevented |
##### Explanation
1. Read Uncommitted: Allows reading uncommitted changes.
2. Read Committed: Reads only committed data.
3. Repeatable Read: Ensures repeated reads of existing rows remain stable within the transaction.
4. Serializable: Provides the strongest standard isolation, making concurrent execution equivalent to some serial order.
**Note:** Actual behavior can differ between database systems. PostgreSQL's Repeatable Read, for example, prevents phantom reads through its MVCC implementation.
### Part 7: Advanced Database Concepts
#### Q21. What is a Stored Procedure? Differentiate between Stored Procedure and Function.
**Answer:**
A Stored Procedure is a group of SQL statements stored in the database and executed when called.

It helps reuse database logic and perform multiple operations.
Example (SQL Server)
CREATE PROCEDURE GetAllEmployees
AS
BEGIN
    SELECT * FROM Employees;
END;
**Execute:**
EXEC GetAllEmployees;
Stored Procedure vs Function
| Stored Procedure | Function |
| --- | --- |
| Performs database operations | Primarily calculates and returns a value |
| May return result sets and output parameters | Must return a value or table, depending on DBMS |
| Can often perform transaction-related operations | Often has restrictions on side effects |
| Called using procedure syntax | Often used in expressions or queries |
**Note:** Exact differences depend on the DBMS. PostgreSQL, SQL Server, and MySQL have different procedure and function rules.
#### Q22. What is a Trigger in a Database? Explain its types.
**Answer:**
A Database Trigger is a database program that automatically executes when a specified event occurs on a table or database.
##### Common Trigger Events
- INSERT
- UPDATE
- DELETE
##### Types of Triggers
1. BEFORE Trigger: Executes before a specified operation.
2. AFTER Trigger: Executes after a specified operation.
3. INSTEAD OF Trigger: Executes instead of the original operation; supported in some DBMSs.
4. Row-Level Trigger: Executes once for each affected row.
5. Statement-Level Trigger: Executes once for the entire statement.
Example (PostgreSQL)
CREATE OR REPLACE FUNCTION log_employee_insert()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO EmployeeLogs(employee_id, action)
    VALUES (NEW.id, 'INSERT');

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER employee_insert_trigger
AFTER INSERT ON Employees
FOR EACH ROW
EXECUTE FUNCTION log_employee_insert();
##### Applications
- Audit logging.
- Automatic timestamp updates.
- Enforcing complex business rules.
- Maintaining related data.
#### Q23. What is a View in SQL? Explain its advantages.
**Answer:**
A View is a virtual table based on the result of an SQL query. It usually stores the query definition rather than a separate copy of the underlying data.
**Example**
CREATE VIEW CSE_Students AS
SELECT student_id, name
FROM Students
WHERE department = 'CSE';
**Retrieve data:**
SELECT * FROM CSE_Students;
##### Advantages
- Simplifies complex queries.
- Restricts access to selected columns or rows.
- Improves logical data abstraction.
- Provides reusable query definitions.
- Helps maintain consistent reporting logic.
View vs Table
| View | Table |
| --- | --- |
| Usually virtual | Stores actual records |
| Based on a query | Has its own data structure |
| May restrict displayed data | Contains its defined records |
| Can depend on other tables | Can exist independently |
#### Q24. What is Database Backup and Recovery?
**Answer:**
Database Backup is the process of creating a copy of database data so it can be restored if data is lost or damaged.

Database Recovery is the process of restoring the database to a usable and consistent state after a failure.
##### Types of Backup
1. Full Backup: Copies the entire database.
2. Incremental Backup: Copies changes made since the previous backup.
3. Differential Backup: Copies changes made since the last full backup.
4. Transaction Log Backup: Saves transaction log records where supported.
##### Recovery Techniques
- Transaction logs.
- Checkpoints.
- Rollback.
- Roll-forward recovery.
- Point-in-time recovery.
##### Importance
- Protects against hardware failure.
- Helps recover from accidental deletion.
- Supports disaster recovery.
- Reduces data loss.
- Maintains business continuity.
#### Q25. What is Database Replication and Sharding?
**Answer:**
Database Replication is the process of maintaining copies of database data across multiple database servers.

Database Sharding is the process of dividing a large dataset into smaller parts and distributing them across multiple database servers.
##### Replication
**Example:**
- Primary database handles writes.
- Replica databases may serve read requests.
##### Advantages:
- Improves read scalability.
- Supports availability and disaster recovery.
- Provides additional copies of data.
##### Sharding
**Example:**

A user database is divided based on user ID:
- Shard 1: User IDs 1–100,000.
- Shard 2: User IDs 100,001–200,000.
- Shard 3: User IDs 200,001–300,000.
##### Advantages:
- Distributes storage.
- Supports horizontal scaling.
- Can improve performance for large datasets.
Replication vs Sharding
| Replication | Sharding |
| --- | --- |
| Creates copies of data | Divides data into partitions |
| Improves availability and read scaling | Improves storage and workload distribution |
| Same logical dataset on replicas | Different subsets on shards |
| Often used for high availability | Often used for very large datasets |
### Part 8: Database Design and Architecture
#### Q26. What is an ER Diagram? Explain its components.
**Answer:**
An ER Diagram (Entity-Relationship Diagram) is a visual representation of database entities, their attributes, and the relationships between them.

It is used during database design to understand the structure of a system.
##### Main Components
1. Entity: A real-world object, such as Student or Employee.
2. Attribute: A property of an entity, such as name or email.
3. Relationship: An association between entities.
4. Primary Key: Uniquely identifies an entity record.
5. Cardinality: Defines relationship multiplicity, such as 1:1, 1:N, and M:N.
**Example:** Student Course Management
Students
student_id (PK)nameemail
1 : N
Enrollments
enrollment_id (PK)student_id (FK)course_id (FK)
Courses
course_id (PK)course_namecredits
Students and Courses have a many-to-many relationship implemented through Enrollments.
##### Advantages
- Makes database structure clear.
- Identifies entities and relationships.
- Helps detect missing attributes.
- Supports normalization.
- Makes database implementation easier.
#### Q27. Explain the Three-Schema Architecture of DBMS.
**Answer:**
The Three-Schema Architecture divides a database system into three levels to provide data abstraction and data independence.
##### Three Levels
1. External Level (View Level)
- Describes how individual users see the data.
- Different users can have different views.
- Hides unnecessary information.
2. Conceptual Level (Logical Level)
- Describes the overall logical structure of the database.
- Defines entities, relationships, and constraints.
- Hides physical storage details.
3. Internal Level (Physical Level)
- Describes how data is physically stored.
- Includes file organization, indexes, and storage structures.
##### Architecture Diagram
##### External Level
Different user views
##### Conceptual Level
Overall logical database structure
##### Internal Level
Physical storage and access methods
##### Data Independence
- Physical Data Independence: Changes in physical storage do not require changes to the conceptual schema.
- Logical Data Independence: Changes in the conceptual schema should not require changes to external views or application programs, where possible.
**Conclusion**
The three-schema architecture improves data abstraction, security, and data independence.
### Part 9: Important SQL Query Practice
Use the following sample table for practice.

Employees
| id | name | department | salary |
| --- | --- | --- | --- |
| 1 | Murad | CSE | 50000 |
| 2 | Rahim | CSE | 60000 |
| 3 | Karim | EEE | 45000 |
| 4 | Hasan | EEE | 55000 |
| 5 | Sakib | BBA | 40000 |
#### Q28. Write an SQL query to find the second-highest salary.
**Answer:**
SELECT MAX(salary) AS second_highest_salary
FROM Employees
WHERE salary < (
    SELECT MAX(salary)
    FROM Employees
);
##### Explanation:
1. The inner query finds the highest salary.
2. The outer query ignores salaries equal to the maximum.
3. MAX returns the highest remaining salary.
#### Q29. Write an SQL query to find the highest salary in each department.
**Answer:**
SELECT
    department,
    MAX(salary) AS highest_salary
FROM Employees
GROUP BY department;
**Explanation:** GROUP BY groups employees by department, and MAX finds the highest salary in each group.
#### Q30. Write an SQL query to find duplicate records based on email.
**Answer:**
SELECT
    email,
    COUNT(*) AS total
FROM Employees
GROUP BY email
HAVING COUNT(*) > 1;
**Explanation:** GROUP BY groups records with the same email, while HAVING filters groups containing more than one record.
#### Q31. Write an SQL query to find employees earning more than the average salary.
**Answer:**
SELECT *
FROM Employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees
);
**Explanation:** The subquery calculates the average salary, and the outer query selects employees earning more than that average.
#### Q32. What is a Subquery? Explain with an example.
**Answer:**
A Subquery is a query written inside another SQL query. It is used to provide data or conditions to the outer query.

**Example:**
SELECT *
FROM Employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees
);
##### Types
- Single-row subquery.
- Multiple-row subquery.
- Correlated subquery.
- Nested subquery.
### Part 10: Short Questions — Important for Written Exams
| No. | Question | Short Answer |
| --- | --- | --- |
| 1 | What is DBMS? | Software used to manage databases. |
| 2 | What is RDBMS? | A DBMS that organizes data into related tables. |
| 3 | What is SQL? | A language used to manage and query relational databases. |
| 4 | What is a Table? | A collection of related records arranged in rows and columns. |
| 5 | What is a Row? | A single record in a table. |
| 6 | What is a Column? | An attribute or field of a table. |
| 7 | What is a Primary Key? | A unique, non-NULL identifier for each row. |
| 8 | What is a Foreign Key? | A column or group of columns referencing a candidate key in another or the same table. |
| 9 | What is a Candidate Key? | A minimal set of attributes that uniquely identifies a row. |
| 10 | What is a Composite Key? | A key consisting of multiple columns. |
| 11 | What is Normalization? | Organizing tables to reduce redundancy and anomalies. |
| 12 | What is Denormalization? | Intentionally introducing redundancy to improve certain read workloads. |
| 13 | What is an Index? | A data structure that helps retrieve records efficiently. |
| 14 | What is a View? | A virtual table based on a query. |
| 15 | What is a Trigger? | A database program automatically executed on specified events. |
| 16 | What is a Stored Procedure? | A stored group of database statements that can be executed. |
| 17 | What is a Transaction? | A logical unit of database operations. |
| 18 | What is ACID? | Atomicity, Consistency, Isolation, Durability. |
| 19 | What is a JOIN? | An operation combining rows from related tables. |
| 20 | What is a Subquery? | A query nested inside another query. |
| 21 | What is a Deadlock? | A situation where transactions wait indefinitely for resources held by each other. |
| 22 | What is a Cursor? | A database mechanism for processing query results row by row. |
| 23 | What is Referential Integrity? | Ensuring foreign-key references remain valid. |
| 24 | What is a Schema? | The logical structure of a database. |
| 25 | What is Replication? | Maintaining copies of database data across servers. |
| 26 | What is Sharding? | Dividing data across multiple database servers. |
| 27 | What is MVCC? | Multi-Version Concurrency Control, a technique for managing concurrent reads and writes. |
| 28 | What is a Deadlock Prevention Technique? | Using locking rules, timeouts, or transaction ordering to avoid deadlocks. |
| 29 | What is a Materialized View? | A stored result of a query that can be refreshed. |
| 30 | What is a Composite Index? | An index built using multiple columns. |
### Part 11: Most Important Questions to Prepare First
> **High Priority**
| Priority | Topic |
| --- | --- |
| 1 | DBMS vs RDBMS |
| 2 | SQL vs NoSQL |
| 3 | Primary Key, Foreign Key, Candidate Key |
| 4 | Database Normalization: 1NF, 2NF, 3NF, BCNF |
| 5 | SQL Commands: DDL, DML, DQL, DCL, TCL |
| 6 | SQL JOIN Types |
| 7 | WHERE vs HAVING |
| 8 | GROUP BY and Aggregate Functions |
| 9 | Database Indexing |
| 10 | ACID Properties |
| 11 | Transaction Management |
| 12 | Concurrency Control and Isolation Levels |
| 13 | ER Diagram and Relationships |
| 14 | DELETE vs TRUNCATE vs DROP |
| 15 | Stored Procedure vs Function |
| 16 | Trigger and View |
| 17 | Database Backup and Recovery |
| 18 | Replication vs Sharding |
| 19 | Subqueries and SQL Queries |
| 20 | Three-Schema Architecture |
### Exam Preparation Strategy
For a 10-mark database question, structure your answer as follows:
1. Definition: Explain the concept clearly.
2. Purpose: Why is it needed?
3. Types or Components: Explain the important parts.
4. Diagram or Table: Add an ER diagram, architecture, or comparison table where appropriate.
5. SQL Example: Include a practical query if relevant.
6. Advantages and Applications: Explain real-world use.
7. Conclusion: Summarize the importance.
**Recommended preparation order:** Start with DBMS/RDBMS, keys, normalization, SQL joins, constraints, indexing, and ACID properties. Then practice SQL queries and study concurrency control, ER diagrams, and database architecture.

**Mobile communication GPRS, EDGE, WiMAX, CDMA**
## Mobile Communication — 10-Mark Exam Questions and Answers
These are important mobile communication topics for a Software Programmer written examination. Each answer is structured for 10 marks, using simple English, technical explanations, examples, and comparisons.
#### Q1. What is Mobile Communication? Explain its generations.
Mobile Communication is a wireless communication technology that allows people to exchange voice, text, and data using mobile devices without requiring a physical wired connection.

It uses radio waves to transmit information between mobile devices and network base stations.
##### Generations of Mobile Communication
1G — First Generation
- Analog communication.
- Mainly supported voice calls.
- Low voice quality and poor security.
2G — Second Generation
- Digital communication.
- Supports voice calls and SMS.
- Technologies: GSM and CDMA.
3G — Third Generation
- Supports mobile internet and video calls.
- Higher data speed than 2G.
- Technologies: UMTS and CDMA2000.
4G — Fourth Generation
- High-speed mobile broadband.
- Supports HD video streaming and online gaming.
- Main technology: LTE.
5G — Fifth Generation
- Very high data speed and low latency.
- Supports IoT, smart cities, and autonomous systems.
- Uses advanced radio technologies.
**Conclusion:** Mobile communication has evolved from basic analog voice calls to high-speed wireless internet and intelligent connected systems.
#### Q2. What is GPRS? Explain its features, working principles, advantages, and disadvantages.
GPRS (General Packet Radio Service) is a packet-based mobile data communication technology introduced as an enhancement to GSM (2G) networks. It is commonly known as 2.5G technology.

It allows mobile users to access internet services, send emails, and transfer data through a GSM network.
##### Working Principle of GPRS
slideshare.net
1. A mobile device sends data through a radio connection.
2. The Base Transceiver Station (BTS) receives the data.
3. The Base Station Controller (BSC) manages radio resources.
4. SGSN (Serving GPRS Support Node) manages mobility and packet delivery.
5. GGSN (Gateway GPRS Support Node) connects the GPRS network to external networks such as the internet.
6. The data reaches its destination through the internet.
##### Features
- Packet-switched data transmission.
- Always-on connectivity (subject to network availability).
- Supports internet browsing and email.
- Uses existing GSM infrastructure.
- Provides data rates theoretically up to approximately 171.2 Kbps under ideal conditions.
##### Advantages
1. Allows mobile internet access.
2. Uses network resources efficiently through packet switching.
3. Users are generally charged based on data usage rather than connection time.
4. Supports email and multimedia messaging services.
##### Disadvantages
1. Lower speed compared to modern mobile networks.
2. Performance depends on network availability and congestion.
3. Not suitable for high-quality video streaming.
4. Limited bandwidth.
**Conclusion:** GPRS was an important improvement over traditional GSM because it introduced packet-based mobile internet services.
#### Q3. What is EDGE? Explain its features, advantages, and disadvantages.
EDGE (Enhanced Data Rates for GSM Evolution) is an enhanced version of GPRS that provides higher data transmission speeds over GSM networks. It is commonly called 2.75G technology.

EDGE uses improved modulation techniques, particularly 8-PSK, to transmit more bits per radio symbol.
##### Working Principle
slideserve.com
1. A mobile device sends data through a GSM network.
2. The network uses EDGE-compatible radio equipment.
3. EDGE uses improved modulation techniques to increase data transmission rates.
4. Packet data is forwarded through the GPRS core network.
5. The data reaches the internet or another destination.
##### Features
- Enhanced version of GPRS.
- Uses GSM network infrastructure.
- Supports 8-PSK modulation in addition to GMSK.
- Theoretical maximum data rate is approximately 473.6 Kbps under specified ideal conditions.
- Supports internet browsing, email, and multimedia services.
##### Advantages
1. Higher speed than GPRS.
2. Requires less infrastructure modification than deploying a completely new network.
3. Supports improved mobile internet services.
4. Uses existing GSM spectrum and network infrastructure.
##### Disadvantages
1. Slower than 3G, 4G, and 5G.
2. Actual speed depends on signal quality and network conditions.
3. Limited bandwidth.
4. Not suitable for demanding real-time applications.
**Conclusion:** EDGE improved the performance of GPRS and served as a transition between 2G and 3G mobile technologies.
#### Q4. What is WiMAX? Explain its architecture, features, advantages, and disadvantages.
WiMAX (Worldwide Interoperability for Microwave Access) is a wireless broadband communication technology based on the IEEE 802.16 standards. It provides high-speed wireless internet access over relatively large geographical areas.

WiMAX was designed to provide broadband connectivity in locations where traditional wired broadband infrastructure may be expensive or unavailable.
##### WiMAX Architecture
tutorialspoint.com
**Main Components:**
1. Subscriber Station (SS): The device used by customers to access the WiMAX network.
2. Base Station (BS): Provides wireless connectivity to subscriber stations.
3. Access Service Network (ASN): Provides radio access and manages connectivity.
4. Connectivity Service Network (CSN): Provides internet connectivity, authentication, and IP services.
##### Features
- Based on IEEE 802.16 standards.
- Supports broadband wireless internet.
- Uses OFDM/OFDMA-based radio technologies, depending on the version.
- Supports point-to-multipoint communication.
- Provides Quality of Service (QoS).
- Can operate over several kilometres, depending on frequency, deployment, and environment.
##### Advantages
1. Provides broadband internet without wired infrastructure.
2. Covers larger areas than typical Wi-Fi access points.
3. Supports multiple users.
4. Useful for rural and remote connectivity.
5. Supports different types of data services.
##### Disadvantages
1. Performance can be affected by obstacles and interference.
2. Deployment can be expensive.
3. Requires proper base station infrastructure.
4. Has largely been overtaken by LTE and newer mobile broadband technologies in many markets.
**Conclusion:** WiMAX is an important wireless broadband technology that provides internet connectivity over wide geographical areas.
#### Q5. What is CDMA? Explain its working principle, features, advantages, and disadvantages.
CDMA (Code Division Multiple Access) is a wireless communication technology in which multiple users share the same frequency band at the same time by using unique codes to distinguish their signals.

It is based on spread-spectrum communication technology.
##### Working Principle of CDMA
dsp.stackexchange.com
1. Each user is assigned a unique code.
2. The sender combines the original data signal with its assigned code.
3. Multiple users transmit signals simultaneously over the same frequency band.
4. The receiver uses the corresponding code to identify and recover the required user's data.
5. Signals from other users are treated as interference.
##### Features
- Uses spread-spectrum technology.
- Multiple users share the same frequency band.
- Each user has a unique spreading code.
- Supports simultaneous communication.
- Provides resistance to some forms of interference.
##### Advantages
1. Supports multiple users simultaneously.
2. Provides good resistance to interference.
3. Offers better privacy than systems that rely only on frequency or time separation.
4. Supports efficient frequency reuse.
5. Can provide good capacity in cellular networks.
##### Disadvantages
1. Complex implementation.
2. Requires accurate power control.
3. Near-far problem can affect communication.
4. Network capacity is interference-limited.
5. Requires careful code management.
**Conclusion:** CDMA enables multiple users to communicate simultaneously using the same frequency band by assigning unique codes to their signals.
#### Q6. Differentiate between GPRS and EDGE.
| Feature | GPRS | EDGE |
| --- | --- | --- |
| Full form | General Packet Radio Service | Enhanced Data Rates for GSM Evolution |
| Generation | 2.5G | 2.75G |
| Technology | Packet switching | Enhanced packet data over GSM |
| Modulation | Mainly GMSK | GMSK and 8-PSK |
| Theoretical maximum speed | About 171.2 Kbps | About 473.6 Kbps |
| Performance | Slower | Faster |
| Network | GSM-based | Enhanced GSM-based |
| Purpose | Basic mobile internet | Improved mobile internet |
**Conclusion:** EDGE is an improved version of GPRS that provides higher data transmission speeds and better mobile internet performance.
#### Q7. Differentiate between CDMA and GSM.
| Feature | GSM | CDMA |
| --- | --- | --- |
| Full form | Global System for Mobile Communications | Code Division Multiple Access |
| Access method | TDMA/FDMA | CDMA |
| User separation | Time slots and frequency channels | Unique codes |
| SIM card | Traditionally uses SIM cards | Traditional systems often used device-based subscriber provisioning; SIM/UIM use varies |
| Capacity | Depends on assigned time and frequency resources | Interference-limited |
| Security | Uses authentication and encryption | Uses authentication and spread-spectrum techniques |
| Examples | GSM-based 2G networks | IS-95 and CDMA2000 |
**Conclusion:** GSM separates users through time and frequency resources, whereas CDMA separates users through unique codes.
#### Q8. Differentiate between WiMAX and Wi-Fi.
| Feature | WiMAX | Wi-Fi |
| --- | --- | --- |
| Full form | Worldwide Interoperability for Microwave Access | Wireless Fidelity |
| Standard | IEEE 802.16 | IEEE 802.11 |
| Coverage | Wide geographical area | Usually local area |
| Main purpose | Broadband wireless access | Local wireless networking |
| Infrastructure | Base stations | Wireless access points/routers |
| Range | Can cover several kilometres | Typically tens of metres indoors |
| Application | Metropolitan or rural broadband | Home, office, and campus networking |
**Conclusion:** WiMAX is designed for broadband connectivity over larger geographical areas, while Wi-Fi is mainly used for local wireless network access.
#### Q9. Explain the difference between circuit switching and packet switching.
**Circuit Switching:** A dedicated communication path is established between two devices before communication begins. The path remains reserved during the session.

**Packet Switching:** Data is divided into small packets. Each packet is transmitted through the network and reassembled at the destination.
##### Circuit Switching
##### Packet Switching
| Feature | Circuit Switching | Packet Switching |
| --- | --- | --- |
| Connection | Dedicated path | No dedicated end-to-end path required |
| Data transmission | Continuous stream | Data divided into packets |
| Resource usage | Reserved resources | Resources shared |
| Efficiency | Less efficient for bursty traffic | Generally more efficient for bursty traffic |
| Delay | Setup delay, then predictable path | Variable packet delay |
| Example | Traditional telephone networks | Internet, GPRS |
**Conclusion:** Packet switching uses network resources more efficiently for bursty data communication, which makes it suitable for internet services.
### Important Short Questions for Revision
| Question | Short answer |
| --- | --- |
| What is GPRS? | A packet-based mobile data service for GSM networks. |
| What is EDGE? | An enhanced version of GPRS that provides higher data speeds. |
| What is WiMAX? | A wireless broadband technology based on IEEE 802.16. |
| What is CDMA? | A multiple-access technique that separates users using unique codes. |
| What is GSM? | Global System for Mobile Communications. |
| What is 2.5G? | A transitional mobile generation associated with GPRS. |
| What is 2.75G? | A transitional mobile generation associated with EDGE. |
| What is OFDM? | Orthogonal Frequency Division Multiplexing. |
| What is 8-PSK? | An eight-phase modulation technique that carries 3 bits per symbol. |
| What is BTS? | Base Transceiver Station; provides radio communication with mobile devices. |
| What is BSC? | Base Station Controller; manages multiple BTSs. |
| What is SGSN? | Serving GPRS Support Node; manages packet mobility and delivery. |
| What is GGSN? | Gateway GPRS Support Node; connects GPRS networks to external packet networks. |
| What is spread spectrum? | A technique that spreads a signal over a wider frequency range. |
| What is handover? | Transfer of an active mobile connection from one cell or base station to another. |
### Most Important Topics for Exam Preparation
> **High priority**
1. GPRS — definition, architecture, working principle, advantages.
2. EDGE — features and differences from GPRS.
3. WiMAX — IEEE 802.16, architecture, applications.
4. CDMA — working principle, spread spectrum, advantages.
5. GSM vs CDMA — comparison.
6. WiMAX vs Wi-Fi — comparison.
7. Circuit switching vs packet switching.
**Exam tip:** For a 10-mark question, write the definition, draw a labelled architecture or working diagram, explain 5–6 key points, list advantages and disadvantages, and finish with a short conclusion.

**OOP question**
## Object-Oriented Programming (OOP) — 10-Mark Exam Questions and Answers
This question bank covers important OOP topics for a Software Programmer written examination. Answers use simple English, definitions, examples, code snippets, and comparison tables.
#### Q1. What is Object-Oriented Programming (OOP)? Explain its four main principles.
Object-Oriented Programming (OOP) is a programming paradigm that organizes a program using classes and objects. It combines data and methods into objects to make software more modular, reusable, secure, and easier to maintain.
##### Four Main Principles of OOP
1. Encapsulation

Encapsulation means combining data and methods into a single unit (class) and controlling access to the data.

**Example:** Using private fields and public properties in C#.
2. Inheritance

Inheritance allows one class to acquire properties and methods from another class.

**Example:** Car inherits from Vehicle.
3. Polymorphism

Polymorphism means one interface or method name can represent different behaviors.

**Example:** Method overloading and method overriding.
4. Abstraction

Abstraction means hiding implementation details and showing only essential functionality.

**Example:** An abstract class or interface.
##### Advantages of OOP
1. Code reusability through inheritance.
2. Data security through encapsulation.
3. Flexibility through polymorphism.
4. Easier maintenance and modification.
5. Better code organization and modularity.
**Conclusion:** OOP helps developers build reusable, maintainable, flexible, and scalable software.
#### Q2. What is a Class and an Object? Explain with an example.
Class
A class is a blueprint or template for creating objects. It defines the properties (data) and methods (behavior) that its objects will have.
Object
An object is an instance of a class. It has its own state and can perform actions defined by the class.
##### Example in C#
using System;

class Student
{
    public string Name;
    public int Age;

    public void Display()
    {
        Console.WriteLine(Name);
        Console.WriteLine(Age);
    }
}

class Program
{
    static void Main()
    {
        Student s1 = new Student();

        s1.Name = "Murad";
        s1.Age = 24;

        s1.Display();
    }
}
##### Explanation:
- Student is a class.
- Name and Age are properties/fields in this example (technically, fields).
- Display() is a method.
- s1 is an object of the Student class.
- new Student() creates an object.
##### Difference Between Class and Object
| Class | Object |
| --- | --- |
| Blueprint or template | Instance of a class |
| Logical definition | Runtime entity |
| Defines properties and methods | Contains actual state |
| Does not represent an individual instance | Represents an individual instance |
| Example: Student | Example: s1 |
**Conclusion:** A class defines the structure, while an object represents an actual instance of that structure.
#### Q3. What is Encapsulation? Explain with a C# example.
Encapsulation is an OOP principle that combines data and methods inside a class and restricts direct access to internal data.

It protects data from unauthorized or invalid modification.
##### Example in C#
using System;

class BankAccount
{
    private double balance;

    public void Deposit(double amount)
    {
        if (amount > 0)
        {
            balance += amount;
        }
    }

    public double GetBalance()
    {
        return balance;
    }
}

class Program
{
    static void Main()
    {
        BankAccount account = new BankAccount();

        account.Deposit(5000);

        Console.WriteLine(account.GetBalance());
    }
}
##### Explanation
1. balance is private, so it cannot be accessed directly outside the class.
2. Deposit() provides controlled access to update the balance.
3. GetBalance() allows users to read the balance.
4. Invalid deposit amounts are rejected.
##### Advantages
- Protects sensitive data.
- Prevents invalid modifications.
- Improves code maintainability.
- Provides controlled access to class members.
**Conclusion:** Encapsulation protects an object's internal data by controlling how external code accesses and modifies it.
#### Q4. What is Inheritance? Explain its types with examples.
Inheritance is an OOP feature that allows a child class (derived class) to acquire accessible members of a parent class (base class).

It promotes code reusability and reduces code duplication.
##### Example in C#
using System;

class Animal
{
    public void Eat()
    {
        Console.WriteLine("Animal is eating");
    }
}

**class Dog :** Animal
{
    public void Bark()
    {
        Console.WriteLine("Dog is barking");
    }
}

class Program
{
    static void Main()
    {
        Dog dog = new Dog();

        dog.Eat();
        dog.Bark();
    }
}
##### Types of Inheritance
learn.netlabdte.com
1. Single Inheritance: One child class inherits from one parent class.
2. Multilevel Inheritance: A class inherits from another derived class.
3. Hierarchical Inheritance: Multiple child classes inherit from one parent class.
4. Multiple Inheritance: One class inherits from multiple parent classes.
5. Hybrid Inheritance: A combination of two or more inheritance types.
Important C# note: C# supports single, multilevel, and hierarchical class inheritance. It does not support multiple inheritance through classes, but similar behavior can be achieved using multiple interfaces.
##### Advantages
- Code reusability.
- Reduced duplication.
- Easier maintenance.
- Supports method overriding and runtime polymorphism.
**Conclusion:** Inheritance allows classes to reuse and extend the functionality of existing classes.
#### Q5. What is Polymorphism? Explain its types with examples.
Polymorphism means "many forms." It allows the same method name or interface to perform different operations depending on the context or object.
##### Types of Polymorphism
1. Compile-time polymorphism (static polymorphism).
2. Runtime polymorphism (dynamic polymorphism).
1. Compile-Time Polymorphism
It is achieved through method overloading or operator overloading. The compiler determines which method to call.

##### Example: Method Overloading
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }
}
Both methods have the same name but different parameter lists.
2. Runtime Polymorphism
It is achieved through method overriding using inheritance and virtual/override methods.

##### Example: Method Overriding
using System;

class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Animal makes a sound");
    }
}

**class Dog :** Animal
{
    public override void Sound()
    {
        Console.WriteLine("Dog barks");
    }
}

class Program
{
    static void Main()
    {
        Animal animal = new Dog();

        animal.Sound();
    }
}
**Output:**
Dog barks
##### Difference Between Compile-Time and Runtime Polymorphism
| Compile-Time | Runtime |
| --- | --- |
| Resolved during compilation | Resolved during execution |
| Method overloading | Method overriding |
| Inheritance is not required for overloading | Inheritance is generally used |
| Based on method signatures | Based on actual object type |
**Conclusion:** Polymorphism improves flexibility by allowing the same interface or method name to support different behaviors.
#### Q6. What is Abstraction? Explain with an example.
Abstraction is an OOP principle that hides unnecessary implementation details and exposes only the essential features of an object.

In C#, abstraction is commonly achieved using abstract classes and interfaces.
##### Example Using Abstract Class
using System;

abstract class Shape
{
    public abstract void Draw();
}

**class Circle :** Shape
{
    public override void Draw()
    {
        Console.WriteLine("Drawing Circle");
    }
}

class Program
{
    static void Main()
    {
        Shape shape = new Circle();

        shape.Draw();
    }
}
##### Explanation
- Shape is an abstract class.
- Draw() is an abstract method without an implementation.
- Circle provides the implementation of Draw().
- We cannot directly create an object of an abstract class.
##### Advantages
1. Hides implementation complexity.
2. Improves security and maintainability.
3. Provides a common interface.
4. Reduces dependency on implementation details.
**Conclusion:** Abstraction focuses on what an object does rather than how it does it.
#### Q7. Differentiate between Abstraction and Encapsulation.
| Abstraction | Encapsulation |
| --- | --- |
| Hides implementation details | Protects internal data |
| Focuses on what an object does | Focuses on controlling access to data |
| Achieved through abstract classes and interfaces | Achieved through access modifiers and controlled members |
| Reduces complexity | Improves data protection |
| Example: Abstract Shape class | Example: Private balance field |
**Example:**
- Abstraction: A user calls Withdraw() without knowing its internal implementation.
- Encapsulation: The bank account's balance cannot be directly modified from outside the class.
**Conclusion:** Abstraction hides complexity, while encapsulation protects data and controls access.
#### Q8. Differentiate between Abstract Class and Interface in C#.
An abstract class is a class that cannot be instantiated directly and can contain abstract as well as implemented members.

An interface defines a contract that implementing classes must follow. Modern C# interfaces can also contain default implementations and other supported members.
| Feature | Abstract Class | Interface |
| --- | --- | --- |
| Declaration | abstract class | interface |
| Object creation | Cannot instantiate directly | Cannot instantiate directly |
| Methods | Abstract and implemented methods | Abstract members and supported default/static implementations |
| Fields | Can contain instance fields | Cannot contain instance fields |
| Constructors | Can have constructors | Cannot have instance constructors |
| Access modifiers | Supports different access modifiers | Abstract interface members are public by default; some other members can have access modifiers |
| Inheritance | A class can inherit only one class | A class can implement multiple interfaces |
| Purpose | Share common state and behavior | Define a contract or capability |
##### Abstract Class Example
abstract class Animal
{
    public abstract void Sound();

    public void Eat()
    {
        Console.WriteLine("Eating");
    }
}
Interface Example
interface IPayment
{
    void Pay();
}

**class BkashPayment :** IPayment
{
    public void Pay()
    {
        Console.WriteLine("Payment completed");
    }
}
**Conclusion:** Use an abstract class when related classes need shared state or implementation. Use an interface when different classes need to follow a common contract.
#### Q9. What are Constructors and Destructors? Explain their types.
Constructor
A constructor is a special class member that is automatically called when an object is created. It initializes the object.

**Example:**
class Student
{
    public string Name;

    public Student(string name)
    {
        Name = name;
    }
}
Types of Constructors in C#
1. Default Constructor: A parameterless constructor. If no instance constructor is declared, C# provides an implicit parameterless constructor.
2. Parameterized Constructor: Accepts parameters to initialize an object.
3. Copy Constructor: A user-defined constructor that initializes an object using another object of the same type.
4. Static Constructor: Initializes static members and runs automatically once per type, under runtime initialization rules.
5. Private Constructor: Restricts object creation from outside the class.
Destructor
A destructor (finalizer) is a special class member used for cleanup before an object is reclaimed by the garbage collector. Its execution time is not deterministic.
class Student
{
    public Student()
    {
        Console.WriteLine("Constructor called");
    }

    ~Student()
    {
        Console.WriteLine("Finalizer called");
    }
}
Difference Between Constructor and Destructor
| Constructor | Destructor / Finalizer |
| --- | --- |
| Initializes an object | Performs final cleanup |
| Called during object creation | Called by garbage collection |
| Can have parameters | Cannot have parameters |
| Can be overloaded | Cannot be overloaded |
| Has the class name | Has the class name preceded by ~ |
**Important:** In C#, use IDisposable and Dispose() for deterministic cleanup of resources such as files and database connections rather than relying on a finalizer.
#### Q10. What are Access Modifiers in C#? Explain their types.
Access modifiers define the accessibility of classes and their members. They control where variables, methods, and other members can be accessed.
##### Types of Access Modifiers
| Modifier | Accessibility |
| --- | --- |
| public | Accessible from anywhere permitted by the type's visibility |
| private | Accessible only within the containing type |
| protected | Accessible within the containing type and derived types |
| internal | Accessible within the same assembly |
| protected internal | Accessible within the same assembly or derived types |
| private protected | Accessible within the containing type and derived types in the same assembly |
**Example**
class Employee
{
    public string Name;

    private double salary;

    protected int Age;

    internal string Department;
}
##### Advantages:
1. Protects sensitive information.
2. Controls access to class members.
3. Supports encapsulation.
4. Improves security and maintainability.
**Conclusion:** Access modifiers help control visibility and protect the internal structure of a program.
#### Q11. What is Method Overloading and Method Overriding?
Method Overloading
Method overloading means defining multiple methods with the same name but different parameter lists in the same class or applicable inheritance scope.
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}
Method Overriding
Method overriding means redefining an inherited virtual or abstract method in a derived class.
class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Animal sound");
    }
}

**class Cat :** Animal
{
    public override void Sound()
    {
        Console.WriteLine("Meow");
    }
}
Difference
| Overloading | Overriding |
| --- | --- |
| Same method name | Same inherited method signature |
| Different parameter lists | Same compatible method signature |
| Compile-time polymorphism | Runtime polymorphism |
| Inheritance not required | Inheritance required |
| virtual/override not required | Uses virtual/override or abstract implementation |
#### Q12. What is the difference between Association, Aggregation, and Composition?
These are relationships between classes in object-oriented design.
github.com
1. Association
Association represents a general relationship between two independent classes.

**Example:** A teacher teaches students.
2. Aggregation
Aggregation is a weak "has-a" relationship. The child object can exist independently of the parent.

**Example:** A department has teachers. Teachers can exist independently of that department.
3. Composition
Composition is a strong "has-a" relationship. The contained object's lifecycle is conceptually controlled by its owner.

**Example:** A house contains rooms; in a composition model, rooms belong to that house.
Difference
| Association | Aggregation | Composition |
| --- | --- | --- |
| General relationship | Weak ownership | Strong ownership |
| Objects are independent | Child can exist independently | Child lifecycle depends on owner conceptually |
| UML plain line | Hollow diamond | Filled diamond |
| Example: Teacher–Student | Department–Teacher | House–Room |
**Conclusion:** These relationships help represent object dependencies and ownership in object-oriented system design.
#### Q13. What are the SOLID principles in OOP?
SOLID is a set of five object-oriented design principles that help developers create maintainable, flexible, and extensible software.
| Principle | Full form | Explanation |
| --- | --- | --- |
| S | Single Responsibility Principle | A class should have one reason to change. |
| O | Open/Closed Principle | Software entities should be open for extension but closed for modification. |
| L | Liskov Substitution Principle | Derived classes should be usable wherever their base class is expected without breaking correctness. |
| I | Interface Segregation Principle | Prefer small, specific interfaces over large, general-purpose interfaces. |
| D | Dependency Inversion Principle | High-level modules should depend on abstractions, not concrete implementations. |
Simple Examples
1. SRP: Separate invoice calculation and invoice printing into different classes.
2. OCP: Add a new payment method by implementing an existing payment interface instead of modifying existing payment logic.
3. LSP: A derived class should correctly preserve the behavior expected from its base class.
4. ISP: Create separate IPrintable and IScannable interfaces instead of forcing every device to implement both.
5. DIP: A service should depend on IPaymentService rather than directly depending on BkashPaymentService.
**Conclusion:** SOLID principles improve software maintainability, extensibility, testability, and code quality.
#### Q14. What is the difference between Procedural Programming and Object-Oriented Programming?
| Procedural Programming | Object-Oriented Programming |
| --- | --- |
| Focuses on functions and procedures | Focuses on classes and objects |
| Data and functions are generally separate | Data and methods are grouped into objects |
| Follows a function-oriented approach | Follows an object-oriented approach |
| Less direct support for data hiding | Supports encapsulation |
| Reusability often uses functions | Reusability uses inheritance and composition |
| Example: C | Examples: C#, Java, C++ |
**Conclusion:** Procedural programming organizes programs around functions, whereas OOP organizes programs around objects and their interactions.
#### Q15. What is the difference between this and base keywords in C#?
| this | base |
| --- | --- |
| Refers to the current object | Refers to the base-class part of the current object |
| Accesses current class members | Accesses accessible base-class members |
| Can call another constructor in the same class using this() | Can call a base-class constructor using base() |
| Used to resolve naming conflicts | Used to access or invoke base-class implementations |
**Example**
class Animal
{
    public void Eat()
    {
        Console.WriteLine("Animal eats");
    }
}

**class Dog :** Animal
{
    public void Show()
    {
        base.Eat();

        Console.WriteLine("Dog is eating");
    }
}
### Important Short Questions for Quick Revision
| Question | Short Answer |
| --- | --- |
| What is OOP? | A programming paradigm based on classes and objects. |
| What is a class? | A blueprint for creating objects. |
| What is an object? | An instance of a class. |
| What is encapsulation? | Combining data and methods while controlling access to data. |
| What is inheritance? | Acquiring accessible members from a parent class. |
| What is polymorphism? | One interface or method name supporting different behaviors. |
| What is abstraction? | Hiding implementation details and exposing essential features. |
| What is a constructor? | A special member used to initialize an object. |
| What is a destructor in C#? | A finalizer called by the garbage collector. |
| What is method overloading? | Same method name with different parameter lists. |
| What is method overriding? | Redefining an inherited virtual or abstract method. |
| What is an interface? | A contract that implementing types must follow. |
| What is an abstract class? | A class that cannot be instantiated directly. |
| What is sealed? | Prevents a class from being inherited or a method from being further overridden, depending on its use. |
| What is static? | A member that belongs to the type rather than an individual instance. |
| What is virtual? | Allows a method or property to be overridden in a derived class. |
| What is override? | Provides a new implementation of an inherited virtual or abstract member. |
| What is new keyword? | Creates an object or hides an inherited member, depending on context. |
| What is SOLID? | Five principles for better object-oriented software design. |
| What is dependency injection? | Providing an object's dependencies from outside instead of creating them directly inside it. |
### Preparation Priority
> **Must prepare**
| Priority | Topic |
| --- | --- |
| 1 | Four pillars of OOP |
| 2 | Class and Object |
| 3 | Encapsulation vs Abstraction |
| 4 | Inheritance and its types |
| 5 | Polymorphism: Overloading vs Overriding |
| 6 | Abstract Class vs Interface |
| 7 | Constructor and Destructor |
| 8 | Access Modifiers |
| 9 | Association, Aggregation, Composition |
| 10 | SOLID Principles |
**Exam strategy:** For a 10-mark OOP answer, write the definition first, explain the concept, include a suitable C# example, mention advantages or types, and finish with a short conclusion. For comparison questions, use a table.

**ARP, FTP, SNMP,RARP,Firefox, DoS vs DDoS,Firewall,Firmware**
All kinds of protocol in networking” (clean classification)
• Network: IP, ICMP, IGMP, ARP
• Transport: TCP, UDP, SCTP
• Application: HTTP/HTTPS, FTP/SFTP, SMTP/IMAP/POP3, DNS, DHCP, SNMP, NTP,
SSH/Telnet
• Routing: RIP, OSPF, BGP, EIGRP, IS-IS
• Security: TLS, IPSec, Kerberos, OpenVPN/WireGuard
 Subnet
## Data Communication & Computer Networking — 10-Mark Exam Questions and Answers
This guide covers the networking topics you listed for a Software Programmer written examination. It includes protocol classifications, ARP, RARP, FTP, SNMP, Firefox, DoS vs DDoS, Firewall, Firmware, and IP Subnetting.

The answers use simple English, technical definitions, diagrams, examples, and comparison tables.
### Part 1: Networking Protocols — Classification
#### Q1. What is a Network Protocol? Explain the different types of networking protocols.
A network protocol is a set of rules and standards that controls how devices communicate and exchange data over a computer network.

Protocols define how data is formatted, transmitted, received, addressed, and interpreted.
Classification of Networking Protocols
Networking Protocol Classification
Computer Networking Protocols
1. Network Layer

IP, ICMP, IGMP, ARP
2. Transport Layer

TCP, UDP, SCTP
3. Application Layer

HTTP, FTP, SMTP, DNS, DHCP, SNMP, SSH
4. Routing Protocols

RIP, OSPF, BGP, EIGRP, IS-IS
5. Security Protocols

TLS, IPsec, Kerberos, OpenVPN, WireGuard
1. Network Layer Protocols
These protocols handle logical addressing, packet delivery, and network-level communication.
| Protocol | Full form / Purpose |
| --- | --- |
| IP | Internet Protocol — addressing and packet delivery |
| ICMP | Internet Control Message Protocol — error reporting and diagnostics |
| IGMP | Internet Group Management Protocol — manages IPv4 multicast group membership |
| ARP | Address Resolution Protocol — resolves IPv4 addresses into MAC addresses |
2. Transport Layer Protocols
These protocols provide communication between applications running on different devices.
| Protocol | Full form / Purpose |
| --- | --- |
| TCP | Transmission Control Protocol — reliable, connection-oriented delivery |
| UDP | User Datagram Protocol — connectionless, low-overhead delivery |
| SCTP | Stream Control Transmission Protocol — reliable message-oriented transport |
3. Application Layer Protocols
These protocols provide services directly to applications.
| Protocol | Purpose |
| --- | --- |
| HTTP | Transfers web pages and web resources |
| HTTPS | Secure HTTP communication using TLS |
| FTP | Transfers files |
| SFTP | Secure file transfer over SSH |
| SMTP | Sends emails |
| IMAP | Accesses and synchronizes emails on a server |
| POP3 | Retrieves emails from a server |
| DNS | Converts domain names into IP addresses |
| DHCP | Automatically assigns IP configuration |
| SNMP | Monitors and manages network devices |
| NTP | Synchronizes device clocks |
| SSH | Secure remote login and command execution |
| Telnet | Remote terminal access without encryption |
4. Routing Protocols
Routing protocols help routers exchange information and select network paths.
| Protocol | Purpose |
| --- | --- |
| RIP | Distance-vector routing protocol |
| OSPF | Link-state routing protocol |
| BGP | Exchanges routing information between autonomous systems |
| EIGRP | Advanced distance-vector routing protocol |
| IS-IS | Link-state routing protocol |
5. Security Protocols
These protocols help protect network communication through encryption, authentication, and secure tunneling.
| Protocol | Purpose |
| --- | --- |
| TLS | Encrypts communication between applications |
| IPsec | Protects IP-layer communication |
| Kerberos | Provides ticket-based network authentication |
| OpenVPN | Provides secure VPN tunneling |
| WireGuard | Modern VPN protocol using cryptographic tunneling |
**Important note:** This is a practical classification, not a strict OSI-layer classification. ARP operates between the network and data-link layers. Routing protocols exchange routing information, while security protocols can operate at different layers. Firefox is a web browser, not a network protocol.
### Part 2: Important Networking Protocols
#### Q2. What is ARP? Explain its working principle.
ARP (Address Resolution Protocol) is a communication protocol used in IPv4 networks to find the MAC address associated with a known IP address on the local network.

A device needs the destination MAC address to send an Ethernet frame to another device on the same local network.
##### Working Principle of ARP
pirwsip.netstudio.net.pl
**Suppose:**
- Computer A IP: 192.168.1.10
- Computer B IP: 192.168.1.20
- Computer B MAC: AA:BB:CC:DD:EE:FF
**Steps:**
1. Computer A wants to communicate with Computer B.
2. Computer A checks its ARP cache for the destination MAC address.
3. If no entry exists, Computer A sends an ARP Request as a broadcast.
4. All devices on the local network receive the request.
5. Computer B recognizes its IP address and sends an ARP Reply.
6. The reply contains Computer B's MAC address.
7. Computer A stores the IP-to-MAC mapping in its ARP cache.
8. Computer A can now send Ethernet frames to Computer B.
##### ARP Request vs ARP Reply
| ARP Request | ARP Reply |
| --- | --- |
| Usually broadcast | Usually unicast |
| Asks for a MAC address | Provides the MAC address |
| Sent by the requesting device | Sent by the device owning the IP |
##### Advantages
- Allows IPv4 devices to communicate over Ethernet.
- Automatically resolves IP-to-MAC mappings.
- Reduces repeated requests through ARP caching.
##### Limitations
- ARP works within a local broadcast domain.
- ARP does not provide authentication.
- Vulnerable to ARP spoofing or poisoning attacks.
**Conclusion:** ARP connects logical IPv4 addressing with physical MAC addressing in local networks.
#### Q3. What is RARP? Differentiate between ARP and RARP.
RARP (Reverse Address Resolution Protocol) is an older protocol used by a device to discover its IPv4 address when it already knows its MAC address.

It was mainly used by diskless computers during startup.
##### Working Principle
1. A device knows its own MAC address.
2. It sends a RARP Request containing its MAC address.
3. A RARP server receives the request.
4. The server checks its configured MAC-to-IP mapping.
5. The server sends the corresponding IP address.
6. The device receives its IP address.
slideserve.com
##### Difference Between ARP and RARP
| Feature | ARP | RARP |
| --- | --- | --- |
| Full form | Address Resolution Protocol | Reverse Address Resolution Protocol |
| Purpose | Finds MAC address using IP address | Finds IP address using MAC address |
| Mapping | IP → MAC | MAC → IP |
| Request | ARP Request | RARP Request |
| Server requirement | Does not require a dedicated ARP server | Requires a RARP server |
| Current use | Still used in IPv4 networks | Obsolete; replaced by BOOTP and DHCP |
**Conclusion:** ARP resolves an IP address into a MAC address, while RARP performs the reverse operation. RARP is now obsolete.
#### Q4. What is FTP? Explain its working principle, features, advantages, and disadvantages.
FTP (File Transfer Protocol) is an application-layer protocol used to transfer files between a client and a server over a TCP/IP network.

FTP supports uploading, downloading, renaming, and deleting files, depending on server permissions.
##### Working Principle
deunitato.github.io
1. The FTP client connects to an FTP server.
2. A control connection is established, traditionally using TCP port 21.
3. The client authenticates using a username and password, if required.
4. The client sends commands such as upload or download.
5. A separate data connection transfers files.
6. The server sends the requested file or receives an uploaded file.
7. The client closes the connection when the operation finishes.
FTP Connection Modes
- Active Mode: The server initiates the data connection to the client.
- Passive Mode: The client initiates both the control and data connections.
##### Features
- File uploading and downloading.
- Remote file management.
- User authentication.
- Active and passive transfer modes.
- Supports binary and text file transfer.
##### Advantages
1. Supports large file transfers.
2. Allows remote file management.
3. Supports multiple file operations.
4. Widely supported by FTP clients and servers.
##### Disadvantages
1. Traditional FTP does not encrypt credentials or file data.
2. Can expose usernames and passwords.
3. Firewall configuration can be complicated.
4. Not recommended for transferring sensitive information over untrusted networks.
**Secure alternatives:**
- SFTP: SSH File Transfer Protocol; transfers files securely over SSH, commonly TCP port 22.
- FTPS: FTP secured using TLS.
**Conclusion:** FTP is used for transferring files over networks, but SFTP or FTPS should be preferred when secure transfer is required.
#### Q5. What is SNMP? Explain its architecture and working principle.
SNMP (Simple Network Management Protocol) is an application-layer protocol used to monitor and manage network devices such as routers, switches, servers, and printers.

It helps administrators monitor network performance, identify problems, and manage devices remotely.
SNMP Architecture
galactis.ai
##### Main Components
1. SNMP Manager: Central management system that monitors network devices.
2. SNMP Agent: Software running on a managed device that collects and provides information.
3. Managed Device: A router, switch, server, printer, or other network device.
4. MIB (Management Information Base): A structured collection of managed objects and their identifiers.
##### Working Principle
1. The SNMP manager sends a request to an SNMP agent.
2. The agent accesses the required information from the device.
3. The agent returns the requested information.
4. The manager analyzes the collected data.
5. The agent can also send an unsolicited notification (Trap or Inform) when an event occurs.
Common SNMP Operations
| Operation | Purpose |
| --- | --- |
| GET | Reads a managed value |
| GET-NEXT | Retrieves the next MIB object |
| GET-BULK | Retrieves multiple values efficiently |
| SET | Changes a managed value |
| TRAP | Sends an unsolicited notification |
| INFORM | Sends a notification that requires acknowledgement |
SNMP Versions
- SNMPv1: Original version with basic community-string authentication.
- SNMPv2c: Adds improvements such as GET-BULK; uses community strings.
- SNMPv3: Provides authentication, integrity, and optional encryption.
Common Ports
| Port | Purpose |
| --- | --- |
| UDP 161 | SNMP requests and responses |
| UDP 162 | SNMP notifications, such as traps |
##### Advantages
- Centralized network monitoring.
- Helps detect network failures.
- Monitors bandwidth and device performance.
- Supports remote device management.
**Conclusion:** SNMP makes network administration easier by allowing centralized monitoring and management of network devices.
#### Q6. What is DNS? Explain how DNS works.
DNS (Domain Name System) is a naming system that translates human-readable domain names into IP addresses.

**For example:**

www.google.com → An IP address returned by DNS.
##### Working Principle
medium.com
1. A user enters a domain name into a browser.
2. The device checks its local DNS cache.
3. If no cached result exists, it queries a DNS resolver.
4. The resolver may contact a root DNS server.
5. The root server directs it to the appropriate Top-Level Domain (TLD) server.
6. The TLD server directs it to the authoritative DNS server.
7. The authoritative server provides the DNS record.
8. The resolver returns the IP address to the client.
9. The browser connects to the destination server.
##### Common DNS Records
| Record | Purpose |
| --- | --- |
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| CNAME | Creates an alias for another domain name |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text information, often used for verification and email security |
| PTR | Supports reverse DNS lookup |
**Conclusion:** DNS makes internet usage easier by allowing users to access websites using domain names instead of remembering IP addresses.
#### Q7. What is DHCP? Explain its working process.
DHCP (Dynamic Host Configuration Protocol) automatically assigns IP configuration to devices on a network.

**It can provide:**
- IP address
- Subnet mask
- Default gateway
- DNS server address
- Lease duration
DHCP Working Process — DORA
linkedin.com
**DORA represents four steps:**
1. Discover: Client broadcasts a DHCP Discover message to find DHCP servers.
2. Offer: DHCP server offers an available IP address and configuration.
3. Request: Client requests the offered IP address.
4. Acknowledgement: Server confirms the assignment with a DHCP ACK.
Common Ports
- DHCP Server: UDP 67
- DHCP Client: UDP 68
##### Advantages
1. Automatically assigns IP addresses.
2. Reduces manual configuration.
3. Helps prevent IP address conflicts when properly configured.
4. Simplifies network administration.
**Conclusion:** DHCP automatically provides network configuration, making it easier for devices to join a network.
#### Q8. What is HTTP and HTTPS? Differentiate between them.
HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between web clients and web servers.

HTTPS (Hypertext Transfer Protocol Secure) is HTTP communication protected by TLS encryption.
##### Working Process
1. A browser sends an HTTP request to a web server.
2. The server processes the request.
3. The server returns an HTTP response.
4. The browser displays the requested content.
In HTTPS, a TLS handshake establishes secure communication before protected HTTP data is exchanged.
##### Difference Between HTTP and HTTPS
| Feature | HTTP | HTTPS |
| --- | --- | --- |
| Full form | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Security | No built-in encryption | Uses TLS |
| Encryption | No | Yes |
| Default port | 80 | 443 |
| Data protection | Data can be read in transit | Provides encryption and integrity |
| Authentication | No server authentication through HTTP itself | TLS certificates authenticate the server's identity |
**Conclusion:** HTTPS is preferred because it protects communication from eavesdropping and tampering.
### Part 3: Other Important Networking Concepts
#### Q9. What is Firefox? Explain its role in computer networking.
Mozilla Firefox is a free, open-source web browser developed by Mozilla. It allows users to access websites and web applications over the internet.

Firefox is not a network protocol. It is an application that uses networking protocols to communicate with web servers.
support.mozilla.org
##### Working Principle
1. The user enters a website address (URL).
2. Firefox uses DNS to resolve the domain name into an IP address.
3. It establishes a connection with the web server.
4. For HTTPS websites, it uses TLS to establish secure communication.
5. Firefox sends an HTTP request.
6. The web server returns an HTTP response.
7. Firefox interprets HTML, CSS, and JavaScript.
8. The requested webpage is displayed.
##### Important Technologies Used by Firefox
| Technology | Purpose |
| --- | --- |
| HTTP/HTTPS | Web communication |
| DNS | Domain name resolution |
| TCP | Reliable transport for HTTP/1.1 and HTTP/2 |
| QUIC/UDP | Transport used by HTTP/3 |
| TLS | Secure communication |
| HTML | Webpage structure |
| CSS | Webpage styling |
| JavaScript | Webpage behavior |
**Conclusion:** Firefox is a web browser that uses networking protocols such as DNS, HTTP, HTTPS, TCP, and QUIC to access internet resources.
#### Q10. What is a Firewall? Explain its types and working principles.
A Firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It helps prevent unauthorized access to computers and networks.
##### Working Principle
dev.to
1. Network traffic enters the firewall.
2. The firewall examines packets or connections.
3. It checks the configured security rules.
4. Allowed traffic is forwarded.
5. Unauthorized or suspicious traffic is blocked or rejected.
6. Security events may be logged for monitoring.
##### Types of Firewalls
1. Packet-Filtering Firewall: Checks packet information such as IP addresses, ports, and protocols.
2. Stateful Inspection Firewall: Tracks connection states and makes decisions based on connection context.
3. Proxy Firewall: Acts as an intermediary between clients and servers.
4. Next-Generation Firewall (NGFW): Provides advanced inspection, application awareness, and intrusion prevention features.
5. Host-Based Firewall: Protects an individual computer or server.
6. Network-Based Firewall: Protects an entire network.
##### Advantages
- Blocks unauthorized network access.
- Controls incoming and outgoing traffic.
- Helps protect against network attacks.
- Provides traffic monitoring and logging.
- Enforces organizational security policies.
##### Limitations
- Cannot prevent every type of cyberattack.
- Cannot fully protect against malicious activity from trusted internal users.
- Misconfigured firewall rules can create security vulnerabilities.
- Requires regular updates and monitoring.
**Conclusion:** A firewall is an essential security component that protects systems and networks by controlling network traffic.
#### Q11. Differentiate between DoS and DDoS attacks.
DoS (Denial of Service) is a cyberattack that attempts to make a service or network unavailable by overwhelming it with traffic or exhausting its resources.

DDoS (Distributed Denial of Service) is a type of DoS attack in which traffic comes from multiple distributed devices or systems.
gcore.com
##### Difference Between DoS and DDoS
| Feature | DoS | DDoS |
| --- | --- | --- |
| Full form | Denial of Service | Distributed Denial of Service |
| Attack sources | Usually one source | Multiple distributed sources |
| Traffic | Comes from a limited source | Comes from many sources |
| Detection | Often easier to identify the source | More difficult to distinguish malicious traffic |
| Mitigation | Blocking the source may help | Requires distributed traffic filtering and mitigation |
| Complexity | Comparatively simpler | More complex |
| Impact | Can disrupt a service | Can cause widespread service disruption |
Common Types
- DoS: A single source exhausts server resources or network capacity.
- DDoS: A botnet or distributed collection of devices generates malicious traffic.
- Application-layer attack: Overloads application resources.
- Volumetric attack: Consumes network bandwidth.
- Protocol attack: Exhausts network or connection-handling resources.
Prevention and Mitigation
1. Use firewalls and intrusion prevention systems.
2. Apply rate limiting.
3. Use traffic filtering.
4. Deploy load balancing and scalable infrastructure.
5. Use DDoS protection services.
6. Monitor unusual traffic patterns.
**Conclusion:** DoS attacks typically originate from a single source, whereas DDoS attacks use multiple distributed sources, making mitigation more challenging.
#### Q12. What is Firmware? Explain its features and differences from software.
Firmware is a type of software stored in non-volatile memory that provides low-level control and instructions for operating hardware devices.

It helps hardware components perform their basic functions.
Examples of Firmware
BIOS/UEFI
Router firmware
SSD firmware
Embedded firmware
##### Working Principle
1. Firmware is stored in non-volatile memory, such as flash memory.
2. When a device starts, its processor executes the firmware.
3. Firmware initializes and controls hardware components.
4. It provides basic services required for the device to operate.
5. Some firmware supports updates to fix bugs and improve security.
##### Difference Between Firmware and Software
| Firmware | Software |
| --- | --- |
| Controls or operates hardware at a low level | Performs user or application-level tasks |
| Usually stored in non-volatile memory | Stored on different storage devices |
| Closely associated with hardware | Can run on many hardware platforms |
| Examples: BIOS, router firmware | Examples: Firefox, MS Word, games |
| Updated less frequently in many devices | Updated frequently in many applications |
**Conclusion:** Firmware connects software instructions with hardware operations and is essential for the proper functioning of electronic devices.
### Part 4: IP Addressing and Subnetting
#### Q13. What is an IP Address? Explain IPv4 and IPv6.
An IP (Internet Protocol) address is a logical address assigned to a device or network interface to identify it and enable communication over an IP network.
##### Types of IP Addresses
1. IPv4 (Internet Protocol Version 4)
- Uses 32-bit addresses.
- Written in four decimal numbers separated by dots.
- Each section ranges from 0 to 255.
- Provides approximately 4.3 billion possible addresses.
**Example:**
192.168.1.10
2. IPv6 (Internet Protocol Version 6)
- Uses 128-bit addresses.
- Written in hexadecimal format.
- Uses colons to separate groups.
- Provides a vastly larger address space.
**Example:**
2001:db8:abcd:0012::1
##### IPv4 vs IPv6
| Feature | IPv4 | IPv6 |
| --- | --- | --- |
| Address size | 32 bits | 128 bits |
| Format | Decimal | Hexadecimal |
| Separator | Dot (.) | Colon (:) |
| Example | 192.168.1.1 | 2001:db8::1 |
| Address space | Approximately 4.3 billion | Extremely large |
| Configuration | Manual or DHCP | SLAAC, DHCPv6, or manual |
| Broadcast | Supported | No broadcast; uses multicast instead |
| NAT | Commonly used | Generally not required for address conservation |
**Conclusion:** IPv4 is widely used, while IPv6 provides a much larger address space and improved support for modern internet connectivity.
#### Q14. What is Subnetting? Explain its advantages and working principle.
Subnetting is the process of dividing a large IP network into smaller logical networks called subnets.

It improves network organization, address utilization, and traffic management.
Why is Subnetting Required?
1. Reduces unnecessary broadcast traffic.
2. Improves network management.
3. Separates different departments or network segments.
4. Helps use IP addresses efficiently.
5. Improves network security through segmentation.
##### Important Subnetting Terms
| Term | Explanation |
| --- | --- |
| IP Address | Logical address of a device |
| Subnet Mask | Identifies the network and host portions of an IPv4 address |
| Network Address | Identifies a subnet |
| Broadcast Address | Used to send packets to all hosts in an IPv4 subnet |
| Host Address | Address assigned to an individual device |
| CIDR | Classless Inter-Domain Routing notation, such as /24 |
| Prefix Length | Number of network bits |
**Example:** Divide a Network into Subnets
**Suppose we have:**
**IP Address:** 192.168.1.0/24
We want to divide this network into 4 equal subnets.

**Step 1:** Calculate the required subnet bits.

**Formula:**
\[
2^n \geq \text{Number of required subnets}
\]
**For 4 subnets:**
\[
2^2 = 4
\]
Therefore, we need 2 additional network bits.

**Step 2:** Calculate the new prefix.

**Original prefix:**
\[
/24
\]
**New prefix:**
\[
/24 + 2 = /26
\]
**Step 3:** Calculate the subnet mask.
/26 = 255.255.255.192
**Step 4:** Calculate the number of addresses.

**Host bits:**
\[
32-26=6
\]
**Total addresses per subnet:**
\[
2^6=64
\]
Usable host addresses per traditional IPv4 subnet:
\[
64-2=62
\]
The two reserved addresses are the network address and broadcast address.
##### Final Subnet Table
| Subnet | Network Address | Usable Host Range | Broadcast Address |
| --- | --- | --- | --- |
| 1 | 192.168.1.0/26 | .1 – .62 | .63 |
| 2 | 192.168.1.64/26 | .65 – .126 | .127 |
| 3 | 192.168.1.128/26 | .129 – .190 | .191 |
| 4 | 192.168.1.192/26 | .193 – .254 | .255 |
**Final result**
- Number of subnets: 4
- Subnet mask: 255.255.255.192
- Addresses per subnet: 64
- Usable hosts per subnet: 62
**Conclusion:** Subnetting divides a network into smaller networks, helping improve address utilization, performance, and network administration.
#### Q15. What is CIDR? Differentiate between CIDR and traditional classful addressing.
CIDR (Classless Inter-Domain Routing) is an IP addressing method that uses variable-length network prefixes instead of fixed address classes.

It allows flexible allocation of IP addresses and helps reduce IP address wastage.

**Example:**
192.168.1.0/24
Here, /24 means the first 24 bits represent the network portion.
CIDR vs Classful Addressing
| Feature | Classful Addressing | CIDR |
| --- | --- | --- |
| Address allocation | Fixed classes | Variable prefix lengths |
| Network size | Fixed default masks | Flexible subnet sizes |
| Efficiency | Can waste addresses | More efficient allocation |
| Notation | Class-based | Slash notation |
| Example | Class C: /24 | /20, /24, /26 |
##### Common CIDR Prefixes
| CIDR | Subnet Mask | Total Addresses | Usable Hosts* |
| --- | --- | --- | --- |
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |
*Usable-host figures assume conventional IPv4 subnets where network and broadcast addresses are reserved. Special cases such as /31 point-to-point links and /32 host routes differ.

**Conclusion:** CIDR provides flexible IP address allocation and reduces address wastage compared with traditional classful addressing.
#### Q16. Solve a Subnetting Problem: Divide 192.168.10.0/24 into 8 equal subnets.
**Given:**
**Network:** 192.168.10.0/24
**Required subnets:** 8
**Step 1:** Find the number of borrowed bits.
\[
2^n \geq 8
\]
\[
2^3=8
\]
Borrowed bits = 3.

**Step 2:** Find the new prefix.
\[
/24+3=/27
\]
**Step 3:** Find the subnet mask.
255.255.255.224
**Step 4:** Find the block size.
\[
256-224=32
\]
Therefore, each subnet increases by 32 in the last octet.

**Step 5:** Calculate the subnets.
| Subnet | Network Address | Usable Host Range | Broadcast |
| --- | --- | --- | --- |
| 1 | 192.168.10.0/27 | .1 – .30 | .31 |
| 2 | 192.168.10.32/27 | .33 – .62 | .63 |
| 3 | 192.168.10.64/27 | .65 – .94 | .95 |
| 4 | 192.168.10.96/27 | .97 – .126 | .127 |
| 5 | 192.168.10.128/27 | .129 – .158 | .159 |
| 6 | 192.168.10.160/27 | .161 – .190 | .191 |
| 7 | 192.168.10.192/27 | .193 – .222 | .223 |
| 8 | 192.168.10.224/27 | .225 – .254 | .255 |
**Final Answer:**
- Number of subnets: 8
- Subnet mask: 255.255.255.224
- Prefix: /27
- Total addresses per subnet: 32
- Usable hosts per subnet: 30
### Important Short Questions for Quick Revision
| Question | Short answer |
| --- | --- |
| What is ARP? | Resolves an IPv4 address into a MAC address. |
| What is RARP? | An obsolete protocol that resolves a MAC address into an IPv4 address. |
| What is FTP? | File Transfer Protocol, used for file transfer. |
| What is SFTP? | Secure File Transfer Protocol over SSH. |
| What is SNMP? | Protocol used to monitor and manage network devices. |
| What is DNS? | Translates domain names into IP addresses. |
| What is DHCP? | Automatically assigns IP configuration to devices. |
| What is HTTP? | Protocol used for web communication. |
| What is HTTPS? | HTTP secured using TLS. |
| What is SMTP? | Protocol used to send email. |
| What is IMAP? | Protocol for accessing and synchronizing emails. |
| What is POP3? | Protocol for retrieving emails. |
| What is SSH? | Secure remote access protocol. |
| What is Telnet? | Unencrypted remote terminal protocol. |
| What is NTP? | Network Time Protocol; synchronizes clocks. |
| What is ICMP? | Protocol for network error reporting and diagnostics. |
| What is IGMP? | Manages IPv4 multicast group membership. |
| What is TCP? | Reliable, connection-oriented transport protocol. |
| What is UDP? | Connectionless transport protocol. |
| What is BGP? | Routing protocol used between autonomous systems. |
| What is OSPF? | Link-state routing protocol. |
| What is a firewall? | Security system that filters network traffic. |
| What is a DoS attack? | Attack that attempts to make a service unavailable. |
| What is a DDoS attack? | DoS attack originating from multiple distributed sources. |
| What is firmware? | Low-level software that controls hardware. |
| What is Firefox? | A web browser, not a networking protocol. |
| What is subnetting? | Dividing a network into smaller logical networks. |
| What is a subnet mask? | Identifies network and host portions of an IPv4 address. |
| What is a gateway? | Device or router that connects a network to other networks. |
| What is a MAC address? | Link-layer hardware address identifying a network interface. |
### Preparation Priority for the Written Exam
> **Highest priority**
| Priority | Topic |
| --- | --- |
| 1 | OSI Model and TCP/IP Model |
| 2 | TCP vs UDP |
| 3 | ARP and RARP |
| 4 | IP Addressing: IPv4 vs IPv6 |
| 5 | Subnetting and CIDR numerical problems |
| 6 | DNS and DHCP |
| 7 | HTTP vs HTTPS |
| 8 | FTP and SFTP |
| 9 | Firewall and DoS vs DDoS |
| 10 | Routing protocols: RIP, OSPF, BGP |
| 11 | SNMP |
| 12 | SMTP, IMAP, POP3 |
| 13 | TLS, SSH, IPsec |
| 14 | Firmware and Firefox |
**Exam tip:** For protocol questions, remember four things: full form, OSI/TCP-IP layer, purpose, and default port (if applicable). For subnetting, practise calculating the prefix, subnet mask, block size, network address, usable host range, and broadcast address