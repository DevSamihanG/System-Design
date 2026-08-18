# DNS (Domain Name System)

## 1. What is DNS?

DNS (Domain Name System) is a distributed naming system that translates
human-readable domain names into IP addresses.

Humans use names because they are easier to remember:

    amazon.com
    google.com

Computers communicate with each other over networks using network addresses,
such as IP addresses:

    93.184.216.34

DNS provides the mapping between the two:

    amazon.com
        ↓
       DNS
        ↓
    93.184.216.34

This allows users to access services using meaningful domain names without
having to know the underlying IP address.

The important idea is that DNS provides an abstraction between the name a user
knows and the network address used to reach the actual infrastructure.

For example, a user can access:

    https://amazon.com

without knowing which IP address currently serves the application.

The infrastructure behind the domain can change over time:

- Servers can be replaced
- IP addresses can change
- Load balancers can change
- Traffic can move between regions
- New servers can be added
- Infrastructure can scale horizontally

The user can continue using the same domain name.

Therefore:

    Human
      ↓
    amazon.com
      ↓
    DNS
      ↓
    IP address
      ↓
    Network
      ↓
    Destination

 DNS is essentially a naming and discovery layer that hides the complexity of
 the underlying network infrastructure.
---

## 2. Why DNS matters in System Design

DNS is more than a name-to-IP lookup mechanism.

At large scale, it can participate in:

- Traffic distribution
- Global routing
- Failover
- CDN integration
- Availability
- Performance
- Service discovery

A useful way to think about DNS is:

> DNS provides a stable name while allowing the infrastructure behind that name to change.

This abstraction is particularly important in distributed systems, where applications
may span multiple servers, data centers, regions, and cloud environments.

---

## 3. DNS is a Distributed Hierarchy

DNS is not a single centralized server containing every domain on the Internet.

It is a distributed hierarchy consisting of multiple levels:

    Root DNS
        ↓
    TLD DNS
        ↓
    Authoritative DNS
        ↓
    DNS Record

For example, for:

    amazon.com

the hierarchy is conceptually:

    Root
      ↓
    .com TLD
      ↓
    Authoritative DNS for amazon.com
      ↓
    DNS record

Each level is responsible for a particular part of the lookup process.

This delegation is one of the reasons DNS can scale globally.

---

## 4. Types of DNS Servers

### 4.1 Recursive DNS Resolver

The recursive resolver performs DNS resolution on behalf of the client.

The client essentially asks:

    "What is the IP address for amazon.com?"

The resolver either:

1. Returns an answer from its cache, or
2. Queries the DNS hierarchy to find the answer.

The recursive resolver is therefore the component that does the work of navigating
the DNS hierarchy.

---

### 4.2 Root DNS Server

The root is the highest level of the DNS hierarchy.

The root does not normally provide the final IP address for `amazon.com`.

Instead, it knows which TLD servers are responsible for different top-level domains.

For example:

    amazon.com
          ↓
        .com
          ↓
    .com TLD servers

The resolver asks the root:

    "Who handles .com?"

The root directs it toward the appropriate TLD servers.

---

### 4.3 TLD DNS Server

TLD stands for Top-Level Domain.

Examples:

    .com
    .org
    .net
    .in

For:

    amazon.com

the TLD is:

    .com

The resolver asks the `.com` TLD server:

    "Who is responsible for amazon.com?"

The TLD server provides information about the authoritative DNS servers
responsible for that domain.

---

### 4.4 Authoritative DNS Server

The authoritative DNS server is the source of truth for a domain's DNS records.

It contains the actual records for the domain.

Conceptually:

    amazon.com → IP address

The resolver eventually asks the authoritative server for the record and receives
the answer.

---

## 5. Complete DNS Resolution Flow

Suppose a user enters:

    https://amazon.com/

into a browser.

The simplified process is:

    Browser
       ↓
    Browser DNS cache
       ↓
    OS DNS cache
       ↓
    Recursive DNS resolver
       ↓
    Root DNS
       ↓
    .com TLD DNS
       ↓
    Authoritative DNS
       ↓
    IP address
       ↓
    Browser

However, the entire hierarchy is not necessarily contacted every time.

Caching can stop the process much earlier.

---

### Step 1: Browser Cache

The browser first checks whether it already has a valid DNS answer for
`amazon.com`.

If it does:

    Cached IP
       ↓
    Continue with connection

No external DNS lookup is necessary.

---

### Step 2: Operating System Cache

If the browser does not have the answer, the operating system may have it cached.

    Browser
       ↓
    OS DNS cache

If the OS has a valid answer, the browser can use it.

---

### Step 3: Recursive Resolver

If the answer is not available locally, the query reaches the recursive DNS resolver.

The resolver first checks its own cache.

If it has:

    amazon.com → IP

it can immediately return the answer.

If not, it begins querying the DNS hierarchy.

---

### Step 4: Root DNS

The recursive resolver asks the root:

    "Who handles .com?"

The root responds with information about the `.com` TLD servers.

---

### Step 5: .com TLD DNS

The resolver asks the `.com` TLD server:

    "Who handles amazon.com?"

The TLD server responds with information about the authoritative DNS servers
for `amazon.com`.

---

### Step 6: Authoritative DNS

The resolver asks the authoritative DNS server:

    "What DNS record do you have for amazon.com?"

The authoritative server returns the appropriate DNS record.

Conceptually:

    amazon.com → IP address

---

### Step 7: Response Returns

The answer travels back:

    Authoritative DNS
          ↓
    Recursive Resolver
          ↓
    Client

The recursive resolver can cache the answer before returning it to the client.

---

## 6. DNS Caching

DNS would be unnecessarily slow and expensive if every lookup had to travel through
the entire hierarchy.

Caching exists at multiple layers:

    Browser cache
         ↓
    OS cache
         ↓
    Recursive resolver cache
         ↓
    DNS hierarchy

A lookup stops as soon as a valid cached answer is found.

For example:

    Browser
       ↓
    Cached IP

means that the browser does not need to contact the operating system or DNS resolver.

Similarly:

    Browser
       ↓
    OS
       ↓
    Recursive resolver
       ↓
    Cached IP

means the root, TLD, and authoritative servers are not contacted.

Caching therefore:

- Reduces latency
- Reduces DNS traffic
- Reduces load on DNS infrastructure
- Improves scalability

---

## 7. TTL (Time To Live)

DNS records have a TTL that determines how long a response can generally remain
cached.

For example:

    amazon.com → IP
    TTL = 300 seconds

A longer TTL means more caching.

    Longer TTL
        ↓
    Fewer DNS queries
        ↓
    Lower DNS traffic
        ↓
    Better performance

However, changes take longer to propagate through caches.

A shorter TTL provides faster visibility of changes but causes more DNS queries.

Therefore:

> DNS TTL is a trade-off between performance and freshness.

TTL becomes particularly important during:

- Infrastructure migrations
- Failovers
- Traffic-routing changes
- DNS changes

---

## 8. DNS Does Not Fetch the Webpage

This distinction is extremely important.

DNS answers:

> "Where can I find this hostname?"

It does NOT answer:

> "Give me the webpage."

For example:

    amazon.com
         ↓
        DNS
         ↓
    IP address

At this point, DNS has finished its job.

The browser can now communicate with the destination.

---

## 9. What Happens After DNS Returns the IP?

Suppose DNS returns:

    amazon.com → IP address

The browser now knows where to send the request.

Because the URL uses HTTPS:

    https://amazon.com/

the browser establishes the necessary network and secure communication with
the destination.

Once communication is established, the browser sends an HTTP request.

For example:

    GET / HTTP/1.1
    Host: amazon.com

The important distinction is:

    DNS
      ↓
    "Where is amazon.com?"

    HTTP
      ↓
    "What resource do I want?"

---

## 10. Domain Name vs URL Path

Consider:

    https://amazon.com/orders

The URL contains:

    https://amazon.com/orders
    └──┬──┘ └────┬────┘ └───┬───┘
      │          │           │
    Protocol   Hostname      Path

DNS resolves only:

    amazon.com

It does not resolve:

    amazon.com/orders

The browser can therefore use the same DNS result for:

    https://amazon.com/
    https://amazon.com/orders
    https://amazon.com/cart
    https://amazon.com/products

The HTTP request specifies which resource is required:

    GET /
    GET /orders
    GET /cart
    GET /products

Therefore:

> DNS identifies the destination host; HTTP identifies the resource being requested.

---

## 11. Where Does the HTTP Request Go?

The IP returned by DNS does not necessarily belong directly to an application server.

In a large-scale system, it may point toward infrastructure such as:

- CDN
- Load balancer
- Reverse proxy
- API gateway

A simplified architecture is:

    Browser
       ↓
    Public IP
       ↓
    Load Balancer / Reverse Proxy
       ↓
    Application Server

This allows the user-facing endpoint to remain stable while the infrastructure
behind it changes.

For example:

    GET /orders
         ↓
    Load Balancer
         ↓
    Application Server 3

The user does not need to know which application server processes the request.

---

## 12. Application Processing

The application server receives the HTTP request.

For example:

    GET /orders

The application determines what needs to happen to produce the response.

A dynamic application may need to communicate with other components:

    Application Server
         ├── Cache
         ├── Database
         ├── Other Services
         └── External Services

For example:

    User
      ↓
    Application Server
      ↓
    Order Service
      ↓
    Database
      ↓
    Order information

The application then constructs an HTTP response.

---

## 13. HTTP Response

The server sends a response back to the browser.

For example:

    HTTP/1.1 200 OK
    Content-Type: text/html

followed by the requested content.

For a webpage, that content may contain HTML:

    <html>
        ...
    </html>

The response travels back through the network to the browser.

---

## 14. Browser Rendering

Receiving the initial HTML does not necessarily mean the browser is finished.

HTML may reference additional resources:

    HTML
      ├── CSS
      ├── JavaScript
      ├── Images
      ├── Fonts
      └── Other resources

The browser may therefore make additional HTTP requests:

    Browser
       ├── GET /
       │     ↓
       │    HTML
       │
       ├── GET /style.css
       │     ↓
       │     CSS
       │
       ├── GET /app.js
       │     ↓
       │ JavaScript
       │
       └── GET /logo.png
             ↓
           Image

The browser uses these resources to construct and render the final webpage.

This is why opening one webpage can result in many network requests.

---

## 15. Complete Request Flow

A simplified end-to-end flow is:

    User
      ↓
    Browser
      ↓
    DNS resolution
      ↓
    IP address
      ↓
    Network connection
      ↓
    HTTP request
      ↓
    CDN / Load Balancer / Reverse Proxy
      ↓
    Application Server
      ↓
    Cache / Database / Other Services
      ↓
    HTTP response
      ↓
    HTML / CSS / JavaScript / Images
      ↓
    Browser
      ↓
    Rendered webpage

The important conceptual separation is:

    DNS
      ↓
    Finds where the service is

    HTTP
      ↓
    Specifies what the client wants

    Application
      ↓
    Determines how to produce the response

    Browser
      ↓
    Renders the response for the user

---

## 16. DNS in Large-Scale Architecture

At Internet scale, DNS can become an architectural tool.

## Traffic Distribution

DNS can direct users toward different infrastructure based on routing policies,
geography, or other factors.

For example:

    User in India
         ↓
        DNS
         ↓
    India region

    User in USA
         ↓
        DNS
         ↓
    USA region

---

## Failover

If one region becomes unavailable:

    DNS
     │
     ├── Region A → FAILED
     │
     └── Region B → HEALTHY

DNS-based routing can help direct traffic toward healthy infrastructure.

---

## CDN Integration

DNS can participate in directing users toward CDN infrastructure:

    User
      ↓
    DNS
      ↓
    Nearby CDN Edge
      ↓
    Content

The goal is to serve content closer to the user and reduce latency.

---

## 17. DNS and Availability

DNS is itself critical infrastructure.

An application may be completely healthy:

    Application → Healthy
    Database    → Healthy
    Servers     → Healthy

but if DNS is unavailable:

    DNS → Unavailable

users may still be unable to reach the application through its domain name.

Large-scale DNS infrastructure therefore requires:

- Redundancy
- Multiple servers
- Anycast
- Monitoring
- Traffic filtering
- Security mechanisms

DNS is also a target for attacks such as:

- DDoS
- DNS cache poisoning

---

## 18. DNS and System Design

DNS influences several system-design concerns.

### Scalability

Provides a stable naming layer while infrastructure changes and scales.

### Performance

Caching reduces lookup latency and DNS traffic.

### Availability

DNS can participate in failover and traffic routing.

### Global Architecture

DNS can help direct users toward different regions or CDN infrastructure.

### Security

DNS infrastructure must be protected because failure of DNS can make an
otherwise healthy application unreachable.

### Abstraction

Users interact with:

    amazon.com

rather than needing to know:

    Which server?
    Which IP?
    Which region?
    Which data center?

---

## 19. Important Clarification: DNS Is Not Always Queried

It is incorrect to say:

> Every request always goes to DNS first.

A DNS lookup may not occur if the answer is already cached.

For example:

    First request:

    Browser
       ↓
    DNS
       ↓
    IP
       ↓
    Server

Later:

    Browser
       ↓
    Cached IP
       ↓
    Server

Therefore:

> DNS resolution is part of establishing where a hostname points, but caching means an actual DNS lookup does not necessarily occur for every request.

---

## 20. IPv4, IPv6 and DNS

DNS itself is not IPv4.

They solve different problems.

### IPv4

Provides an addressing system using 32-bit addresses.

### IPv6

Provides an addressing system using 128-bit addresses.

### DNS

Maps human-readable names to network addresses.

Conceptually:

    amazon.com
        ↓
       DNS
        ↓
    IP address
        ↓
    IPv4 / IPv6 networking

DNS can therefore return records containing IPv4 or IPv6 addresses.

The important distinction is:

> **IP addressing answers "where?" at the network level, while DNS provides a human-friendly way to discover that address.**

---

## 21. Key Mental Model

The entire process can be remembered as:

    URL
     ↓
    DNS
     ↓
    IP address
     ↓
    Network connection
     ↓
    HTTP request
     ↓
    Load Balancer / Proxy / CDN
     ↓
    Application
     ↓
    Database / Cache / Services
     ↓
    HTTP response
     ↓
    Browser
     ↓
    Rendered webpage

For:

    https://amazon.com/orders

think:

    DNS:
    "Where is amazon.com?"

    HTTP:
    "I want /orders."

    Application:
    "I'll figure out what /orders means and retrieve the data."

    Browser:
    "I'll render the response for the user."

---

## 22. System Design Takeaways

- DNS is a **distributed hierarchical naming system**.
- DNS translates domain names into network addresses.
- A **recursive resolver** performs resolution on behalf of the client.
- The DNS hierarchy consists broadly of **root → TLD → authoritative DNS**.
- DNS uses extensive caching to achieve low latency and global scalability.
- **TTL** controls how long DNS responses can remain cached.
- DNS provides a stable abstraction over changing infrastructure.
- DNS does not fetch webpages; it helps the client discover where to connect.
- DNS resolves the hostname, not the URL path.
- After DNS resolution, the browser establishes communication and sends an HTTP request.
- The request may pass through CDNs, load balancers, reverse proxies, and gateways before reaching the application.
- The application may communicate with databases, caches, and other services.
- The server returns an HTTP response, which may cause the browser to request additional resources.
- One user action can therefore generate many network requests.
- At scale, DNS can participate in traffic routing, failover, CDN integration, and multi-region architecture.
- DNS itself must be designed for availability, resilience, performance, and security.

---

## 23. One Sentence to Remember

> **DNS gives the client the destination, networking gets it there, HTTP describes what is wanted, the application processes the request, and the browser renders the response.**

---

This is the style I would use for the repository going forward: **heading → concept → explanation → code/block diagrams → important distinctions → system-design implications → takeaways**, with the course material filtered into something that stands on its own.