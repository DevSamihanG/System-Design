# Forward Proxy vs Reverse Proxy

## 1. First: What is a Proxy?

A **proxy is an intermediary** between a client and a server.

Instead of:

```text
Client ─────────────────→ Server
```

we introduce an intermediary:

```text
Client ─────→ Proxy ─────→ Server
```

The proxy can inspect, filter, modify, route, cache, or secure traffic.

The most important question is:

> **Who is the proxy working on behalf of?**

That gives us:

```text
Forward Proxy  → works on behalf of the CLIENT
Reverse Proxy  → works on behalf of the SERVER
```

---

## 2. Forward Proxy — Client Side

A **forward proxy** sits between the client and the outside world.

```text
Client
   │
   ▼
Forward Proxy
   │
   ▼
Internet
   │
   ▼
Destination Server
```

The forward proxy is essentially saying:

> **"I am going to the internet on behalf of this client."**

The destination server sees the proxy rather than directly communicating with the original client.

### The analogy we discussed earlier

Think of a company employee trying to access the internet:

```text
Employee → Company Gatekeeper → Internet
```

The employee doesn't directly access the outside world.

The company gatekeeper can say:

* "You are allowed to access this website."
* "This website is blocked."
* "This traffic is not allowed."
* "I'll log this request."
* "I'll inspect this traffic."
* "I'll route this traffic through a particular network."

So the company can control **how its employees access the internet**.

### The important clarification

We previously discussed whether the forward proxy's *only* job is restricting requests.

**No.**

Access control is one important use case, but not the definition of a forward proxy.

A forward proxy can also provide:

* Outbound traffic filtering
* Monitoring/logging
* Caching
* Privacy/anonymization
* Traffic routing
* Network policy enforcement

The common theme is:

> **It gives the client/network control over its outbound communication.**

---

## 3. Real-World Forward Proxy Technologies

These are technologies you should recognize:

### Squid

Squid is one of the classic examples of a forward proxy.

Commonly used for:

* HTTP/HTTPS proxying
* Corporate internet access
* Filtering
* Caching
* Access policies

### Microsoft / Windows environments

Corporate environments can use **Microsoft Internet Information Services (IIS)**-based or Windows-integrated proxy infrastructure, although IIS itself is primarily a web server rather than a general-purpose forward proxy.

### Enterprise proxy products

You'll also encounter products such as:

* Zscaler
* Cisco secure web proxy products
* Broadcom ProxySG

These are commonly used to control and secure **outbound enterprise traffic**.

### Important distinction

VPNs and Tor are related to the idea of hiding/routing the client's traffic, but don't treat **"VPN = forward proxy"** as an exact equivalence.

They solve overlapping problems using different networking mechanisms.

---

## 4. Reverse Proxy — Server Side

Now flip the architecture around.

A **reverse proxy sits in front of your backend infrastructure.**

```text
                     ┌──→ Server A
                     │
Client → Reverse Proxy ──→ Server B
                     │
                     └──→ Server C
```

The reverse proxy is effectively saying:

> **"I represent these backend servers. You communicate with me, and I'll figure out what happens behind me."**

The client generally doesn't know which backend server ultimately handled the request.

This is the key distinction from a forward proxy.

---

## 5. The Analogy We Developed Earlier

You described the reverse proxy very well earlier:

> **"A reverse proxy is the person hired by backend systems to route to the correct or less-loaded servers."**

That's a good mental model.

Imagine a large company's building.

You arrive at the building and tell the security/reception desk:

> "I need to speak to someone from the payments department."

You don't walk around the building looking for an employee.

The reception/security layer:

1. Receives you
2. Checks you
3. Determines where you should go
4. Directs you to the appropriate person
5. Keeps the internal organization hidden

That's similar to a reverse proxy:

```text
User
 ↓
Reverse Proxy
 ↓
Correct backend
```

And this becomes particularly useful when you have many backend servers.

---

## 6. Why Reverse Proxies Become Powerful

Suppose your application starts with one server:

```text
Users
  │
  ▼
Server
```

Traffic grows.

You add servers:

```text
Users
  │
  ├──→ Server A
  ├──→ Server B
  └──→ Server C
```

Now we don't want users to know about A, B, and C.

So we introduce:

```text
                 ┌──→ Server A
                 │
Users → Reverse Proxy ──→ Server B
                 │
                 └──→ Server C
```

Now the public-facing application remains:

```text
www.example.com
```

while the infrastructure behind it can change freely.

This is a **very important system-design abstraction**:

> **The reverse proxy hides the backend infrastructure from the client.**

Servers can be:

* Added
* Removed
* Replaced
* Scaled
* Moved

without changing what the client connects to.

---

## 7. Real-World Reverse Proxy Technologies

These are **very important names to recognize in system design**.

### NGINX

NGINX is probably the most important example to know.

It can act as:

* Reverse proxy
* Load balancer
* Web server
* HTTP cache
* TLS termination point

Example:

```text
Internet
    ↓
NGINX
    ↓
 ┌──┴───┬──────┐
 ↓      ↓      ↓
App 1  App 2  App 3
```

---

### HAProxy

HAProxy is another major technology.

It is particularly well known for:

* Reverse proxying
* Load balancing
* High availability
* TCP/HTTP traffic management

---

### Envoy

Envoy is extremely important in modern cloud-native and microservices architecture.

You'll frequently encounter Envoy with:

* Kubernetes
* Service meshes
* Microservices
* API gateways
* Sidecar proxies

It is worth remembering this name for modern system design.

---

### Cloud Load Balancers / Reverse Proxies

Cloud platforms provide managed infrastructure that can perform reverse-proxy/load-balancing functions.

For example:

* Amazon Web Services Application Load Balancer
* Google Cloud Load Balancing
* Microsoft Azure Application Gateway / Load Balancer

You don't necessarily deploy NGINX yourself in these cases. The cloud provider manages the infrastructure.

---

## 8. Forward vs Reverse — The Best Mental Model

This is the version I'd **definitely keep in your notes**:

```text
                 FORWARD PROXY

CLIENT SIDE
    │
    ▼
Forward Proxy
    │
    ▼
Internet / Destination

"The client uses me to access the outside world."
```

```text
                 REVERSE PROXY

SERVER SIDE
                     ┌──→ Backend A
                     │
Internet → Reverse Proxy ──→ Backend B
                     │
                     └──→ Backend C

"I represent the backend to the outside world."
```

### One-line memory trick

> **Forward proxy → protects/controls the CLIENT's journey OUT.**

> **Reverse proxy → protects/manages the SERVER's journey IN.**

Or even shorter:

```text
FORWARD  = CLIENT → Internet
REVERSE  = Internet → SERVER
```

---

## 9. The "Police" Analogy We Discussed

You previously described:

> Forward proxy = normal police
> Reverse proxy = advanced private security

I'd refine that analogy slightly.

### Forward proxy

Think of a **company's internet gatekeeper**.

```text
Employee
   ↓
Company Internet Gatekeeper
   ↓
Internet
```

Its concern is:

> **"What are our people allowed to access?"**

### Reverse proxy

Think of **security/reception at a large company's building**.

```text
Visitor
   ↓
Security / Reception
   ↓
Correct department
```

Its concern is:

> **"Who is allowed into our infrastructure, and where should they go?"**

That's actually a much better mental distinction than memorizing definitions.

---

## 10. Reverse Proxy ≠ Load Balancer

This is important because we're about to move into load balancing.

A **reverse proxy** is an intermediary in front of backend servers.

A **load balancer** distributes traffic among backend servers.

A reverse proxy **can perform load balancing**:

```text
                 Reverse Proxy
                       │
                Load Balancing
                 /     |     \
                ↓      ↓      ↓
              App 1  App 2  App 3
```

But conceptually:

```text
Reverse Proxy
    ↓
Can provide many capabilities
    ├── Routing
    ├── TLS termination
    ├── Caching
    ├── Security
    └── Load balancing
```

So don't memorize:

> Reverse proxy = load balancer

Instead:

> **A load balancer is one of the important capabilities a reverse proxy can provide.**

---

## 11. Where This Fits in Our System Design Journey

This is where the networking concepts we've covered start connecting:

```text
IP Address
    ↓
"Where is the machine?"
    ↓
DNS
    ↓
"How do I find the machine using a human-friendly name?"
    ↓
Client-Server Model
    ↓
"How does the client communicate with the server?"
    ↓
Proxy
    ↓
"Can we put an intermediary in this communication?"
    ↓
Reverse Proxy
    ↓
"Can we hide and manage our backend infrastructure?"
    ↓
Load Balancer
    ↓
"How do we distribute traffic across multiple servers?"
```

## Forward Proxy vs Reverse Proxy

| Feature                | Forward Proxy                                  | Reverse Proxy                                   |
| ---------------------- | ---------------------------------------------- | ----------------------------------------------- |
| Represents             | **Client**                                     | **Server / Backend**                            |
| Sits between           | Client → Internet                              | Internet → Backend                              |
| Main purpose           | Control/manage **outbound** traffic            | Manage/protect **inbound** traffic              |
| Client knows about it? | Usually **yes**                                | Usually **no**                                  |
| Hides                  | Client's identity/location from destination    | Backend infrastructure from clients             |
| Common uses            | Access control, filtering, monitoring, privacy | Load balancing, routing, caching, TLS, security |
| Examples               | **Squid, Zscaler**                             | **NGINX, HAProxy, Envoy**                       |
| Mental model           | Company's **internet gatekeeper**              | Company's **front-door security/reception**     |

### One-line memory trick

> **Forward Proxy:** `Client → Proxy → Internet` → *represents the client*

> **Reverse Proxy:** `Internet → Proxy → Servers` → *represents the servers*
