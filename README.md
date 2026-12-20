
# TCP and UDP

## What is this project about?

In this project, I learned about TCP and UDP. They are two important protocols used for sending data over networks.

## TCP

TCP stands for Transmission Control Protocol.

It is used when reliable data transmission is important.

Some TCP features:
- It establishes a connection before sending data.
- It checks if data is received.
- It keeps data in the correct order.
- It can resend lost data.

TCP uses a Three-Way Handshake:
1. SYN
2. SYN-ACK
3. ACK

## UDP

UDP stands for User Datagram Protocol.

Unlike TCP, UDP does not establish a connection before sending data.

Some UDP features:
- It has lower overhead.
- It does not guarantee data delivery.
- It does not guarantee packet order.
- It is useful when low latency is important.

## TCP vs UDP

TCP focuses on reliable communication, while UDP focuses on simpler and faster data transmission.

Examples:
- TCP: SSH, FTP and traditional HTTPS.
- UDP: Online games, VoIP and many DNS queries.

## What I learned

I learned how TCP and UDP work, what makes them different, and why different applications use different protocols.

**Status:** Learning completed.
# cybersecurity-learning-journey
 cybersecurity learning journey, projects, research, and technical notes.

# Cybersecurity Learning Journey

Welcome to my cybersecurity learning portfolio!

I am building my knowledge in cybersecurity, computer networks, programming, and information security.

## Current Learning Topics

- Networking Fundamentals
- DNS and DNS Security
- TCP and UDP
- IP Addresses and Ports
- Cybersecurity Fundamentals

## Future Goals

- Learn Python programming
- Develop Linux skills
- Complete practical cybersecurity projects
- Participate in cybersecurity competitions
- Build a strong technical portfolio

## Projects

Projects and research will be added as I progress.

---

*Learning, practicing, and improving every day.*
DNS Resolution Process

DNS resolution translates a domain name into an IP address.

The main components are:

- Recursive Resolver: Handles DNS queries and returns the result.
- Root Server: Directs the resolver to the appropriate TLD server.
- TLD Server: Provides information about the domain's authoritative name server.
- Authoritative Name Server: Provides the official DNS records for the domain.

DNS Records

- A — IPv4 address
- AAAA — IPv6 address
- CNAME — Domain alias
- MX — Mail server
- TXT — Text information
- NS — Authoritative name servers

DNS Security

- DNS Spoofing
- DNS Cache Poisoning
- DNSSEC
Project 01 – DNS Fundamentals & Security
Status: In Progress
Main topic: DNS Resolution
Learned: DNS Components, DNS Records, DNS Security
Practical tools: nslookup
 Network Ports

What is a port?

A port is a number used to identify a specific service or application on a device. An IP address identifies the device, while a port helps direct communication to the correct service.

For example, when we visit a website, our browser connects to a server using a specific port.

Port number ranges

Port numbers range from 0 to 65535.

0-1023 are Well-Known Ports.

1024-49151 are Registered Ports.

49152-65535 are Dynamic or Private Ports.

Common ports

Port 21 - FTP - File Transfer

Port 22 - SSH - Secure Remote Access

Port 23 - Telnet - Remote Access

Port 25 - SMTP - Sending Emails

Port 53 - DNS - Domain Name Resolution

Port 80 - HTTP - Web Communication

Port 110 - POP3 - Email Retrieval

Port 143 - IMAP - Email Management

Port 443 - HTTPS - Secure Web Communication

Port 3306 - MySQL - Database Communication

Port states

Open means a service is listening on the port and can accept connections.

Closed means no service is listening on the port.

Filtered means a firewall or network filter prevents us from determining the port state.

Port scanning

Port scanning is the process of checking ports on a system to identify their states and discover available services.

Nmap (Network Mapper) is a tool used for network discovery and port scanning.

Important terms

Port Number: A number used to identify a communication endpoint.

Service: A program that provides a specific function.

Listening: Waiting for incoming connections.

Firewall: A security system that controls network traffic.

Network Traffic: Data moving across a network.

What I learned

An IP address identifies a device, while a port helps identify a specific service on that device. Understanding ports is important for network analysis and cybersecurity.
Lesson 48 – Firewalls

A firewall is a security system that monitors and controls incoming and outgoing network traffic. It follows predefined rules to decide which connections are allowed and which should be blocked.

A firewall can check IP addresses, ports and protocols. Its main purpose is to prevent unauthorized access to a network or device.

There are different types of firewalls. Packet filtering checks individual packets. Stateful inspection tracks active connections. Application-level firewalls inspect traffic at the application layer.

Inbound traffic means data coming into a network. Outbound traffic means data leaving a network.

A firewall is different from antivirus software. A firewall controls network traffic, while antivirus software detects and helps remove malicious software.

Important terms: Firewall, Network Traffic, Rule, Packet Filtering, Stateful Inspection, Inbound Traffic, Outbound Traffic, Unauthorized Access.

Lesson – IDS and IPS

IDS stands for Intrusion Detection System. It monitors network traffic or system activity to detect suspicious behavior. When it finds something unusual, it sends an alert to the security team.

IPS stands for Intrusion Prevention System. It also monitors suspicious activity, but it can take action to stop or block potential threats.

There are two common detection methods.

Signature-based detection looks for known patterns of attacks. It is useful for identifying threats that have already been discovered.

Anomaly-based detection looks for unusual behavior compared to normal activity. For example, if a device suddenly starts sending an unusually large amount of network traffic, the system may detect it as suspicious.

The main difference is that IDS detects and alerts, while IPS can detect and prevent threats.

Important terms: Intrusion, Detection, Prevention, Alert, Signature, Anomaly, False Positive.
VPN (Virtual Private Network)

What is VPN?

VPN stands for Virtual Private Network. It creates an encrypted connection between a user's device and a VPN server.

It helps protect internet traffic and adds an extra layer of privacy.

How does it work?

When a VPN is enabled, internet traffic passes through a VPN server.

The connection is encrypted, making it harder for unauthorized people on the network to read the transmitted data.

Main Purposes

- Protecting data on public Wi-Fi.
- Adding privacy to internet connections.
- Masking the user's IP address from some online services.
- Providing secure remote access to private networks.

Types of VPN

1. Remote Access VPN

Allows individual users to securely connect to a private network from another location.

2. Site-to-Site VPN

Connects two or more networks securely, often used by organizations with multiple offices.

Important Terminology

- Encryption: Converting readable data into an unreadable format.
- VPN Server: A server that handles VPN connections.
- VPN Tunnel: An encrypted connection between endpoints.
- ISP: Internet Service Provider.
- IP Address: An address used to identify a device on a network.
- Remote Access: Connecting to a network from a different location.

Limitations

VPN does not provide complete protection against cyber threats.

It does not automatically prevent:

- Phishing attacks.
- Malware infections.
- Weak password attacks.

Key Takeaway

VPN improves connection privacy and protects data through encryption, but it is only one part of cybersecurity.
Lesson 51 — Cryptography

What is Cryptography?

Cryptography is the science of protecting information through encryption and other security techniques.

Its main goals are confidentiality, integrity and authenticity.

Main Concepts

- Plaintext: Original readable data.
- Ciphertext: Encrypted data.
- Encryption: Converting readable data into encrypted form.
- Decryption: Returning encrypted data to its original readable form.
- Key: A value used in encryption or decryption.
- Cipher: An algorithm used for encryption and decryption.
- Hashing: Converting data into a fixed-length hash value.

Types of Cryptography

1. Symmetric Encryption

Uses the same secret key for encryption and decryption.

2. Asymmetric Encryption

Uses two different keys:

- Public Key
- Private Key

The public key can be shared, while the private key must remain secret.

3. Hashing

Produces a hash value from input data.

- The same input produces the same hash with the same algorithm.
- A small change in input can produce a different hash.
- Hashing is designed to be one-way.

Applications

- HTTPS
- Password Storage
- Digital Signatures
- Secure Messaging
- Data Protection

Key Takeaway

Cryptography protects information and helps maintain data security.

Encryption protects data through encoding, decryption restores it, and hashing creates a fixed-length representation of data.
Proxy Server

What is a Proxy Server?

A Proxy Server is an intermediary server between a user and the internet. It receives requests from users and forwards them to destination servers.

How Does It Work?

User → Proxy Server → Website

The response travels back through the proxy server to the user.

Main Functions

- IP Masking: Can hide the user's real IP address from the destination website.
- Filtering: Controls access to specific websites.
- Caching: Stores frequently accessed data to improve loading speed.
- Monitoring: Helps organizations monitor network traffic.

Types of Proxy Servers

1. Forward Proxy

Acts on behalf of clients and forwards their requests to the internet.

2. Reverse Proxy

Receives incoming requests and forwards them to the appropriate backend servers.

Proxy vs VPN

- Proxy acts as an intermediary.
- VPN creates an encrypted connection.
- A proxy does not necessarily encrypt traffic.
- VPN usually protects network traffic across the device.

Important Security Note

Not all proxy servers are trustworthy. An untrusted proxy may monitor user traffic or expose sensitive information.

Key Terms

- Proxy Server
- Forward Proxy
- Reverse Proxy
- IP Masking
- Caching
- Filtering
- Monitoring

Conclusion

Proxy servers help manage internet traffic, improve performance and control access to online resources. They are commonly used in networking and cybersecurity.