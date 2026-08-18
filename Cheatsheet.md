# System Design Cheat Sheet

> **Goal:** Quick revision. Each concept = **what it is + why it matters + simple example**.

---

## 1. Networking

**What:** The communication layer that allows different components of a distributed system to communicate.

**Example:** Browser → API Server → Database.

**Think:** *How does information move between components?*

---

## 2. IP Address

**What:** A network address used to identify/reach a device or network interface.

**Example:** `142.250.195.14`

**Think:** *Where is the destination?*

---

## 3. IPv4

**What:** A 32-bit IP addressing system providing roughly **4.3 billion** possible addresses.

**Example:** `192.168.1.10`

**Think:** *The traditional IP addressing system.*

---

## 4. IPv6

**What:** A 128-bit IP addressing system created primarily to solve IPv4 address exhaustion.

**Example:** `2001:db8::1`

**Think:** *Much larger address space → designed for massive scale.*

---

## 5. Public IP

**What:** An IP address reachable across the public internet.

**Example:**

```text
User → Public IP → Web Server
```

**Think:** *Internet-facing address.*

---

## 6. Private IP

**What:** An IP address used inside a private network and generally not directly reachable from the public internet.

**Example:**

```text
App Server → 10.0.1.15 → Database
```

**Think:** *Internal communication + isolation.*

---

## 7. NAT

**What:** Translates private IP addresses into public IP addresses, allowing many devices to share public addresses.

**Example:**

```text
Laptop 192.168.1.10 ──┐
Phone  192.168.1.11 ──┼→ Router/NAT → Public IP
Server 192.168.1.12 ──┘
```

**Think:** *Many private devices → fewer public IPs.*

---

## DNS

## 8. DNS

**What:** Translates human-readable domain names into IP addresses.

**Example:**

```text
www.amazon.com → IP address
```

**Think:** *Names → addresses.*

---

## 9. DNS Hierarchy

**What:** DNS is a distributed hierarchy where different layers delegate responsibility rather than one server knowing everything.

**Example:**

```text
Recursive Resolver
       ↓
Root
       ↓
.com TLD
       ↓
Amazon Authoritative DNS
       ↓
IP address
```

**Think:** *Distributed directory with delegation.*

---

## 10. Recursive DNS Resolver

**What:** A DNS server that searches the DNS hierarchy **on behalf of the client**.

**Example:**

```text
Laptop → Recursive Resolver → Root → TLD → Authoritative
```

**Think:** *DNS specialist working for you.*

---

## 11. Root DNS Server

**What:** The top level of the DNS hierarchy; directs the resolver toward the appropriate TLD server.

**Example:**

```text
Root → ".com" TLD
```

**Think:** *"I don't know Amazon, but ask the `.com` people."*

---

## 12. TLD Server

**What:** Handles a top-level domain such as `.com`, `.org`, `.in`, etc., and directs the resolver toward the domain's authoritative DNS server.

**Example:**

```text
.com TLD → Amazon's authoritative DNS
```

**Think:** *"Ask the DNS servers responsible for this domain."*

---

## 13. Authoritative DNS Server

**What:** The **source of truth** for a domain's DNS records.

**Example:**

```text
amazon.com → IP / other DNS records
```

**Think:** *"I know the actual answer."*

---

## 14. DNS Cache

**What:** Stores previously resolved DNS answers so the entire hierarchy doesn't need to be traversed every time.

**Example:**

```text
Browser Cache
      ↓ miss
OS Cache
      ↓ miss
Recursive Resolver Cache
      ↓ miss
DNS Hierarchy
```

**Think:** *Avoid repeating expensive lookups.*

---

## 15. DNS TTL

**What:** Determines how long a DNS response can remain cached.

**Example:**

```text
TTL = 300 seconds
→ Cache the answer for 5 minutes
```

**Think:** *Freshness vs performance.*

---

## 16. Complete DNS Flow

**What:** The typical DNS resolution path when the answer isn't cached.

**Example:**

```text
User enters:
https://www.amazon.com

Browser
   ↓
OS
   ↓
Recursive Resolver
   ↓
Root
   ↓
.com TLD
   ↓
Amazon Authoritative DNS
   ↓
IP address
   ↓
Browser connects to IP
```

**Think:** *Browser → Resolver → Root → TLD → Authoritative → IP.*

> **Important:** DNS does **not** necessarily happen for every request. Caches can eliminate the lookup.

---

## Client-Server

## 17. Client-Server Model

**What:** A client requests a service/resource and a server processes the request and returns a response.

**Example:**

```text
Browser → Web Server → Response
```

**Think:** *Requester vs provider.*

---

## 18. Client

**What:** The component initiating the request.

**Example:** Browser, mobile application, another service.

**Think:** *"I need something."*

---

## 19. Server

**What:** The component that receives requests, performs processing/business logic, and returns results.

**Example:** Application server processing an Amazon order.

**Think:** *"I'll process your request."*

---

## 20. Request-Response

**What:** The client sends a request and the server sends back a response.

**Example:**

```text
GET /products/123
        ↓
     Server
        ↓
200 OK + Product
```

**Think:** *Ask → process → answer.*

---

## 21. HTTP

**What:** A common application-layer protocol used for communication between clients and servers on the web.

**Example:**

```text
GET /orders
POST /orders
```

**Think:** *Language used for web request/response communication.*

---

## 22. HTTP Request

**What:** Message sent by the client asking the server to perform an operation or return information.

**Example:**

```text
GET /products
```

**Think:** *Client → Server.*

---

## 23. HTTP Response

**What:** Message returned by the server containing the result of the request.

**Example:**

```text
200 OK
{
   "product": "Laptop"
}
```

**Think:** *Server → Client.*

---

## 24. Synchronous Communication

**What:** The requester waits for the response before continuing.

**Example:**

```text
Client → Payment API
       ← Payment result
```

**Think:** *Ask and wait.*

---

## 25. Asynchronous Communication

**What:** The requester doesn't need to wait for the operation to finish.

**Example:**

```text
Order Service → Message Queue
                    ↓
              Email Service
```

**Think:** *Send and continue.*

---

## 26. Persistent Connection / WebSocket

**What:** Keeps a communication channel open so both sides can exchange data continuously.

**Example:**

```text
Chat App ←→ Server
```

**Think:** *Continuous two-way communication.*

---

## Stateless vs Stateful

## 27. Stateless Server

**What:** The server doesn't depend on information stored locally from previous requests.

**Example:**

```text
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
```

Any server can handle the request.

**Think:** *Every request can stand alone.*

---

## 28. Stateful Server

**What:** The server maintains information/context between requests or during an ongoing interaction.

**Example:**

```text
Client
  ↓
Server A
  ↓
Session/state maintained
```

**Think:** *The server remembers.*

---

## 29. Why Stateless Servers Scale Easily

**What:** Because any server can handle any request, adding/removing servers is easier.

**Example:**

```text
Users
  ↓
Load Balancer
 ├── Server A
 ├── Server B
 └── Server C
```

**Think:** *No dependency on a particular server.*

---

## Proxies

## 30. Proxy

**What:** An intermediary between a client and server that can inspect, modify, route, cache, or secure traffic.

**Example:**

```text
Client → Proxy → Server
```

**Think:** *Smart intermediary.*

---

## 31. Forward Proxy

**What:** A proxy that represents the **client** and manages outbound traffic.

**Example:**

```text
Employee → Corporate Proxy → Internet
```

**Think:** *Controls the client's journey OUT.*

**Technologies:** Squid, Zscaler.

---

## 32. Reverse Proxy

**What:** A proxy that represents the **server/backend** and manages incoming traffic.

**Example:**

```text
Internet
   ↓
Reverse Proxy
   ↓
Backend Servers
```

**Think:** *Controls the user's journey IN.*

**Technologies:** NGINX, HAProxy, Envoy.

---

## 33. Forward vs Reverse Proxy

|              | Forward Proxy            | Reverse Proxy          |
| ------------ | ------------------------ | ---------------------- |
| Represents   | **Client**               | **Server**             |
| Direction    | Client → Internet        | Internet → Backend     |
| Main purpose | Control outbound traffic | Manage inbound traffic |
| Hides        | Client                   | Backend infrastructure |
| Examples     | Squid, Zscaler           | NGINX, HAProxy, Envoy  |

### Memory trick

> **Forward = client goes OUT.**

> **Reverse = users come IN.**

---

## 34. Reverse Proxy as an Abstraction Layer

**What:** Hides the actual backend infrastructure from clients.

**Example:**

```text
              ┌→ Server A
User → NGINX ─┼→ Server B
              └→ Server C
```

The user only knows:

```text
www.example.com
```

**Think:** *One public entry point, many hidden backend servers.*

---

## 35. Cross-Cutting Concerns

**What:** Functionality that applies across many services rather than being specific to business logic.

**Examples:**

```text
Security
TLS
Caching
Routing
Load balancing
Traffic filtering
```

A reverse proxy can centralize many of these.

**Think:** *Keep infrastructure concerns outside business logic.*

---

## 36. Reverse Proxy vs Load Balancer

**Reverse Proxy:** Intermediary in front of backend servers.

**Load Balancer:** Distributes traffic across backend servers.

**Relationship:**

```text
Reverse Proxy
     ↓
Can perform
     ↓
Load Balancing
```

**Think:** *Load balancing can be a capability of a reverse proxy.*

---

## The Entire Mental Model

If you have **30 seconds before an interview**, this is probably the most valuable part:

```text
                    NETWORKING
                        │
                        ▼
                   IP ADDRESS
              "Where is the machine?"
                        │
                        ▼
                       DNS
             "What's the IP for this name?"
                        │
                        ▼
                CLIENT-SERVER
             "Who asks and who responds?"
                        │
                        ▼
                     PROXY
             "Can we add an intermediary?"
                    /       \
                   /         \
                  ▼           ▼
          FORWARD PROXY   REVERSE PROXY
           Client side     Server side
           Traffic OUT     Traffic IN
                              │
                              ▼
                         LOAD BALANCER
                      "Which server?"
                              │
                    ┌─────────┼─────────┐
                    ▼         ▼         ▼
                  Server    Server    Server
```

### And the 10-second version

| Concept                | Remember                                      |
| ---------------------- | --------------------------------------------- |
| **IP**                 | Identifies/reaches a network endpoint         |
| **IPv4**               | 32-bit addressing                             |
| **IPv6**               | 128-bit addressing                            |
| **Public IP**          | Internet-reachable                            |
| **Private IP**         | Internal network                              |
| **NAT**                | Private → public address translation          |
| **DNS**                | Domain name → IP                              |
| **Recursive Resolver** | Finds DNS answer for client                   |
| **Root**               | Points to TLD                                 |
| **TLD**                | Points to authoritative DNS                   |
| **Authoritative DNS**  | Source of truth                               |
| **DNS Cache**          | Avoids repeated lookups                       |
| **TTL**                | How long DNS answer is cached                 |
| **Client-Server**      | Client requests, server responds              |
| **HTTP**               | Web communication protocol                    |
| **Synchronous**        | Request and wait                              |
| **Asynchronous**       | Request and continue                          |
| **WebSocket**          | Persistent two-way communication              |
| **Stateless**          | Server doesn't depend on local previous state |
| **Stateful**           | Server maintains state/context                |
| **Proxy**              | Intermediary                                  |
| **Forward Proxy**      | Represents client                             |
| **Reverse Proxy**      | Represents server                             |
| **Load Balancer**      | Distributes traffic across servers            |

This is the version I'd use for **interview revision**, while keeping the detailed `.md` files we've been building as your **learning/reference layer**.
