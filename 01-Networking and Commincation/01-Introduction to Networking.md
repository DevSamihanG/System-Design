# Networking in System Design

## 1. Why Networking Matters

In a distributed system, components rarely work in isolation. A typical request may involve communication between:

```text
User
  ↓
Browser / Client
  ↓
API / Application Server
  ↓
Cache
  ↓
Database
  ↓
External Services
```

Networking is the layer that enables these components to communicate.

As systems grow, the network becomes increasingly important because the system's behavior is influenced not only by how fast individual components compute, but also by **how efficiently they communicate**.

### Key idea

> **At scale, communication between components can become as important as the computation performed by those components.**

---

## 2. How Networking Affects System Design

Networking directly influences several important system qualities.

### Scalability

When traffic increases, a system usually needs to distribute requests across multiple machines.

```text
                 ┌── Server 1
Users → Network ─┼── Server 2
                 └── Server 3
```

Networking enables requests to be routed across these machines, making **horizontal scaling** possible.

---

### Performance

A request does not only spend time executing code.

It may spend time:

```text
Client
  ↓
Network
  ↓
Application Server
  ↓
Network
  ↓
Database
  ↓
Network
  ↓
Application Server
  ↓
Network
  ↓
Client
```

Each communication step introduces **network latency**.

As systems become more distributed, network latency can become a significant part of overall response time.

Therefore, architects try to:

* Reduce unnecessary network communication
* Reduce the number of network hops
* Keep frequently accessed data closer to users
* Place services and data strategically

---

### Reliability and Availability

Failures are inevitable in large systems:

* Servers can fail
* Network links can fail
* Servers can become overloaded
* Entire regions can become unavailable

A resilient system needs to be able to **reroute traffic, isolate failures, and maintain communication through alternative paths**.

For example:

```text
             Load Balancer
              /        \
             ↓          ↓
        Server A     Server B
             X          ✓
          failed       healthy
```

Traffic can be redirected away from failed components.

---

### Security

Data moving between components needs to be protected.

Networking architecture therefore also influences:

* How clients access services
* Where security boundaries exist
* How traffic is inspected
* How communication is encrypted
* Which services are exposed externally

---

## 3. Networking Becomes More Important at Scale

In a small application:

```text
Client → Server → Database
```

there may be relatively few communication paths.

A large distributed system may look more like:

```text
                         ┌── Service A
                         │
Client → Entry Point ────┼── Service B
                         │
                         ├── Cache
                         │
                         ├── Database
                         │
                         └── External Service
```

With microservices, distributed databases, multi-region deployments, and cloud infrastructure, the number of communication paths increases significantly.

Therefore:

> **Understanding a distributed system requires understanding how information moves between its components.**

---

## 4. Networking Concepts Relevant to System Design

The goal is not to become a network engineer.

The goal is to understand the networking concepts that influence architectural decisions.

The important concepts we will build on are:

### 1. Addressing and Discovery

How do machines and services identify and locate each other?

Key concepts:

* IP addressing
* DNS

### 2. Client-Server Model

How do clients communicate with servers?

```text
Client → Request → Server
Client ← Response ← Server
```

This forms the foundation of most application architectures.

### 3. Proxies

Why introduce an intermediary between clients and servers?

```text
Client → Proxy → Server
```

Proxies can provide capabilities such as traffic control, routing, caching, and protection.

### 4. Load Balancing

How do we distribute traffic across multiple servers?

```text
              Load Balancer
             /      |      \
            ↓       ↓       ↓
         Server   Server   Server
```

This is important for scalability and availability.

### 5. API Gateways

How do we manage communication between clients and multiple backend services?

API gateways can provide a centralized entry point for:

* Routing
* Authentication and authorization
* Traffic management
* Security
* Service communication

### 6. CDNs

How do we reduce latency for users distributed across the world?

A CDN places content closer to users instead of requiring every request to travel to a central origin.

```text
User in India  → CDN Edge in India
User in USA    → CDN Edge in USA
User in Europe → CDN Edge in Europe
```

---

## 5. The Architectural Mindset

The important part of learning networking for system design is **not memorizing technologies**.

For every networking component, ask:

> **What problem does this solve?**

For example:

| Problem                                                          | Possible Solution |
| ---------------------------------------------------------------- | ----------------- |
| How do I find a service?                                         | DNS               |
| How do I identify a machine/interface?                           | IP addressing     |
| How do I distribute traffic across servers?                      | Load balancer     |
| How do I put an intermediary between clients and servers?        | Proxy             |
| How do I provide a centralized entry point to multiple services? | API Gateway       |
| How do I reduce latency for geographically distributed users?    | CDN               |

This problem-first approach is more important than memorizing definitions.

---

# 6. The Bigger Picture

Networking is not an isolated topic that sits beside system design.

It is one of the fundamental building blocks of system design.

A simplified large-scale architecture may eventually look like:

```text
                         Users
                           │
                           ▼
                          DNS
                           │
                           ▼
                    Load Balancer /
                    Reverse Proxy
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          Service A    Service B    Service C
              │            │            │
              └────────────┼────────────┘
                           ▼
                        Cache
                           │
                           ▼
                        Database
```

Every arrow in this architecture represents communication.

As the system grows, decisions about **how that communication happens** increasingly determine:

* Scalability
* Performance
* Reliability
* Availability
* Security

---

## 7. Core Takeaway

> **Networking in system design is about understanding how requests and data move between users, services, servers, databases, and external systems—and designing those communication paths so the system remains scalable, fast, reliable, available, and secure.**

The first building blocks are **IP addressing and DNS**, which answer two fundamental questions:

> **"Who am I communicating with?"**

and

> **"How do I find where that service is?"**
