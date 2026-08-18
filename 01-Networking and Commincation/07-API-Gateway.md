# API Gateway

## 1. What is an API Gateway?

An **API Gateway** is a centralized entry point between clients and backend services.

```text
                         ┌→ User Service
                         │
Client → API Gateway ────┼→ Order Service
                         │
                         └→ Payment Service
```

Instead of clients communicating directly with many backend services, they communicate with the API Gateway.

The gateway then:

* Routes requests to the appropriate service
* Handles authentication and authorization
* Applies rate limits
* Performs request/response transformation
* Provides caching
* Aggregates responses
* Provides logging, monitoring, and analytics

> **Key idea:** The API Gateway acts as the **front door of the API ecosystem**.

---

## 2. Why Do We Need an API Gateway?

Consider a microservices system with:

```text
User Service
Order Service
Payment Service
Product Service
Notification Service
```

Without an API Gateway:

```text
                    ┌→ User Service
                    ├→ Order Service
Client ─────────────┼→ Payment Service
                    ├→ Product Service
                    └→ Notification Service
```

The client needs to know:

* Where each service is located
* How to authenticate with each service
* How to communicate with each service
* How to handle different response formats
* Which service to call for a particular operation

As the number of services grows, this creates **tight coupling and complexity at the client**.

With an API Gateway:

```text
                    ┌→ User Service
                    ├→ Order Service
Client → API Gateway├→ Payment Service
                    ├→ Product Service
                    └→ Notification Service
```

The client only needs to know about the gateway.

---

## 3. API Gateway is a Reverse Proxy

An API Gateway is essentially a **specialized reverse proxy for APIs**.

```text
Client
   ↓
API Gateway
   ↓
Backend Services
```

Like a reverse proxy, the gateway:

* Represents the backend
* Hides internal services
* Provides a single entry point
* Routes incoming requests

But an API Gateway generally goes further by providing **API-specific capabilities** such as:

* Authentication
* Authorization
* Rate limiting
* API versioning
* Request transformation
* Response aggregation
* API monitoring

> **Think:** A reverse proxy is the broader traffic-management concept; an API Gateway is a specialized gateway layer designed around managing APIs.

---

## 4. API Gateway as a Central Control Layer

The biggest value of an API Gateway isn't simply routing.

It is the **centralization of cross-cutting concerns**.

Without a gateway:

```text
Service A → Authentication
Service B → Authentication
Service C → Authentication
Service D → Authentication
```

This can lead to duplicated code and inconsistent policies.

With a gateway:

```text
                 Authentication
                       ↓
Client → API Gateway → Rate Limiting
                       ↓
                     Routing
                       ↓
                    Backend
```

The gateway can enforce these policies consistently.

> **Key idea:** Keep common infrastructure concerns at the gateway and let backend services focus primarily on business logic.

---

# 5. Major Responsibilities of an API Gateway

## Authentication

Verifies **who the client is**.

Example:

```text
Client → Gateway
          ↓
      Validate token
          ↓
       Backend
```

---

## Authorization

Determines **what the authenticated client is allowed to do**.

Example:

```text
Admin → /admin/orders ✅
User  → /admin/orders ❌
```

---

## Routing

Determines which backend service should receive the request.

```text
GET /users/123
       ↓
API Gateway
       ↓
User Service
```

```text
GET /orders/456
       ↓
API Gateway
       ↓
Order Service
```

---

## Rate Limiting

Limits how many requests a client can make within a period.

Example:

```text
100 requests/minute/user
```

If a client exceeds the limit:

```text
Client → Gateway → 429 Too Many Requests
```

This protects backend services from excessive or abusive traffic.

---

## Caching

The gateway can cache frequently requested responses.

```text
Client
  ↓
Gateway
  ↓
Cache HIT → Response
```

Instead of:

```text
Client → Gateway → Backend → Database
```

every time.

This can:

* Reduce latency
* Reduce backend load
* Improve scalability

---

## Request Transformation

The gateway can modify requests before forwarding them.

For example:

```text
Client Request
      ↓
API Gateway
      ↓
Transform request
      ↓
Backend Service
```

This allows clients and backend services to evolve independently.

---

## Response Transformation

Similarly, the gateway can modify or standardize responses before returning them to clients.

```text
Backend Services
       ↓
API Gateway
       ↓
Standardized Response
       ↓
Client
```

---

## 6. Request Aggregation

One particularly useful capability is **aggregation**.

Suppose a mobile application's home screen needs:

* User information
* Product recommendations
* Order history

Without aggregation:

```text
Mobile App
   ├→ User Service
   ├→ Product Service
   └→ Order Service
```

With an API Gateway:

```text
                 ┌→ User Service
Mobile App → API Gateway
                 ├→ Product Service
                 └→ Order Service
                       ↓
                 Combined Response
                       ↓
                    Mobile App
```

The client makes **one API call**, while the gateway communicates with multiple backend services.

### Benefit

It reduces client-side complexity and can reduce unnecessary network round trips between the client and backend.

---

## 7. Observability

Because API traffic passes through the gateway, it becomes an excellent observation point.

It can provide:

* Request logging
* Metrics
* Latency monitoring
* Error tracking
* Usage analytics
* Security-event monitoring

Example:

```text
Client
  ↓
API Gateway
  ├── Logs
  ├── Metrics
  ├── Authentication
  └── Routing
        ↓
    Backend
```

---

## 8. API Gateway and Security

Instead of exposing every backend service directly:

```text
Internet
 ├→ User Service
 ├→ Order Service
 ├→ Payment Service
 └→ Product Service
```

we expose a controlled entry point:

```text
Internet
    ↓
API Gateway
    ↓
Private Backend Services
```

This allows the architecture to keep internal services hidden from direct public access.

> **Public entry point → controlled gateway → private backend services**

This is especially valuable in microservice architectures.

---

## 9. API Gateway vs Reverse Proxy

These concepts overlap heavily.

|                        | Reverse Proxy                     | API Gateway               |
| ---------------------- | --------------------------------- | ------------------------- |
| Purpose                | Manage traffic to backend systems | Manage API traffic        |
| Acts as                | Server-side intermediary          | API-specific intermediary |
| Routing                | ✅                                 | ✅                         |
| Load balancing         | Often                             | Often                     |
| TLS termination        | Often                             | Often                     |
| Authentication         | Possible                          | Common                    |
| Rate limiting          | Possible                          | Common                    |
| Request transformation | Possible                          | Common                    |
| API aggregation        | Not typically its primary purpose | Common                    |
| API governance         | Limited                           | Strong                    |
| Scope                  | Broad                             | API-focused               |

### Mental model

> **Reverse proxy = general server-side traffic gateway.**

> **API Gateway = reverse proxy + API-specific control and governance.**

Don't think of them as completely unrelated components.

---

## 10. API Gateway vs Load Balancer

These are also related but solve different primary problems.

### Load Balancer

Main question:

> **"Which server should handle this request?"**

```text
Client
  ↓
Load Balancer
  ├→ Server A
  ├→ Server B
  └→ Server C
```

### API Gateway

Main question:

> **"How should this API request be controlled and where should it go?"**

```text
Client
  ↓
API Gateway
  ↓
Order Service
```

The gateway may itself use load balancing when routing to multiple instances of a service.

For example:

```text
Client
   ↓
API Gateway
   ↓
Order Service
   ↓
Load Balancer
   ├→ Order Server A
   ├→ Order Server B
   └→ Order Server C
```

Or the gateway/load-balancing functionality can be combined depending on the architecture and technology.

> **Load balancer primarily distributes traffic. API Gateway primarily governs API traffic.**

---

## 11. When Should You Use an API Gateway?

API Gateways become increasingly valuable when:

* You have many backend services
* You have a microservices architecture
* Multiple types of clients consume your APIs
* Authentication/authorization must be centralized
* Rate limiting is required
* API monitoring and governance are important
* Clients would otherwise need to communicate with many services

### Example

Multiple clients:

```text
             ┌→ Web App
             │
             ├→ Mobile App
             │
             ├→ Partner
             │
             └→ IoT
                  ↓
             API Gateway
                  ↓
            Microservices
```

The gateway provides a consistent interface despite different clients.

---

## 12. When NOT to Use an API Gateway

An API Gateway isn't mandatory.

For a simple application:

```text
Client → Monolith
```

adding:

```text
Client → API Gateway → Monolith
```

may simply add another component without solving a meaningful problem.

This introduces additional:

* Operational complexity
* Infrastructure to maintain
* Potential failure points
* Latency

> **Architectural principle:** Don't add an API Gateway because large systems use one. Add it when it solves a real architectural problem.

---

## 13. API Gateway as a Single Entry Point

The overall architecture can be visualized as:

```text
                         ┌→ User Service
                         │
                         ├→ Order Service
                         │
Client → API Gateway ────┼→ Payment Service
                         │
                         ├→ Product Service
                         │
                         └→ Notification Service
```

The client sees:

```text
api.example.com
```

It does **not** need to know:

```text
user-service.internal
order-service.internal
payment-service.internal
product-service.internal
```

This creates a layer of **abstraction between clients and internal architecture**.

---

## 14. API Gateway as Critical Infrastructure

There is an important trade-off.

Because the gateway becomes the entry point for API traffic:

```text
All API Traffic
      ↓
 API Gateway
      ↓
Backend
```

if the gateway fails, it can potentially affect the entire API platform.

Therefore, API gateways themselves must be designed for:

* High availability
* Horizontal scaling
* Fault tolerance
* Monitoring
* Redundancy

> **The gateway removes complexity from the rest of the system, but becomes an important piece of infrastructure itself.**

---

## 15. Popular API Gateway Technologies

An API Gateway is an **architectural pattern**, not a specific product.

Common implementations include:

### Self-managed

* **NGINX**
* **Kong**
* **Envoy**

These provide greater operational control but require the organization to manage deployment, scaling, security, and maintenance.

### Managed

* **AWS API Gateway**
* **Azure API Management**
* **Google Cloud API Gateway**

These reduce operational overhead but can introduce:

* Vendor dependency
* Service-specific limitations
* Potentially higher costs

The architectural decision is essentially:

> **Operational control vs managed convenience.**

---

## 16. Overall Architecture

Putting everything we've learned together:

```text
                         INTERNET
                            │
                            ▼
                     Reverse Proxy /
                     API Gateway
                            │
                 ┌──────────┴──────────┐
                 │                     │
          Authentication          Rate Limiting
          Authorization            Caching
          Routing                 Logging
                 │
                 ▼
             Services
          ┌──────┼──────┐
          ↓      ↓      ↓
       User    Order  Payment
       Service Service Service
          │      │      │
          └──────┼──────┘
                 ↓
             Databases
```

The important progression is:

```text
Reverse Proxy
     ↓
API Gateway
     ↓
Microservices
```

The gateway becomes the **central policy and traffic-control layer** for the API ecosystem.

---

## Key Takeaways

1. **API Gateway = centralized entry point for APIs.**
2. It is essentially a **specialized reverse proxy for API traffic**.
3. It hides internal backend services from clients.
4. It centralizes cross-cutting concerns such as:

   * Authentication
   * Authorization
   * Rate limiting
   * Caching
   * Routing
   * Request/response transformation
   * Observability
5. **Load balancer:** primarily distributes traffic across servers.
6. **Reverse proxy:** general server-side intermediary.
7. **API Gateway:** API-focused reverse proxy/control layer.
8. It is particularly valuable in **microservices architectures**.
9. It isn't necessary for every system; unnecessary gateways add complexity.
10. Because it becomes a central entry point, the gateway itself must be **highly available and scalable**.

### One-line interview answer

> **An API Gateway is a centralized, API-aware reverse-proxy layer that acts as the front door to backend services, handling concerns such as routing, authentication, authorization, rate limiting, caching, transformation, aggregation, and observability while shielding internal services from clients.**

Absolutely. This is **exactly** the distinction you should understand before moving on, because these three are often blurred together.

The easiest way is to use **one realistic system** and see where each component fits.

## Imagine we're building Amazon

A user opens:

`https://www.amazon.com`

Suppose Amazon has:

* 1,000 application servers
* Order service
* Payment service
* Product service
* User service
* Recommendation service
* Inventory service
* Multiple data centers

A simplified architecture could look like:

```text
                         USER
                           |
                           |
                         DNS
                           |
                           v
                  +----------------+
                  | Reverse Proxy  |
                  | / Load Balancer|
                  +----------------+
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          Server 1      Server 2      Server 3
             |
             v
        API Gateway
             |
      +------+------+-------+-------+
      |      |      |       |       |
      v      v      v       v       v
   Product  Order  User  Payment  Inventory
   Service  Service Service Service Service
```

**Important:** In real systems, these responsibilities can be combined. An API gateway can itself use reverse-proxy behavior and load balancing. The diagram is meant to separate the *conceptual jobs*.

---

# 1. Reverse Proxy — "Hide and protect my backend"

Let's first forget load balancing and API gateways.

Imagine Amazon has one application server:

```text
User
  |
  v
Reverse Proxy
  |
  v
Amazon Server
```

The user doesn't directly communicate with the application server.

Instead:

```text
User → Reverse Proxy → Server
```

The reverse proxy represents the **server side**.

The user thinks:

> "I'm talking to Amazon."

But actually:

> "I'm talking to the reverse proxy, which is talking to Amazon's backend."

### Why do this?

The reverse proxy can handle things such as:

* TLS/SSL termination
* security filtering
* caching
* request routing
* hiding backend servers
* compression
* connection management

So its fundamental purpose is:

> **"I want an intermediary protecting/managing access to my backend."**

A common technology used as a reverse proxy is [NGINX](https://nginx.org/?utm_source=chatgpt.com).

---

# 2. Load Balancer — "Which server should handle this request?"

Now Amazon becomes popular.

One server isn't enough.

So Amazon has:

```text
             User
               |
               v
         Load Balancer
          /     |     \
         /      |      \
        v       v       v
     Server 1 Server 2 Server 3
```

The load balancer's primary question is:

> **"Which backend server should receive this request?"**

For example:

```text
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1
```

And if Server 2 dies:

```text
             Load Balancer
              /         \
             v           v
         Server 1      Server 3
```

It stops sending traffic to Server 2.

### So the fundamental purpose of a load balancer is:

> **Distribute traffic across multiple instances and avoid relying on one server.**

This gives you:

* horizontal scalability
* redundancy
* high availability
* health-based routing

---

# 3. API Gateway — "What API is this request asking for?"

Now here's where things become more interesting.

Amazon isn't just one application anymore.

It has many services:

```text
Product Service
Order Service
Payment Service
User Service
Inventory Service
Recommendation Service
```

Imagine the mobile app needs to get a user's order.

Without an API gateway:

```text
Mobile App
   |
   +----> User Service
   |
   +----> Order Service
   |
   +----> Payment Service
```

The client now needs to understand:

> Where is the User Service?

> Where is the Order Service?

> How do I authenticate with each one?

> What URL does each service have?

> What protocol does each service use?

That's ugly.

So we introduce:

```text
                    Mobile App
                        |
                        v
                 +-------------+
                 | API Gateway |
                 +-------------+
                  /     |      \
                 /      |       \
                v       v        v
             User    Order    Payment
            Service  Service   Service
```

Now the mobile application only knows:

> "I communicate with Amazon's API."

The gateway figures out the rest.

For example:

```text
GET /users/123
       |
       v
   API Gateway
       |
       v
   User Service
```

And:

```text
GET /orders/456
       |
       v
   API Gateway
       |
       v
   Order Service
```

---

# But the API Gateway does much more

Suppose somebody sends:

```text
10,000 requests/second
```

to your API.

The API gateway can say:

> "This client is exceeding its limit."

and reject requests.

That's **rate limiting**.

It can also say:

> "Is this user authenticated?"

That's **authentication**.

It can say:

> "Does this user have permission to access this API?"

That's **authorization**.

It can transform:

```text
Client request
      ↓
API Gateway
      ↓
Backend-compatible request
```

It can aggregate multiple backend calls.

For example, the mobile application asks:

```text
GET /my-homepage
```

The gateway might internally call:

```text
User Service
Product Service
Recommendation Service
Order Service
```

and combine the results into one response.

The client doesn't need to know that four services exist.

---

# Now let's directly compare the three

This is the distinction I want you to keep in your head.

| Component         | Main question it answers                                                 | Primary purpose                            |
| ----------------- | ------------------------------------------------------------------------ | ------------------------------------------ |
| **Reverse Proxy** | "How should I control/protect access to my backend?"                     | Intermediary between clients and backend   |
| **Load Balancer** | "Which server should handle this request?"                               | Distribute traffic across server instances |
| **API Gateway**   | "Which API/service should handle this request, and what policies apply?" | Manage and govern API traffic              |

But there's an important nuance.

**These aren't necessarily three completely separate boxes.**

A technology can perform multiple roles.

For example, an API Gateway is typically implemented as a **reverse proxy** and may also perform **load balancing**.

That's why the terminology gets confusing.

---

# Let's use one request to see the difference

Suppose you do:

```text
POST /orders
```

to Amazon.

Your request might conceptually go:

```text
User
  |
  v
Reverse Proxy
  |
  v
Load Balancer
  |
  v
API Gateway
  |
  v
Order Service
```

Now ask each component what it cares about.

### Reverse Proxy

> "This request is coming from the internet. I'll act as the controlled gateway to the backend."

It can handle:

```text
TLS
security
connection handling
caching
filtering
etc.
```

---

### Load Balancer

> "I have 20 Order Service instances. Which healthy instance should receive this request?"

```text
             Load Balancer
             /     |     \
            v      v      v
         Order1 Order2 Order3
```

Its concern is **distribution of traffic**.

---

### API Gateway

> "This is a POST /orders request. It belongs to the Order Service. Is the caller authenticated? Are they within their rate limit? Do I need to transform or aggregate anything?"

Its concern is **API management and policy**.

---

# Here's the analogy I want you to remember

Imagine a huge corporate building.

### Reverse Proxy = Security Gate

Someone arrives at the building.

The security gate says:

> "You don't directly enter the internal offices. Come through me."

It protects and controls access to the building.

---

### Load Balancer = Reception Dispatcher

Once you've entered:

> "Which of our 20 employees should handle you?"

It distributes visitors among available employees.

---

### API Gateway = Smart Service Desk

You say:

> "I want to place an order."

The service desk knows:

> "That request belongs to the Order department."

It can also check:

> "Are you authenticated?"

> "Are you allowed to do this?"

> "Are you sending too many requests?"

> "Do I need information from multiple departments?"

That's the **API Gateway**.

---

# The most important distinction

Don't memorize:

> Reverse proxy = X
> Load balancer = Y
> API Gateway = Z

Instead, memorize the **problem each solves**:

```text
                    WHAT PROBLEM AM I SOLVING?

                       Client
                         |
                         v
                 ┌─────────────────┐
                 │ Reverse Proxy   │
                 │                 │
                 │ Protect/manage  │
                 │ backend access  │
                 └────────┬────────┘
                          |
                          v
                 ┌─────────────────┐
                 │ Load Balancer   │
                 │                 │
                 │ Which server     │
                 │ gets the request?│
                 └────────┬────────┘
                          |
                          v
                 ┌─────────────────┐
                 │ API Gateway     │
                 │                 │
                 │ Which API/service│
                 │ + policies?     │
                 └────────┬────────┘
                          |
             ┌────────────┼────────────┐
             v            v            v
          Service A    Service B    Service C
```

Again, **this is conceptual**. In a real architecture, one component may perform two or all three roles.

### One-line cheat sheet

> **Reverse Proxy:** "I stand in front of your backend."

> **Load Balancer:** "I distribute your traffic among backend instances."

> **API Gateway:** "I manage your API traffic and decide how API requests should be handled."

And this connects directly to what we learned earlier: **API Gateway is essentially a specialized reverse-proxy layer for APIs, with additional API-management capabilities.** Load balancing, meanwhile, is a **specific traffic-distribution capability** that can be provided by a reverse proxy or API gateway rather than necessarily being a separate box.

---

## "Q: Are load balancing, reverse proxy, and API gateway separate concepts, or can one technology like NGINX perform all three, making the differences less visible in architecture?"

Yes — **your understanding is basically correct**, with one important refinement.

[NGINX](https://nginx.org/?utm_source=chatgpt.com) can perform **reverse proxying + load balancing**, and it can also be used for API-gateway-like functionality. So in an architecture diagram, you may see **one NGINX instance doing jobs that conceptually belong to all three areas**.

### Think of it this way

These are **concepts/capabilities**, not necessarily separate physical boxes:

```text
                  NGINX
                    |
        ┌───────────┼───────────┐
        ↓           ↓           ↓
  Reverse Proxy  Load Balance  API Management
        |           |           |
   "Protect/       "Which       "How should
    represent      server?"     this API
    backend"                     request be
                                 handled?"
```

So, for example, NGINX could receive:

```text
POST /orders
       |
       v
     NGINX
       |
       |-- Reverse proxy → hides backend
       |
       |-- Load balancing → chooses Order Server #3
       |
       |-- API-related rules → routing, authentication-related
       |                       controls, rate limiting, etc.
       |
       v
  Order Server #3
```

### But here's the refinement

I **wouldn't say NGINX is a full API Gateway in exactly the same sense as every dedicated API Gateway**.

NGINX is fundamentally a web server/reverse proxy/load balancer, and with additional capabilities/modules/products (for example, NGINX Plus or NGINX products), it can provide many API-management functions.

Dedicated API gateways such as Kong, AWS API Gateway, Azure API Management, etc. are designed specifically around **API governance and management**.

So your mental model should be:

> **Reverse proxy, load balancing, and API gateway describe different responsibilities. A single technology can implement multiple responsibilities.**

That's actually the reason you're seeing the confusion.

### The best interview-level way to say it

If an interviewer asks:

**"Are reverse proxy, load balancer and API gateway different?"**

I'd answer:

> "They are different architectural concepts with different primary responsibilities, but they aren't necessarily separate components. A reverse proxy can perform load balancing, and an API gateway is typically implemented using reverse-proxy functionality and may also perform load balancing. Technologies such as NGINX can provide several of these capabilities in one component."

That's a **very solid understanding**.

