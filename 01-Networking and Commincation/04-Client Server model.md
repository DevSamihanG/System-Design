# Client-Server Model in System Design

## 1. What is the Client-Server Model?

The **client-server model** is an architectural pattern where responsibilities are separated between clients that request services and servers that provide those services.

```text
Client
   │
   │ Request
   ▼
Server
   │
   │ Response
   ▼
Client
```

### Client

The client is the system initiating the interaction.

Examples:

* Web browser
* Mobile application
* Frontend application
* Another backend service

A client typically:

* Collects user input
* Sends requests
* Receives responses
* Presents results to the user

### Server

The server provides the requested functionality.

It typically:

* Processes requests
* Executes business logic
* Enforces security rules
* Reads or writes data
* Communicates with other services
* Returns a response

### Network

The network connects the client and server.

```text
Client ←──────── Network ────────→ Server
```

The network is not just a transport detail. It introduces considerations such as:

* Latency
* Bandwidth
* Packet loss
* Connection failures
* Network hops

Therefore, system design must consider both **computation** and **communication**.

---

## 2. A Simple Example

Suppose you open an Amazon page.

The simplified flow is:

```text
Browser
   │
   │ Request
   ▼
Amazon Server
   │
   │ Response
   ▼
Browser
```

But the real system can be much more complicated:

```text
Browser
   ↓
DNS
   ↓
Load Balancer / Reverse Proxy
   ↓
Application Server
   ↓
Cache / Database / Other Services
   ↓
Application Server
   ↓
Response
   ↓
Browser
```

What appears to the user as:

> "I opened a webpage."

may actually involve many network communications behind the scenes.

This is one of the fundamental ideas of distributed systems:

> **A single user action can result in communication between many independent components.**

---

## 3. Request-Response Model

The most common client-server communication pattern is **request-response**.

```text
Client
  │
  │ Request
  ▼
Server
  │
  │ Response
  ▼
Client
```

The client asks for something, the server processes the request, and the server sends the result back.

HTTP APIs commonly use this model.

For example:

```text
GET /products/123
```

The server processes the request and might return:

```text
200 OK

{
    "id": 123,
    "name": "Laptop"
}
```

The interaction then ends.

---

## 4. What Actually Happens When a User Opens a Website?

Consider:

```text
https://www.example.com/products
```

A simplified flow is:

```text
1. Browser
      ↓
2. DNS resolution
      ↓
3. IP address
      ↓
4. Establish communication with destination
      ↓
5. Send HTTP request
      ↓
6. Server processes request
      ↓
7. Server may contact cache/database/other services
      ↓
8. Server returns HTTP response
      ↓
9. Browser renders the result
```

The important distinction is:

### DNS

DNS answers:

> **"Where is `www.example.com`?"**

### HTTP

HTTP answers:

> **"What do I want from that server?"**

For example:

```text
DNS:
www.example.com → IP address
```

Then:

```text
HTTP:
GET /products
```

So DNS and client-server communication are connected, but they solve different problems.

---

## 5. One User Action Can Cause Many Requests

Loading a webpage is rarely just one network request.

For example:

```text
Browser
   │
   ├── GET /products
   ├── GET /styles.css
   ├── GET /app.js
   ├── GET /logo.png
   ├── GET /products/123
   └── GET /recommendations
```

The browser may make many requests to construct the final page.

Those requests may themselves cause backend communication:

```text
Browser
   ↓
Application Server
   ↓
Product Service
   ↓
Database

Application Server
   ↓
Recommendation Service
   ↓
Cache
```

Therefore:

> **A user-visible operation is often a chain of network interactions rather than a single request.**

This becomes increasingly important as systems become distributed.

---

## 6. Communication Is Not Free

Every network interaction introduces overhead.

For example:

```text
Service A
   ↓
Network
   ↓
Service B
```

The communication introduces:

* Network latency
* Bandwidth consumption
* Connection overhead
* Potential failure points

If a request requires many sequential network calls:

```text
A → B → C → D → E
```

the total latency can become significant.

Therefore, system architects try to:

* Reduce unnecessary network calls
* Reduce unnecessary network hops
* Keep payloads efficient
* Avoid excessive synchronous dependencies
* Place frequently accessed data closer to where it is needed

---

## 7. Persistent Communication

The request-response model works extremely well when the client occasionally asks for something.

But some applications require **continuous or real-time communication**.

Examples:

* Chat applications
* Collaborative editing
* Online gaming
* Live dashboards
* Real-time notifications

Repeatedly creating independent requests can be inefficient for these use cases.

Instead, technologies such as **WebSockets** can maintain a persistent connection:

```text
Client ═════════════════ Server
        persistent
        connection
```

Both sides can communicate over the established connection.

For example:

```text
Client ←────────────→ Server
       message
       notification
       update
       event
```

### Architectural distinction

**Request-response:**

> "I ask when I need something."

**Persistent connection:**

> "We maintain a communication channel so either side can communicate when necessary."

The choice depends on the application's requirements.

---

## 8. Synchronous Communication

In **synchronous communication**, the caller waits for the operation to complete.

```text
Client
  │
  │ Request
  ▼
Server
  │
  │ processing
  │
  ▼
Response
  │
  ▼
Client continues
```

For example:

```text
Client → Create Order API
           │
           │ process order
           │
           ▼
        Response
           │
           ▼
Client continues
```

The client needs the result before proceeding.

### Advantages

* Simple to understand
* Easy to reason about
* Immediate result
* Straightforward request-response flow

### Disadvantages

* Caller waits for the response
* Slow downstream services directly affect the caller
* Long-running operations can increase latency
* Failures in downstream dependencies can propagate upstream

Synchronous communication is common for operations where the user needs an immediate result.

---

## 9. Asynchronous Communication

In **asynchronous communication**, the caller does not need to wait for the work to finish.

```text
Client
  │
  │ Request
  ▼
Service
  │
  │ accept work
  ▼
Response immediately
  │
  ▼
Client continues

        ...later...

Background processing
```

A common architecture is:

```text
Client
   ↓
Order Service
   ↓
Message Queue
   ↓
Worker
   ↓
Process Order
```

The client doesn't have to wait for the entire operation.

The result might later be communicated through:

* Events
* Messages
* Callbacks
* Notifications
* Persistent connections

### Example

Suppose a user uploads a large video.

Instead of:

```text
User
 ↓
Upload
 ↓
Server processes video for 10 minutes
 ↓
Response
```

the system could do:

```text
User
 ↓
Upload
 ↓
Server
 ↓
Queue
 ↓
"Upload accepted"
 ↓
User continues

Later:

Queue
 ↓
Worker
 ↓
Video processing
```

This is useful for long-running or background operations.

---

## 10. Synchronous vs Asynchronous

Neither model is universally better.

| Synchronous                                   | Asynchronous                    |
| --------------------------------------------- | ------------------------------- |
| Caller waits                                  | Caller doesn't need to wait     |
| Simpler                                       | More complex                    |
| Immediate result                              | Result may arrive later         |
| Good for interactive operations               | Good for background work        |
| Strong dependency between caller and receiver | Looser coupling                 |
| Slow downstream service affects caller        | Work can continue independently |

In real systems, both are often used together.

For example:

```text
User
 ↓
Order API             ← synchronous
 ↓
Create Order
 ↓
Message Queue         ← asynchronous
 ↓
Payment / Email / Analytics
```

The user gets an immediate response for the important operation, while secondary work happens asynchronously.

---

## 11. Stateless Servers

A **stateless server** does not depend on information stored locally from previous requests.

Each request contains everything the server needs to process it, or the required state is stored in an external system.

For example:

```text
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
```

Any server can handle any request.

```text
             Load Balancer
            /      |      \
           ↓       ↓       ↓
       Server A Server B Server C
```

This makes horizontal scaling easier.

If Server A fails:

```text
             Load Balancer
              /        \
             ↓          ↓
         Server B    Server C
```

requests can continue being handled by the remaining servers.

---

## 12. Stateful Servers

A **stateful server** maintains information about previous interactions locally or depends on a particular ongoing session.

For example:

```text
User
  ↓
Server A
  │
  └── stores user's session locally
```

If the next request goes to Server B:

```text
User
  ↓
Server B
  ↓
"I don't have your session."
```

This creates additional complexity.

Stateful systems may require mechanisms such as:

* Session affinity / sticky sessions
* Session replication
* Distributed session stores
* State synchronization

---

## 13. Stateless vs Stateful Servers

One of the important architectural decisions in distributed systems is determining **where application state lives**.

The key question is:

> **Does the server need to remember information from previous requests in order to process a new request?**

This leads to two broad approaches:

* **Stateless servers**
* **Stateful servers**

---

## Stateless Servers

A stateless server does **not depend on state stored locally from previous requests**.

Each request contains the information required to process it, or the required state is stored in an external/shared system.

```text
                    Load Balancer
                   /      |      \
                  ↓       ↓       ↓
              Server A Server B Server C
```

Any server can handle any request.

For example:

```text
Request 1 → Server A
Request 2 → Server C
Request 3 → Server B
```

This works because Server B does not need to know that Server A handled Request 1.

### Real-world example: Product browsing

Imagine browsing products on an e-commerce website.

```text
GET /products
        ↓
    Server A

GET /products/123
        ↓
    Server C

GET /products/456
        ↓
    Server B
```

The servers don't need to remember the previous request in their local memory.

They can retrieve any required information from a shared database or cache.

### Why stateless servers are useful

Stateless servers make **horizontal scaling** much easier.

If traffic increases:

```text
              Load Balancer
             /      |      \
            ↓       ↓       ↓
         Server A Server B Server C
                              +
                          Server D
```

We can simply add more servers.

If Server A fails:

```text
Server A ❌
```

the load balancer can send requests to the remaining servers.

This makes stateless architectures particularly useful for:

* REST APIs
* Web applications
* Microservices
* Product/search APIs
* CRUD services

---

## Stateful Servers

A stateful server **maintains information about previous interactions**.

The server needs that state to continue processing future requests.

For example:

```text
User
  ↓
Server A
  ↓
User's session/state
```

The state might include:

* Active session
* Connection information
* Current game state
* Ongoing collaboration session
* Other context required across requests

### Real-world example: Online multiplayer game

Imagine you're playing an online game.

The server may need to maintain:

```text
Player position
Current game
Health
Other players
Game state
Active connection
```

The server needs this information to process what happens next.

```text
Player
  ↓
Game Server
  ↓
Current Game State
```

This is a naturally stateful interaction.

---

## Does Stateful Mean the Same Server Must Handle Every Request?

**No.**

This is an important distinction.

> **Stateful does not automatically mean "same server."**

The real question is:

> **Where is the state stored?**

There are two possibilities.

---

## State stored locally

```text
                    Load Balancer
                         │
                         ▼
                      Server A
                         │
                         ▼
                    User State
```

If the user's state exists only on Server A, subsequent requests may need to return to Server A.

```text
Request 1 → Server A
Request 2 → Server A
Request 3 → Server A
```

This can be achieved using **sticky sessions/session affinity**.

The problem is that Server A becomes important to that user's session.

If Server A fails:

```text
Server A ❌
```

the locally stored state may become unavailable unless it has been replicated.

---

## State stored externally

State can instead be stored in a shared system:

```text
              ┌── Server A
              │
Load Balancer ├── Server B ───→ Redis / Database
              │
              └── Server C
```

Now:

```text
Request 1 → Server A → Redis
Request 2 → Server C → Redis
Request 3 → Server B → Redis
```

All servers can access the same state.

Therefore, the user does **not** need to return to the same server.

---

## Stateless vs Stateful: The Core Difference

|                                         | Stateless                   | Stateful                                 |
| --------------------------------------- | --------------------------- | ---------------------------------------- |
| Remembers previous interaction locally? | No                          | Yes / depends on persistent state        |
| Can any server handle the request?      | Usually yes                 | Depends on where state is stored         |
| Horizontal scaling                      | Easier                      | More complex                             |
| Failover                                | Easier                      | More complicated if state is local       |
| Load balancing                          | Straightforward             | May require session affinity             |
| State location                          | External/shared if required | Local or external                        |
| Typical examples                        | REST APIs, CRUD services    | Games, WebSocket sessions, collaboration |

---

## Why Stateless Servers Are Preferred When Possible

Consider:

```text
                  Load Balancer
                 /      |      \
                ↓       ↓       ↓
            Server A Server B Server C
```

If the application servers are stateless, we can freely distribute requests.

```text
User 1 → Server A
User 2 → Server B
User 3 → Server C
User 4 → Server A
User 5 → Server C
```

If traffic increases, we can add more servers.

If a server fails, requests can be redirected elsewhere.

This is why large-scale architectures generally try to keep the **application layer stateless whenever practical**.

If state is required, it can often be moved to dedicated systems:

```text
              Application Servers
             /        |        \
            ↓         ↓         ↓
        Server A  Server B  Server C
             \        |        /
              \       |       /
                Redis / DB
```

This separates:

> **Processing from state.**

---

## When Stateful Architecture Makes Sense

Stateless isn't always better.

Some applications naturally require continuous state or connections.

Examples:

### Online gaming

```text
Player
  ↓
Game Server
  ↓
Current game state
```

### Real-time chat

```text
Client ═════════ Server
       WebSocket
       connection
```

The server needs to maintain information about the active connection.

### Collaborative editing

```text
User A ─┐
User B ─┼──→ Collaboration Server
User C ─┘          ↓
              Document State
```

The server needs to coordinate the ongoing collaboration session.

In these cases, statefulness can be an intentional architectural choice rather than a problem to eliminate.

---

## The Important Mental Model

Don't memorize:

> ❌ Stateful = same server
> ❌ Stateless = no data

Instead remember:

> **Stateless:** The server does not depend on locally retained state from previous requests.

> **Stateful:** The system maintains state across interactions and that state matters when processing future requests.

Then ask:

> **Where does the state live?**

```text
Stateful
   │
   ├── State stored locally
   │       ↓
   │   Same server may be required
   │
   └── State stored externally
           ↓
       Any server may handle request
```

This distinction becomes extremely important when we later discuss **load balancing, horizontal scaling, sessions, caching, distributed systems, and high availability**.

### Core takeaway

> **Statelessness is primarily about making application servers interchangeable. Stateful systems introduce dependencies on persistent state, and the location of that state determines how easily the system can scale and fail over.**

---

## 14. A System Can Be Both Client and Server

"Client" and "server" describe a **role in a particular interaction**, not a permanent identity.

For example:

```text
User
 ↓
Order Service
```

Here, the Order Service is the **server**.

But if the Order Service needs customer information:

```text
Order Service
      ↓
Customer Service
```

the Order Service becomes a **client**, while Customer Service becomes the **server**.

Therefore:

> **A component can be a client in one interaction and a server in another.**

This is extremely important in microservices.

```text
User
 ↓
API Service
 ↓
Order Service
 ↓
Payment Service
 ↓
Database
```

Different components play different client/server roles depending on the communication occurring at that moment.

---

## 15. Client-Server Model in Modern Architectures

The client-server model remains the foundation even when architectures become much more complicated.

### Traditional web application

```text
Browser → Web Server
```

### API-based application

```text
Mobile App → REST API
```

### Microservices

```text
Service A → Service B → Service C
```

### Database communication

```text
Application → Database
```

The application acts as a **client** of the database.

### Real-time application

```text
Client ═════════ Server
       WebSocket
```

These may look like different architectures, but the underlying idea remains:

> **One component requests a service from another component over a network.**

---

## 16. Putting Everything Together

We can now connect the networking concepts learned so far:

```text
                         User
                           │
                           ▼
                          DNS
                           │
                     resolves name
                           │
                           ▼
                  Public IP / Endpoint
                           │
                           ▼
                  Reverse Proxy /
                   Load Balancer
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
          Server A      Server B      Server C
             │             │             │
             └─────────────┼─────────────┘
                           ▼
                     Cache / DB
```

The responsibilities are different:

**DNS**

> "Where can I find this service?"

**Load Balancer / Reverse Proxy**

> "Which backend should handle this request?"

**Application Server**

> "What should I do with this request?"

**Database**

> "What data do I need to store or retrieve?"

This separation of responsibilities is the foundation for building larger distributed systems.

---

## 17. Key Takeaways

1. The **client-server model** separates requesters from providers of services.

2. The three fundamental components are:

```text
Client + Network + Server
```

3. The most common interaction is **request-response**.

4. Persistent connections such as **WebSockets** are useful when continuous real-time communication is required.

5. **Synchronous communication** means the caller waits for the operation/result.

6. **Asynchronous communication** allows the caller to continue without waiting for the entire operation.

7. **Stateless servers** don't depend on locally stored state from previous requests, making horizontal scaling and failover easier.

8. **Stateful servers** maintain context across requests and therefore introduce additional scaling and failover considerations.

9. A component can be both a **client and a server**, depending on the interaction.

10. Network communication introduces **latency, resource consumption, and potential failure points**, so communication itself must be considered when designing distributed systems.

> **The client-server model is the fundamental communication pattern underlying websites, APIs, databases, and microservices: one component requests a service, another provides it, and the network connects them.**
