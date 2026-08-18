Let's start from absolute zero.

## What is System Design?

**System design is the process of deciding how different components of a software system should work together to solve a problem.**

That's the formal definition.

But I want you to understand it more intuitively.

### Imagine you're building Amazon

You don't start by asking:

> "What code should I write?"

You start by asking:

> **"What should the overall system look like?"**

For example, a user wants to:

```text
Open Amazon
      ↓
Search for a product
      ↓
View product
      ↓
Add to cart
      ↓
Place order
      ↓
Make payment
```

Now you have to figure out:

* Where does the request go?
* How does the user reach your system?
* How many servers do you need?
* What happens when 1 million users arrive?
* Where do you store users?
* Where do you store products?
* Where do you store orders?
* How do you make searches fast?
* What happens if a server crashes?
* How do you handle traffic spikes?
* How do different services communicate?

**Answering these questions is system design.**

---

## Think of it like designing a city

Suppose someone says:

> "Build me a city that can support 10 million people."

You wouldn't immediately start laying bricks.

First you'd decide:

```text
                CITY
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
    Roads      Housing    Electricity
       │          │          │
    Bridges     Water      Sewage
```

You need to decide **how the pieces fit together**.

Software systems are similar.

```text
              APPLICATION
                   │
       ┌───────────┼───────────┐
       ↓           ↓           ↓
    Servers      Database     Cache
       │
    Network
       │
      DNS
       │
     Users
```

System design is about deciding **what components you need, what responsibilities they have, and how they communicate.**

---

## There are two broad levels

### 1. High-Level Design

You think about the **architecture**.

For example:

```text
User
 ↓
DNS
 ↓
Load Balancer
 ↓
Application Servers
 ↓
Cache
 ↓
Database
```

You're asking:

> "What components should exist and how should they interact?"

---

### 2. Low-Level Design

You go deeper into the implementation.

For example:

```text
OrderService
    ├── createOrder()
    ├── cancelOrder()
    └── getOrder()
```

You might think about:

* Classes
* Interfaces
* Data structures
* APIs
* Database schemas
* Design patterns

Your Go programming experience becomes much more relevant here.

---

## The most important idea

Don't think of system design as:

> **"Learning Redis, Kafka, Kubernetes, databases, load balancers, etc."**

Those are **tools/components**.

System design is about understanding:

> **Why do I need this component, what problem does it solve, and where does it fit?**

For example:

**Why Redis?**

Not:

> "Redis is an in-memory database."

But:

> "My database is receiving too many repeated reads, so I introduce a cache to reduce database load and improve latency."

Then you can ask:

> "What cache should I use?"

→ Redis might be an answer.

That's the mindset I want you to develop throughout your notes.

### Your foundational definition

If you remember only one thing from this first note:

> **System design is the process of designing the architecture of a software system—its components, their responsibilities, how they communicate, and how the system handles requirements such as scale, performance, reliability, and availability.**

Everything we'll learn later—**DNS, proxies, load balancers, caching, databases, queues, Kafka, sharding, replication, etc.**—will fit into this picture.
