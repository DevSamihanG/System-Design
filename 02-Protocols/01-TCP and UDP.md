# TCP and UDP

## 1. What is TCP?

**TCP (Transmission Control Protocol)** is a **reliable, connection-oriented transport protocol**.

It provides applications with a dependable communication channel over an unreliable network.

Networks can lose, duplicate, delay, or reorder packets. TCP hides much of this complexity from the application by providing:

* Reliable delivery
* Ordered delivery
* Error detection
* Retransmission of lost data
* Acknowledgments
* Connection management

### TCP connection

Before sending application data, TCP establishes a connection using the **three-way handshake**:

```text
Client                  Server
  | ---- SYN ----------> |
  | <--- SYN + ACK ----- |
  | ---- ACK ----------> |
  |                      |
  | === Data transfer ===|
```

This introduces some overhead and latency, but establishes a reliable communication channel.

### How TCP provides reliability

TCP keeps track of transmitted data using mechanisms such as:

* **Sequence numbers** → identify the position of data
* **Acknowledgments (ACKs)** → confirm received data
* **Retransmission** → resend lost data
* **Ordering** → reconstruct data in the correct sequence

For example:

```text
Sender:   A → B → C → D
                    ↓
Network:  A → B → X → D     (C lost)

TCP detects that C is missing
        ↓
Retransmits C
        ↓
Receiver gets: A → B → C → D
```

The application ultimately sees the correct ordered data rather than having to deal with packet loss or reordering itself.

Yes. Let's slow down here, because **the TCP three-way handshake is one of those things where memorizing SYN → SYN-ACK → ACK is useless unless you understand what the three messages are actually accomplishing.**

Forget system design for a moment. Let's understand the idea first.

## Imagine a phone call

You want to call me.

You don't immediately start saying:

> "Hey, here's all my data..."

First, you establish that we're both ready to communicate.

TCP does something similar.

### Step 1 — Client: SYN

Your computer says:

> **"Hey server, I want to establish a connection."**

This is the **SYN** message.

```text
Client                         Server
  |                              |
  | -------- SYN --------------> |
  |                              |
```

Think:

**SYN = "Can we start talking?"**

---

### Step 2 — Server: SYN + ACK

The server responds:

> **"Yes, I heard you, and I'm also ready to talk."**

This contains two things:

* **SYN** → "I want to establish communication with you too."
* **ACK** → "I received your request."

```text
Client                         Server
  |                              |
  | -------- SYN --------------> |
  |                              |
  | <------ SYN + ACK ---------- |
  |                              |
```

Think:

**SYN = "I'm ready."**

**ACK = "I heard you."**

---

### Step 3 — Client: ACK

Now the client says:

> **"Got your response. We're good to go."**

```text
Client                         Server
  |                              |
  | -------- SYN --------------> |
  |                              |
  | <------ SYN + ACK ---------- |
  |                              |
  | -------- ACK --------------> |
  |                              |
```

Now both sides know:

> **"We have established a connection and can start exchanging application data."**

---

## So why THREE messages?

This is the part that's actually worth understanding.

You might ask:

> "If the server already said 'yes' in step 2, why does the client need to send another ACK?"

Because **both sides need confirmation that communication works in both directions.**

Think about it:

### After Step 1

Server knows:

> Client → Server communication works.

But the client doesn't yet know whether the server received the SYN.

### After Step 2

Client receives:

> Server → Client communication works.

Now the client knows the server received its SYN and is ready.

But the server still needs confirmation that the client received **its** response.

### After Step 3

Server receives the ACK.

Now:

> Client ↔ Server communication has been confirmed.

That's the purpose of the third message.

---

## A very simple analogy

Imagine two people with walkie-talkies.

### Person A

> "Can you hear me?"

**SYN**

### Person B

> "Yes, I can hear you. Can you hear me?"

**SYN + ACK**

### Person A

> "Yes, I can hear you."

**ACK**

Now they start talking.

That's the three-way handshake.

---

## What happens AFTER the handshake?

This is important.

The handshake **is not the actual data exchange**.

It is the setup.

```text
             TCP CONNECTION SETUP

Client                         Server
  |                              |
  | -------- SYN --------------> |
  | <------ SYN + ACK ---------- |
  | -------- ACK --------------> |
  |                              |
  |       Connection ready       |
  |                              |
  | ======= DATA ===============>|
  | <======= DATA ============== |
```

For example, after this handshake, your browser can send something like:

```http
GET /products/123 HTTP/1.1
Host: amazon.com
```

TCP's job is then to make sure the underlying data is transported reliably.

---

## And this connects directly to what we just learned

Remember our stack:

```text
HTTP
 ↓
TCP
 ↓
IP
 ↓
Network
```

Suppose you open:

```text
https://amazon.com/products
```

Very simplified:

### 1. DNS

```text
amazon.com
     ↓
IP address
```

### 2. TCP

Your machine establishes a TCP connection with the destination:

```text
SYN
   ↓
SYN-ACK
   ↓
ACK
```

### 3. HTTP

Now the application can send:

```text
GET /products
```

So the handshake happens **before the HTTP data is exchanged** in a traditional HTTP-over-TCP connection.

---

## One last thing: what does "connection-oriented" actually mean?

Now the phrase should make much more sense.

TCP is **connection-oriented** because:

> Before exchanging application data, the two endpoints establish and maintain a connection with each other.

UDP doesn't do this.

With UDP, conceptually:

```text
Client --------------------> Server
          DATA
```

No:

```text
SYN
SYN-ACK
ACK
```

The client can simply send a datagram.

That's one reason UDP has less setup overhead.

---

### Your mental model should be:

**TCP:**

> "Let's establish that we can communicate → then I'll reliably deliver the data."

**UDP:**

> "Here's the data → send it."

Once this clicks, the three-way handshake becomes much less mysterious.


---

## 2. What is UDP?

**UDP (User Datagram Protocol)** is a **connectionless transport protocol** designed for low overhead and low latency.

Unlike TCP, UDP does not establish a connection or guarantee delivery.

It essentially says:

> "Here is the data. Send it as quickly as possible."

UDP does **not** inherently provide:

* Guaranteed delivery
* Retransmission
* Ordering
* Acknowledgments
* Connection establishment

Therefore, packets may be:

* Lost
* Duplicated
* Delayed
* Received out of order

If reliability is required, the **application itself** must implement the necessary mechanisms.

---

## 3. TCP vs UDP — Core Difference

The fundamental difference is the **trade-off between reliability and latency**.

|                 | TCP                 | UDP                             |
| --------------- | ------------------- | ------------------------------- |
| Connection      | Connection-oriented | Connectionless                  |
| Reliability     | Reliable            | No guarantee                    |
| Ordering        | Guaranteed          | Not guaranteed                  |
| Retransmission  | Yes                 | No                              |
| Acknowledgments | Yes                 | No                              |
| Handshake       | Yes                 | No                              |
| Overhead        | Higher              | Lower                           |
| Latency         | Generally higher    | Generally lower                 |
| Best for        | Correctness         | Speed / real-time communication |

### Simple mental model

**TCP:**

> "I need to make sure everything arrives correctly."

**UDP:**

> "I need to get the latest information there quickly; losing an occasional packet is acceptable."

---

## 4. When do we use TCP?

Use TCP when **losing or corrupting data is unacceptable**.

Common examples:

* Web applications
* HTTP/HTTPS communication
* REST APIs
* File transfers
* Email
* Database communication
* Payment transactions

### Example: Payment

Suppose you are transferring ₹10,000.

You cannot say:

> "The payment packet was lost, but that's okay. Let's just continue."

The transaction needs reliable and correct communication.

Therefore, TCP's reliability is worth the additional overhead.

---

## 5. When do we use UDP?

Use UDP when **low latency is more important than guaranteed delivery**.

Common examples:

* Online gaming
* Voice calls / VoIP
* Real-time communication
* DNS
* Some video/audio streaming scenarios
* Real-time market data

### Example: Online game

Imagine you are playing a multiplayer game.

Your character's position is:

```text
10,20
```

Then:

```text
10,21
10,22
10,23
10,24
```

Suppose the packet containing `10,22` is lost.

By the time the system notices the loss, `10,23` and `10,24` may already have arrived.

Retransmitting the old `10,22` could actually make things worse because the information is now outdated.

It's better to use the latest position immediately.

This is why **latency can matter more than perfect delivery** in real-time applications.

---

## 6. The Architectural Trade-off

The important system-design lesson isn't:

> TCP is better than UDP.

or:

> UDP is faster than TCP, so always use UDP.

Instead:

> **Choose the transport protocol based on the value of the data and how sensitive the application is to latency.**

Consider the age of information:

```text
Bank transaction
     ↓
Still valuable after 2 seconds
     ↓
Must arrive correctly
     ↓
TCP
```

versus:

```text
Voice packet
     ↓
After 2 seconds → already outdated
     ↓
Retransmitting it has little value
     ↓
UDP
```

This is the key architectural reasoning.

---

## 7. TCP/UDP in the Networking Stack

A useful mental model for what we've learned so far:

```text
Application
   ↓
HTTP / DNS / etc.
   ↓
TCP or UDP
   ↓
IP (IPv4 / IPv6)
   ↓
Network
```

For example, a typical web request conceptually looks like:

```text
Browser
   ↓
HTTP request
   ↓
TCP
   ↓
IPv4 / IPv6
   ↓
Network
   ↓
Server
```

The layers have different responsibilities:

* **HTTP** → defines how the application communicates
* **TCP** → provides reliable transport
* **IP** → provides addressing and routing between networks

This distinction will become increasingly useful as we move through system design.

---

## 8. One-line Cheat Sheet

> **TCP:** Reliable, ordered, connection-oriented communication; use when correctness matters.

> **UDP:** Connectionless, low-overhead communication; use when low latency matters more than guaranteed delivery.

### The easiest way to remember

**TCP = "Did everything arrive correctly?"**

**UDP = "Can I get the data there quickly?"**

---
## Q: How do they link up with our architecture

### Now, your TCP/UDP confusion is actually very normal

I think I know exactly where the confusion is.

You're probably thinking:

> "Okay, I understand TCP and UDP individually. But where do I actually *use* them when designing a system? Do I put TCP somewhere in my architecture? Do I choose TCP instead of a load balancer? Where does this thing actually fit?"

The answer is:

## TCP and UDP are much lower-level than the components we've been discussing.

Think about the architecture we've built so far:

```text
                    USER
                      |
                      v
                     DNS
                      |
                      v
                    CDN
                      |
                      v
               Reverse Proxy
                      |
                      v
                Load Balancer
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Server 1    Server 2    Server 3
          |           |           |
          +-----------+-----------+
                      |
                      v
                API Gateway
                      |
                      v
                Backend Services
                      |
                      v
                   Database
```

These are **architectural components**.

TCP/UDP are underneath this.

A simplified view is:

```text
Your application
       |
      HTTP
       |
    TCP / UDP
       |
      IP
       |
    Network
```

So TCP isn't normally something you look at and say:

> "Let me add a TCP component to my architecture."

Instead, you are usually choosing **how communication happens underneath your applications and infrastructure**.

---

## Here's a real example

Suppose you're designing an Amazon-like application.

A user opens:

```text
https://amazon.com/products/123
```

You already know the high-level journey:

```text
Browser
   |
   | DNS
   v
Amazon infrastructure
   |
   v
CDN / Reverse Proxy / Load Balancer
   |
   v
Application Server
   |
   v
Product Service
   |
   v
Database
```

Now underneath those communications, **TCP is involved in the typical HTTP/HTTPS case**.

Conceptually:

```text
Browser
   |
   | HTTP request
   | over TCP
   v
Server
```

Then:

```text
Application Server
   |
   | HTTP/API request
   | over TCP
   v
Product Service
```

And:

```text
Product Service
   |
   | Database protocol
   | over TCP
   v
Database
```

You didn't necessarily sit down and manually implement TCP.

The networking stack and the software you're using handle it.

But **your architectural choice of communication protocol can depend on TCP/UDP characteristics.**

---

## Q: So how important are TCP and UDP?

### Very important for understanding system design.

But you **don't need to become a TCP networking expert** for system design.

You need to understand the architectural question:

> **"What kind of communication does this part of my system require?"**

And then understand the trade-off.

For example:

### Payment service

```text
Payment Service
      |
      | "I absolutely need this data
      |  to arrive correctly."
      v
     TCP
```

### Multiplayer game

```text
Game Client
      |
      | "Give me the latest position
      |  as quickly as possible."
      v
     UDP
```

That's the level of understanding you need **at this stage**.

---

## Here's an even better way to connect everything

You've now learned several layers, and this is where things start coming together.

Imagine you're building a large application.

### DNS answers:

> **"Where should I go?"**

```text
amazon.com
     ↓
IP address
```

### IP answers:

> **"Which network/device should this packet go toward?"**

```text
IP address
     ↓
destination
```

### TCP/UDP answers:

> **"How should the data be transported?"**

```text
TCP → reliable
UDP → low-latency
```

### HTTP answers:

> **"What are we actually communicating at the application level?"**

```text
GET /products/123
```

### Reverse proxy answers:

> **"Let me stand in front of your backend."**

```text
Internet
   ↓
Reverse Proxy
   ↓
Backend
```

### Load balancer answers:

> **"Which backend server should handle this request?"**

```text
             → Server 1
LB →         → Server 2
             → Server 3
```

### API Gateway answers:

> **"Let me centrally manage API traffic and cross-cutting concerns."**

```text
Client
  ↓
API Gateway
  ↓
Services
```

### CDN answers:

> **"Can I serve this content closer to the user instead of making them reach the origin?"**

```text
User → Edge → Content
```

Now you can see that these aren't competing technologies.

They're solving **different problems at different levels**.

---

## One important correction about UDP

There's one thing I would slightly adjust from the course.

The statement:

> "UDP is used for video streaming"

is **too broad**.

Modern video streaming can use different transport technologies depending on the system. Traditional streaming and real-time media aren't all built the same way.

Similarly, DNS traditionally uses **UDP for many queries**, but DNS can also use TCP in certain circumstances.

So don't memorize:

> "Video = UDP, web = TCP."

Instead memorize:

> **Choose based on the communication requirements.**

If the application needs reliable, ordered delivery → TCP is a natural fit.

If minimizing latency and avoiding retransmission overhead is more important → UDP may be appropriate.

---

## And this is how deep I recommend you go

For your **system design repository**, I'd consider this enough for now:

### Must know

* TCP vs UDP
* Connection-oriented vs connectionless
* TCP three-way handshake
* TCP reliability: ACK, sequence numbers, retransmission, ordering
* Why TCP has more overhead
* Why UDP has lower overhead
* Real-world use cases
* Reliability vs latency trade-off
* Where TCP/UDP sit relative to HTTP and IP

### Don't go deep into yet

You don't need to start studying:

* TCP congestion-control algorithms in detail
* TCP window scaling
* Slow start
* Fast retransmit
* TCP Tahoe/Reno/CUBIC
* Packet-level TCP debugging
* UDP internals
* Kernel networking implementation

Those are useful for **network engineering**, but they're not necessary for the system-design foundation we're building right now.

---

## The mental model I want you to retain

Think of your system as a stack:

```text
┌──────────────────────────────┐
│       Application            │
│   APIs / Services / Apps     │
├──────────────────────────────┤
│           HTTP               │
├──────────────────────────────┤
│       TCP or UDP             │
│    How data is transported   │
├──────────────────────────────┤
│        IP (IPv4/IPv6)        │
│    Addressing + routing      │
├──────────────────────────────┤
│          Network             │
└──────────────────────────────┘
```

And then things like **DNS, CDN, reverse proxy, load balancer, and API gateway** operate around/above this communication infrastructure to solve architectural problems.

So yes — **you understood TCP/UDP, but you hadn't yet connected them to the architecture.** That's the missing piece.

And honestly, that connection is more valuable for you right now than learning another 20 TCP facts.
