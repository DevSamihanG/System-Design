# IP Addressing in System Design

## 1. What is an IP Address?

An **IP (Internet Protocol) address** is a logical network address used to identify and reach a network interface.

When two systems communicate, the network needs to know:

> **Where should this data go?**

IP addressing provides the addressing mechanism that allows packets to be routed toward their destination.

For example:

```text
Laptop A
192.168.1.10
     │
     │  Data → 192.168.1.20
     ▼
Laptop B
192.168.1.20
```

The destination IP tells the networking infrastructure where the packet is intended to go.

### IP address ≠ permanent device identity

It is useful to think of an IP address as an **address assigned to a device's network interface on a particular network**, rather than a permanent identity of the physical device.

For example:

```text
Laptop
   │
   ├── Wi-Fi → 192.168.1.10
   │
   └── Ethernet → potentially another IP
```

If the laptop disconnects from one network and joins another, it may receive a different IP address.

### Simple analogy

Think of an IP address like a **seat assigned to you in a theater**.

```text
You enter the theater
       ↓
You are assigned Seat A10
       ↓
People can find you at A10
       ↓
You leave
       ↓
Someone else can eventually use A10
```

Similarly, a device joins a network and may be assigned an IP address for communication on that network.

The important difference is that an IP address is a **network address**, not an identification of the physical person or machine itself.

---

## 2. IPv4

**IPv4 (Internet Protocol version 4)** uses **32-bit addresses**.

This provides:

```text
2^32 ≈ 4.3 billion
```

possible IPv4 addresses.

An IPv4 address is commonly written as:

```text
192.168.1.10
```

The four decimal sections represent four groups of 8 bits:

```text
8 bits + 8 bits + 8 bits + 8 bits
             = 32 bits
```

### Is IPv4 an addressing system?

Almost.

The precise way to think about it is:

> **IPv4 is a network protocol that defines, among other things, a 32-bit addressing system.**

So saying:

> "IPv4 is an addressing system"

is useful as a simplified mental model, but technically IPv4 is **the protocol**, while the IPv4 address is the actual address.

---

## 3. IPv4 in a Home Network

IPv4 is not only used when communicating across the public Internet.

It is also used inside local networks.

For example, suppose two laptops are connected to the same home Wi-Fi:

```text
             Wi-Fi Router
             192.168.1.1
              /       \
             /         \
            ▼           ▼
      Laptop A       Laptop B
     192.168.1.10   192.168.1.20
```

Laptop A can send information to Laptop B using Laptop B's IPv4 address:

```text
Destination IP = 192.168.1.20
```

Because both devices are on the same local network, the communication can remain within the home network instead of traveling across the public Internet.

This is an important distinction:

> **Using IP does not automatically mean communicating over the public Internet.**

IP addressing is used both for **local/private networks** and for communication across larger networks.

---

## 4. How Devices Get IP Addresses

A device does not necessarily permanently own an IP address.

A home network might currently look like:

```text
Router       → 192.168.1.1
Laptop A     → 192.168.1.10
Laptop B     → 192.168.1.11
Phone        → 192.168.1.12
Smart TV     → 192.168.1.13
```

If Laptop A disconnects, its old address may eventually be assigned to another device.

This is why it is better to think:

> **"My laptop currently has this IP on this network."**

rather than:

> **"This is my laptop's permanent IP."**

The mechanism commonly responsible for automatically assigning addresses on local networks is **DHCP**, which can be covered separately.

---

## 5. IPv4 Address Exhaustion

The original Internet was designed for a much smaller number of connected systems.

With only 32 bits available, IPv4 provides approximately 4.3 billion addresses.

As the number of:

* Computers
* Smartphones
* Servers
* Cloud resources
* IoT devices
* Connected services

grew dramatically, the limited IPv4 address space became a scalability problem.

This led to techniques such as **NAT (Network Address Translation)**, which allow many private devices to share a smaller number of public IPv4 addresses.

```text
                    Internet
                       │
                  Public IP
                       │
                      NAT
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
      Laptop        Phone         Server
      Private       Private       Private
        IP            IP            IP
```

NAT helped extend the usable lifetime of IPv4, but introduced additional networking complexity and made direct end-to-end connectivity more difficult.

---

## 6. IPv6

**IPv6 (Internet Protocol version 6)** uses **128-bit addresses**.

This provides:

```text
2^128
```

possible addresses — an enormously larger address space than IPv4.

IPv6 was created primarily because the Internet was running into the fundamental scalability limits of IPv4 addressing.

The important architectural idea is:

> **IPv6 makes address scarcity far less of a concern.**

Instead of heavily relying on address-sharing techniques, modern architectures can potentially provide globally unique addresses to vastly larger numbers of devices and services.

---

## 7. IPv4 vs IPv6

|                | IPv4              | IPv6                |
| -------------- | ----------------- | ------------------- |
| Address size   | 32 bits           | 128 bits            |
| Address space  | ~4.3 billion      | ~3.4 × 10³⁸         |
| Main challenge | Address scarcity  | Vast address space  |
| NAT            | Commonly used     | Much less necessary |
| Adoption       | Still widely used | Increasing          |

IPv6 is not simply a new format for writing addresses.

It represents a redesign intended to remove the address-space limitation that became visible as the Internet grew from millions to billions of connected systems.

However, IPv4 remains widely deployed.

Why?

Because replacing foundational networking infrastructure is not simply a technical decision.

Organizations must consider:

* Existing infrastructure
* Compatibility
* Migration cost
* Operational risk
* Support from existing systems

### Architectural lesson

> **A technically better technology does not automatically replace an established technology. Migration cost and compatibility matter.**

---

## 8. Public vs Private IP Addresses

Not every machine in a production system should be reachable from the Internet.

This creates an important distinction between **public and private IP addresses**.

## Public IP

A public IP is used for Internet-facing communication.

For example:

```text
Internet
   │
   ▼
Public IP
   │
   ▼
Load Balancer
```

Public infrastructure may include:

* Load balancers
* Reverse proxies
* API gateways
* Public-facing services

---

## Private IP

Private IPs are used within private networks.

For example:

```text
Private Network
│
├── Application Server
├── Database
├── Cache
├── Message Broker
└── Internal Services
```

These systems can communicate internally without being directly exposed to the public Internet.

### Simple mental model

Think of a large company building:

```text
              Company Building
                    │
          ┌─────────┴─────────┐
          │                   │
       Reception          Internal Offices
          │                   │
      Public Access        Private Access
```

The reception is exposed to visitors.

The internal offices are not.

Similarly:

```text
Internet
   │
   ▼
Public Endpoint
   │
   ▼
Private Infrastructure
```

Only selected components need to be publicly reachable.

---

## 9. Why Private IPs Matter

Private IPs solve two major architectural problems.

### 1. Address conservation

An organization may have thousands or millions of internal systems.

They do not all need globally unique public IPv4 addresses.

Private IP ranges can be reused across separate private networks.

This reduces consumption of scarce public IPv4 addresses.

### 2. Isolation

Most infrastructure should not be directly accessible from the Internet.

For example:

```text
Internet
   │
   ▼
Public Load Balancer
   │
   ▼
Private Application Servers
   │
   ▼
Private Database
```

A user can reach the application through the public entry point, while the database remains hidden inside the private network.

This reduces the system's attack surface.

### Architectural takeaway

> **Public IPs provide reachability; private IPs provide internal addressing and isolation.**

---

## 10. IP Addressing in Distributed Systems

At small scale, IP addressing may look simple:

```text
Server A → Server B
```

At large scale, it becomes part of the architecture.

Consider a distributed application:

```text
                         Users
                           │
                           ▼
                    Public Endpoint
                           │
                           ▼
                    Load Balancer
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          Service A    Service B    Service C
              │            │            │
              └────────────┼────────────┘
                           ▼
                    Private Database
```

The user may only interact with the public endpoint, while the majority of communication happens over private networks.

A single request may traverse many services:

```text
User
 ↓
Load Balancer
 ↓
Service A
 ↓
Service B
 ↓
Cache
 ↓
Database
```

Each communication path depends on networking.

---

## 11. IP Addressing and Security

Network boundaries are an important part of security architecture.

Architects must decide:

> **Which systems should be publicly reachable, and which should remain private?**

This leads to concepts such as:

* Firewalls
* Network segmentation
* VPNs
* Private networks
* Zero-trust networking
* Access control

A common architecture is:

```text
Internet
   │
   ▼
Public Layer
   │
   ▼
Private Application Layer
   │
   ▼
Private Data Layer
```

The database should generally not be directly exposed to arbitrary Internet traffic.

---

## 12. Dynamic Infrastructure

Modern systems are dynamic.

Servers, containers, and services are constantly:

* Created
* Destroyed
* Replaced
* Scaled
* Moved

Therefore, architectures should not assume that a particular server will permanently have a particular IP address.

Instead, systems use higher-level mechanisms such as:

* DNS
* Service discovery
* Load balancers
* Orchestration platforms

to locate changing infrastructure.

This becomes especially important with microservices, where a request may travel through many internal services.

---

## 13. The System Design Perspective

At first, an IP address looks like a simple networking detail.

At system-design scale, addressing affects:

### Scalability

How many devices and services can be addressed?

### Routing

Where should traffic go?

### Security

Which systems should be publicly reachable?

### Availability

Can traffic be redirected to healthy infrastructure?

### Multi-region architecture

How are systems organized across different geographical locations?

### Service-to-service communication

How do internal services find and communicate with each other?

Therefore:

> **IP addressing is a foundational constraint and building block of distributed-system architecture.**

---

## 14. Key Mental Models

### IP address

> **A logical network address used to reach a network interface.**

### IPv4

> **A protocol that uses 32-bit addressing.**

### IPv6

> **A protocol that uses 128-bit addressing and provides a vastly larger address space.**

### Public IP

> **An address used for Internet-facing communication.**

### Private IP

> **An address used within a private network for internal communication and isolation.**

### NAT

> **A mechanism that translates between private and public addressing, allowing many private systems to share public IPv4 addresses.**

---

## 15. Final Takeaway

The most important thing to remember is not the numbers `32` and `128`.

The bigger picture is:

```text
Applications
     ↓
Services
     ↓
Networks
     ↓
IP Addressing
```

Applications depend on services.

Services depend on networks.

Networks depend on addressing.

Therefore:

> **IP addressing is one of the foundational layers on which distributed systems are built.**

As systems grow, decisions about addressing and network boundaries directly influence **scalability, security, availability, routing, and service communication**.

The next natural question is:

> **Humans use names such as `amazon.com`, not IP addresses. How does a system translate that name into the correct IP address?**

That is the problem solved by **DNS (Domain Name System)**.
