---
title: "Moving from Stateful to Stateless: Scaling Your Web App with External Session Storage"
description: Scale your web app horizontally by moving from stateful memory to external session storage. Learn how sticky sessions bridge containerized legacy apps, and how Redis, NoSQL, or SQL support failover and auto-scaling.
publishDate: 2026-01-18
category: Scalability
tags:
  - Session
  - Scalability
  - Http
  - StickySessions
  - Containers
  - Kubernetes
  - Redis
  - NoSQL
  - SQL
  - WebApp
  - LoadBalancing
  - AutoScaling
heroImage: ../../assets/blog/moving-from-stateful-to-stateless-scaling-your-web-app-with-external-session-storage.png
heroAlt: Stateful vs Stateless illustration.
featured: false
draft: false
---

In a traditional web application, user sessions live in the local memory (RAM) or local disk of the server that handled the initial login. This stateful design is simple to build, but it blocks horizontal scaling: once you add a second server, it has no record of anyone who logged in on the first one.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant LB as Load Balancer (Round Robin)
    participant S1 as App Server A (RAM: Session #42)
    participant S2 as App Server B (RAM: Empty)

    User->>LB: POST /login
    LB->>S1: Route request 1
    S1-->>User: 200 OK (Set-Cookie: sid=42)

    User->>LB: GET /dashboard (Cookie: sid=42)
    LB->>S2: Route request 2
    S2-->>User: 401 Unauthorized (Session #42 not found!)
```

When you need to run multiple servers or containers behind a load balancer, you have two ways to handle sessions:

1. Keep in-memory sessions and use sticky sessions at the load balancer so each user stays pinned to the same container. This helps when containerizing legacy stateful apps that cannot be refactored right away.
2. Move session state out of application memory into an external data store so any container can serve any request.

---

## Option 1: Sticky Sessions for Containerized Legacy Apps

Many legacy monoliths keep session state in process memory or on local disk, including Java `HttpSession`, ASP.NET `InProc`, PHP file sessions under `/tmp`, and Express `MemoryStore`. Rewriting that layer takes time, yet teams still want to run multiple replicas in Docker, Kubernetes, or ECS behind a load balancer.

Sticky sessions (session affinity) solve this at the proxy or load balancer layer by routing every request from a given user session back to the container instance that created it.

```mermaid
flowchart LR
    U1["User A<br/>(Cookie: route=pod-1)"] --> LB["Load Balancer / Ingress<br/>(Affinity Router)"]
    U2["User B<br/>(Cookie: route=pod-2)"] --> LB

    LB -->|"Pinned to Pod 1"| P1["Container Pod 1<br/>RAM: User A Session"]
    LB -->|"Pinned to Pod 2"| P2["Container Pod 2<br/>RAM: User B Session"]
    LB -.->|"New Users Only"| P3["Container Pod 3<br/>RAM: Empty / Idle"]
```

### How Session Affinity Works

Load balancers typically implement stickiness in one of two ways:

1. Cookie-based affinity (recommended): On the first response, the load balancer either sets its own routing cookie (`AWSALB`, `INGRESSCOOKIE`, HAProxy `SERVERID`) or reads the application's session cookie (`JSESSIONID`) and maps it to a backend pod IP. Subsequent requests carrying that cookie skip round robin and go straight to the same container.
2. Source-IP hashing: The load balancer hashes the client IP address to pick a backend container. Avoid this for public web traffic: corporate NAT gateways, mobile networks switching between Wi-Fi and 5G, and CDNs change or mask client IPs, causing uneven load spikes and dropped sessions.

### Enabling Cookie Affinity in Kubernetes Ingress

With `ingress-nginx` on Kubernetes, annotations turn on cookie-based sticky sessions for a containerized legacy service without changing application code:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: legacy-app-ingress
  annotations:
    nginx.ingress.kubernetes.io/affinity: "cookie"
    nginx.ingress.kubernetes.io/session-cookie-name: "LEGACY_ROUTE"
    nginx.ingress.kubernetes.io/session-cookie-expires: "3600"
    nginx.ingress.kubernetes.io/session-cookie-max-age: "3600"
    nginx.ingress.kubernetes.io/session-cookie-samesite: "Lax"
```

### Limits of Sticky Sessions in Containers

Sticky sessions get a legacy app running on multiple replicas quickly, but containers are ephemeral by design, which conflicts with local state:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant LB as Load Balancer
    participant P1 as Pod 1 (OOMKilled / Rolling Deploy)
    participant P2 as Pod 2 (Healthy)

    User->>LB: Request with Cookie (route=pod-1)
    LB->>P1: Forward to pinned Pod 1
    Note over P1: Pod 1 crashes or terminates<br/>during deploy / scale-in
    P1--xLB: Connection Refused / 502
    LB->>P2: Reroute to Pod 2
    P2-->>User: 401 Unauthorized (In-memory session lost!)
```

Relying on sticky sessions in containers introduces four operational problems:

- Containers restart far more often than long-lived VMs because of autoscaling scale-in, node drains, OOMKills, and CI/CD deployments. Whenever a container dies, every user pinned to it loses their session.
- Long-running sessions from active users or automated scripts pile load onto Pod 1 while newly added Pod 3 sits mostly idle.
- Rolling deployments require graceful connection draining (`terminationGracePeriodSeconds` and `preStop` hooks in Kubernetes, or deregistration delay in AWS ALB) so in-flight requests finish, yet users with idle sessions still have to log back in once their pinned pod stops.
- Affinity spreads new users across containers, but it does not protect existing sessions if a pod fails.

Treat sticky sessions as a temporary migration bridge when containerizing legacy workloads, not a permanent setup.

---

## Option 2: External Session Storage

![Moving from stateful to stateless](../../assets/articles/stateful-to-stateless-architecture.webp "Moving from stateful to stateless")

When you externalize sessions, each web container becomes an interchangeable worker with no user state in local RAM. Every request reads from and writes to a shared session store instead.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant LB as Load Balancer (Round Robin)
    participant P1 as Container Pod 1
    participant P2 as Container Pod 2
    participant Store as External Session Store (Redis / DB)

    User->>LB: POST /login
    LB->>P1: Route to Pod 1
    P1->>Store: SET session:42 {userId: 101, role: "admin"} (TTL 1h)
    Store-->>P1: OK
    P1-->>User: 200 OK (Set-Cookie: sid=42, HttpOnly, Secure)

    User->>LB: GET /dashboard (Cookie: sid=42)
    LB->>P2: Route to Pod 2
    P2->>Store: GET session:42
    Store-->>P2: {userId: 101, role: "admin"}
    P2-->>User: 200 OK (Dashboard rendered)
```

With a shared store, requests succeed across different containers:

1. The user sends a request containing an opaque Session ID inside an `HttpOnly`, `Secure` cookie.
2. Any available container receives the request, reads the Session ID, and queries the centralized session store.
3. The store returns the serialized session payload (user ID, roles, CSRF token).
4. The container processes the request, refreshes the session TTL if sliding expiration is enabled, and sends the response.

---

## Choosing Your External Session Store

Session lookups happen on almost every authenticated request, so the storage layer needs predictable low-latency reads and writes.

| Store Type | Examples | Typical Latency | Automatic Expiry (TTL) | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **In-Memory Key-Value** | Redis, Valkey | Sub-millisecond (~0.5 to 2 ms) | Native (`EXPIRE` / `SETEX`) | High-traffic apps, strict latency budgets, sliding sessions |
| **NoSQL Document / KV** | DynamoDB, MongoDB | Single-digit ms (~5 to 15 ms) | Native TTL indexes | Serverless architectures, large or flexible session objects |
| **Relational (SQL)** | PostgreSQL, MySQL | ~5 to 20 ms (indexed) | Scheduled cleanup job | Simpler stacks avoiding an extra database component |

1. Redis or Valkey keeps data in RAM for sub-millisecond reads, atomic updates, and built-in Time-to-Live (TTL) expiration that removes stale sessions automatically. For production availability, run replication (Redis Sentinel or Cluster) with `AOF` persistence so a node restart does not log everyone out.
2. NoSQL stores like DynamoDB or MongoDB fit applications with varying session schemas across services, or teams that want a managed store with native TTL attributes rather than sizing memory capacity.
3. SQL databases like PostgreSQL or MySQL work well when you already run a tuned relational database and want to avoid another piece of infrastructure. Index `session_id` and `expires_at`, use `UNLOGGED` tables in PostgreSQL if extra write throughput matters more than surviving a rare database crash, and schedule a periodic job to prune expired rows.

---

## How External State Enables Horizontal Scaling

Once containers hold no local session state, horizontal scaling becomes much simpler:

```mermaid
flowchart TB
    Traffic["Incoming Traffic Spike"] --> LB["Load Balancer (Round Robin / Least Connections)"]

    subgraph AutoScaling["Auto-Scaling Container Pool (HPA / ECS)"]
        P1["Pod 1 (Healthy)"]
        P2["Pod 2 (Crashed - Replaced)"]
        P3["Pod 3 (Newly Scaled Out)"]
    end

    LB --> P1
    LB -.->|"Bypassed cleanly"| P2
    LB --> P3

    P1 <-->|Read / Write| Store[("Centralized Session Store<br/>(HA Cluster)")]
    P3 <-->|Read / Write| Store
```

- Load balancers can distribute traffic with Round Robin or Least Connections, sending request 1 to Pod 1 and request 2 to Pod 3 with no hot-spotting.
- If Pod 2 crashes mid-session or gets evicted by Kubernetes, the next request goes to Pod 1 or Pod 3, fetches the same session from the store, and keeps the user logged in.
- You can add ten containers during a traffic spike, scale them back down afterward, or roll out new releases mid-day without dropping active users.

---

## Migrating a Containerized Legacy App in Three Phases

You can modernize a stateful legacy application incrementally in three steps:

```mermaid
flowchart LR
    S1["Phase 1: Containerize + Sticky Sessions<br/>- Enable cookie affinity at Ingress/ALB<br/>- Add graceful pod draining<br/>- Unblock multi-replica deploys"] --> S2["Phase 2: Externalize Session Driver<br/>- Swap in-memory store for Redis/SQL<br/>- Spring Session / connect-redis / PHP Redis<br/>- Keep sticky cookie on during validation"]
    S2 --> S3["Phase 3: Full Stateless Mode<br/>- Disable sticky session affinity<br/>- Enable Round Robin & aggressive HPA<br/>- Gain zero-downtime deploys & failover"]
```

Most web frameworks let you swap the session backend in configuration or middleware without rewriting business logic:

- Spring Boot: Add `spring-session-data-redis` to back `HttpSession` with Redis.
- Node.js / Express: Replace `MemoryStore` with `connect-redis` or `connect-pg-simple`.
- ASP.NET Core: Pair `AddStackExchangeRedisCache()` with `AddSession()`.
- PHP: Set `session.save_handler = redis` and `session.save_path` in `php.ini`.

---

## External Sessions vs. Stateless JWTs

Signed JSON Web Tokens (JWTs) avoid a session store lookup on every request, which works well for short-lived API access tokens and microservices. For traditional web sessions, external storage is often a better fit for two reasons:

- Revoking a compromised session or logging a user out across all devices takes one `DEL` command against an external store. A signed JWT stays valid until it expires unless you add a token blocklist, which reintroduces an external store.
- Storing shopping carts, multi-step wizard state, or permission lists inside a cookie-borne JWT inflates every HTTP request header. Server-side storage keeps the cookie down to an opaque 32-byte Session ID.

---

## Production Implementation Checklist

Before switching traffic to an external session store, check these basics:

- Store only identity and auth context (`userId`, `roles`, `csrfToken`) in the session, and fetch heavier profile or catalog data on demand.
- Encrypt traffic between containers and the session store with TLS, enforce authentication and ACLs, and isolate the store in a private subnet or Kubernetes `NetworkPolicy`.
- Set `HttpOnly` to block XSS cookie reads, `Secure` to require HTTPS, and `SameSite=Lax` or `Strict` to reduce CSRF risk, and regenerate the Session ID on login to prevent session fixation.
- Reuse persistent connections to Redis or SQL via connection pooling, and serialize payloads with a fast format such as JSON, MessagePack, or Protobuf to keep network round trips short.
- Run the session store in high availability (Redis replication/Sentinel or a managed cluster such as ElastiCache, Memorystore, or DynamoDB) so moving state out of containers does not turn the store into a single point of failure.
