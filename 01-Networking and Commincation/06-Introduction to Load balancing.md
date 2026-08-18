# Load Balancing

## 1. Why Load Balancing Exists

Most applications initially run on a **single server**.

```text
User → Server
```

This works at small scale, but as traffic grows, the server eventually becomes:

* A **capacity bottleneck** — it can only handle a finite amount of CPU, memory, connections, etc.
* A **single point of failure** — if the server fails, the entire application becomes unavailable.

Therefore, at scale, we need to distribute traffic across multiple servers.

```text
             ┌→ Server A
Users → ??? ─┼→ Server B
             └→ Server C
```

The `???` is where the **load balancer** comes in.

---

## 2. Vertical Scaling

**Vertical scaling** means making a single server more powerful.

```text
Small Server
     ↓
Bigger Server
     ↓
Even Bigger Server
```

For example:

* More CPU
* More RAM
* Faster hardware

### Advantages

* Simple to implement
* No major architectural changes initially

### Limitations

Eventually:

1. The machine reaches its physical/capacity limits.
2. Larger machines become increasingly expensive.
3. Performance improvements have diminishing returns.
4. **The single-server failure risk still exists.**

> **Key idea:** Vertical scaling increases the capacity of one machine, but does not remove the dependency on that machine.

---

## 3. Horizontal Scaling

**Horizontal scaling** means adding more servers instead of making one server bigger.

```text
             ┌→ Server A
Users ───────┼→ Server B
             └→ Server C
```

This provides:

* More processing capacity
* Better fault tolerance
* Ability to keep adding servers as traffic grows

However, horizontal scaling introduces a new problem:

> **Which server should receive each request?**

We don't want clients to know about individual servers.

For example, we don't want:

```text
User → Server A
User → Server B
User → Server C
```

because this couples the client to our internal infrastructure.

Instead, clients should see **one stable endpoint**.

---

## 4. Load Balancer

A **load balancer** is a component that distributes incoming traffic across multiple backend servers.

```text
                  ┌→ Server A
                  │
User → Load Balancer ─→ Server B
                  │
                  └→ Server C
```

From the user's perspective:

```text
User → Application
```

The user does **not** need to know which backend server handles the request.

The load balancer handles that decision internally.

### Core responsibility

> **Distribute incoming requests across available servers.**

---

## 5. Why Put a Load Balancer in Front?

The load balancer provides a **stable entry point** while hiding the complexity of the backend infrastructure.

Without a load balancer:

```text
             ┌→ Server A
User ────────┼→ Server B
             └→ Server C

Client needs to know about servers.
```

With a load balancer:

```text
                  ┌→ Server A
                  │
User → Load Balancer → Server B
                  │
                  └→ Server C

Client only knows one endpoint.
```

This follows an important system-design principle:

> **Clients should interact with a stable interface while the system manages its internal complexity.**

---

## 6. Load Balancing Enables Horizontal Scaling

The combination is important:

```text
Horizontal Scaling
        +
Load Balancing
        ↓
Scalable System
```

**Horizontal scaling** provides additional capacity by adding servers.

**Load balancing** distributes traffic across those servers.

Together, they allow the system to grow without changing how clients access the application.

### Example

Suppose an application initially has:

```text
Users → Server A
```

Traffic increases:

```text
Users → Load Balancer
             ↓
          Server A
          Server B
```

Traffic increases again:

```text
Users → Load Balancer
             ↓
       ┌─────┼─────┐
       ↓     ↓     ↓
    Server A B     C
```

We can continue adding servers as demand increases.

---

## 7. Load Balancing Improves Reliability

Load balancing isn't only about performance or scalability.

It also provides **redundancy**.

With one server:

```text
User → Server A
```

If Server A fails:

```text
User → ❌
```

The application is unavailable.

With multiple servers:

```text
             ┌→ Server A ❌
User → LB ───┼→ Server B ✅
             └→ Server C ✅
```

The system can continue serving users through the remaining servers.

### Important architectural mindset

> **Distributed systems should be designed with the assumption that components will fail.**

The goal isn't:

> "Make sure every server never fails."

The goal is:

> **"Make sure failure of one component doesn't bring down the entire system."**

---

## 8. Load Balancing and Maintenance

The same redundancy helps with deployments and maintenance.

For example:

```text
             ┌→ Server A ← Maintenance
User → LB ───┼→ Server B ✅
             └→ Server C ✅
```

Traffic can continue through the healthy servers while Server A is being upgraded or maintained.

This makes:

* Deployments safer
* Maintenance less disruptive
* Infrastructure changes easier

---

## 9. Single Server → Scalable Architecture

The evolution is worth remembering:

```text
Stage 1 — Single Server

Users
  ↓
Server
```

⬇️ Traffic grows

```text
Stage 2 — Vertical Scaling

Users
  ↓
Bigger Server
```

⬇️ Eventually reaches limits

```text
Stage 3 — Horizontal Scaling

Users
  ↓
??? 
 ↓ ↓ ↓
A B C
```

⬇️ Introduce load balancer

```text
Stage 4 — Load Balanced System

             ┌→ Server A
             │
Users → Load Balancer → Server B
             │
             └→ Server C
```

### The important distinction

**Vertical scaling:**

> Make one machine bigger.

**Horizontal scaling:**

> Add more machines.

**Load balancing:**

> Distribute traffic across those machines.

---

## 10. Key Architectural Benefits

Load balancing primarily provides:

### Scalability

Traffic can be distributed across multiple servers.

### Reliability

Failure of one server doesn't necessarily cause application-wide failure.

### Redundancy

Multiple servers can provide the same service.

### Flexibility

Servers can be added, removed, upgraded, or maintained without changing the client-facing endpoint.

### Abstraction

Clients don't need to know how many backend servers exist or which one handles their request.

---

## 11. Important Mental Model

The most important relationship to remember is:

```text
                 Load Balancer
                      │
          ┌───────────┼───────────┐
          ↓           ↓           ↓
      Server A     Server B    Server C
```

**Horizontal scaling** gives you multiple servers.

**Load balancing** distributes requests among them.

**Redundancy** allows the system to survive individual server failures.

Together:

> **Multiple servers + intelligent traffic distribution = scalable and resilient architecture.**

---

## What We Have NOT Covered Yet

This only establishes **why load balancing exists**.

The deeper load-balancing topics should come later:

* Load-balancing algorithms

  * Round Robin
  * Least Connections
  * Weighted algorithms
  * IP Hash
* Layer 4 vs Layer 7 load balancing
* Health checks
* Active vs passive health checking
* Load balancer high availability
* Hardware vs software load balancers
* Cloud load balancers
* DNS-based load balancing
* Global/server-region load balancing
* Session persistence / sticky sessions
* Load balancer failure itself

Those are **separate concepts** and shouldn't be mixed into this introductory note.

### One-line interview answer

> **A load balancer is a component that distributes incoming traffic across multiple backend servers, enabling horizontal scaling, improving availability through redundancy, and hiding backend infrastructure behind a stable entry point.**
