# Networking Basics

## 1. What is a computer network?
A computer network is a group of connected devices that communicate and share data or resources using agreed protocols.

## 2. OSI model — seven layers

| Layer | Name | Main function | Examples |
|---:|---|---|---|
| 7 | Application | Network services used by applications. | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encoding and encryption functions. | Data formats, encryption concepts |
| 5 | Session | Establishes, manages and ends communication sessions. | Session management |
| 4 | Transport | End-to-end delivery, ports, reliability and flow control. | TCP, UDP |
| 3 | Network | Logical addressing and routing between networks. | IP, routers |
| 2 | Data Link | Local network framing and MAC addressing. | Ethernet, switches |
| 1 | Physical | Transmits raw bits over a physical medium. | Cables, radio signals |

Mnemonic from Layer 7 to Layer 1: **All People Seem To Need Data Processing.**

## 3. TCP/IP protocol suite
The TCP/IP model describes the protocols used for communication over the internet.

| TCP/IP layer | Role | Examples |
|---|---|---|
| Application | Application-level network services. | HTTP, HTTPS, DNS, SSH |
| Transport | Process-to-process communication. | TCP, UDP |
| Internet | Addressing and routing packets. | IPv4, IPv6, ICMP |
| Network Access / Link | Local delivery over the connected medium. | Ethernet, Wi-Fi |

### TCP and UDP
- **TCP:** Connection-oriented; provides ordered, reliable delivery through acknowledgements and retransmission.
- **UDP:** Connectionless; lower overhead, without TCP-style delivery guarantees.

## 4. DNS
Domain Name System (DNS) translates domain names, such as `example.com`, into IP addresses and can provide other records.

Common record types:
- `A`: name to IPv4 address.
- `AAAA`: name to IPv6 address.
- `CNAME`: alias to another name.
- `MX`: mail server information.
- `NS`: authoritative name servers.
- `TXT`: text data, often used for domain verification and email security policies.

## 5. HTTP and HTTPS
- **HTTP:** A protocol used for communication between web clients and servers.
- **HTTPS:** HTTP protected by TLS, providing encryption in transit and server authentication (when certificate validation succeeds).

Common HTTP methods:
- `GET`: request a resource.
- `POST`: submit data for processing.
- `PUT`: create or replace a resource at a specified URI.
- `DELETE`: request deletion of a resource.

Common status-code groups:
- `2xx`: success.
- `3xx`: redirection.
- `4xx`: client-side error.
- `5xx`: server-side error.

## 6. IP addressing
An IP address identifies an interface on an IP network.

- IPv4 uses 32 bits, commonly written as four decimal octets, e.g. `192.168.1.10`.
- IPv6 uses 128 bits and is written in hexadecimal groups, e.g. `2001:db8::10`.
- A subnet mask or CIDR prefix identifies the network portion of an address.

Private IPv4 ranges:
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

Loopback IPv4: `127.0.0.0/8` (commonly `127.0.0.1`).

## 7. Subnetting
Subnetting divides a larger IP network into smaller logical networks.

Example: `192.168.1.0/24`
- `/24` means 24 bits are used for the network prefix.
- The subnet mask is `255.255.255.0`.
- In a conventional IPv4 subnet, `.0` is the network address and `.255` is the broadcast address.

A `/25` prefix creates two smaller subnets from a `/24` block.

## 8. NAT
Network Address Translation (NAT) modifies IP address information as packets pass through a router or gateway. A common home-network use is allowing multiple private-address devices to share a public IPv4 address (often using port translation).

## 9. Useful Linux network commands
```bash
ip addr
ip route
ping -c 4 127.0.0.1
ss -tuln
traceroute example.com
```

Only run connectivity tests against destinations you are permitted to test.
