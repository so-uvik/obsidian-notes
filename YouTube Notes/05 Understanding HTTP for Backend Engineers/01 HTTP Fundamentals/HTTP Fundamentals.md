---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "0:15 HTTP intro"
---

# 01 · HTTP Fundamentals

> [!abstract] TL;DR
> HTTP is how clients (browsers, apps) and servers talk. Two ideas sit at its heart: it is **stateless** (every request stands alone) and it follows the **client–server model** (the client always starts the conversation). It runs on top of a reliable transport, usually **TCP**.
>
> ▶ Watch: [0:15 HTTP intro](https://youtu.be/a3C1DMswClQ?t=15)

![[http-client-server-sketch.jpg|500]]
*The whiteboard from the video ([0:34](https://youtu.be/a3C1DMswClQ?t=34))*

---

## Idea 1: Statelessness

**Stateless = the server has no memory of past interactions.** [▶ 0:30](https://youtu.be/a3C1DMswClQ?t=30)

- Every request carries **everything** the server needs to process it: URL, method, headers, auth tokens or cookies.
- After responding, the server **forgets** the request. The next request is treated as a brand-new, unrelated event.
- Example: to load a user profile, the client must send credentials (cookie / token) **on every request**, so the server knows who is asking.

![[Stateless Client-Server Model.excalidraw]]

### Why design it this way? [▶ 1:25](https://youtu.be/a3C1DMswClQ?t=85)

| Benefit | Why |
|---|---|
| **Simplicity** | The server doesn't need to store session information (no extra resources, no extra complexity). |
| **Scalability** | Any request can go to any server, because no single server has to remember a session. |
| **Resilience** | If a server crashes, no client "conversation state" is lost, because there was none to lose. |

> [!tip] But apps *need* state (logins, shopping carts)
> Because HTTP is stateless, developers **layer state on top** using cookies, sessions or tokens. These come later in the series. [▶ 2:06](https://youtu.be/a3C1DMswClQ?t=126)

---

## Idea 2: The client–server model

[▶ 2:20](https://youtu.be/a3C1DMswClQ?t=140)

- **Client**: usually a web browser or an app. It *initiates* communication and must supply all the info the server needs (URL, headers, everything).
- **Server**: hosts resources (websites, APIs, files), **waits** for requests, processes them and sends back a response: an HTML page, JSON, a text file, an error message…
- **Rule:** communication is **always initiated by the client**. A plain HTTP server never starts the conversation.

> [!note] HTTP vs HTTPS
> For this whole lesson, treat them as interchangeable. HTTPS is "just" HTTP with encryption and certificates (TLS) added. See [[SSL TLS and HTTPS]]. [▶ 3:13](https://youtu.be/a3C1DMswClQ?t=193)

---

## What HTTP runs on: TCP

[▶ 3:58](https://youtu.be/a3C1DMswClQ?t=238)

- Before any message is exchanged, the client and server need a **connection** (a medium to talk over).
- HTTP's actual requirement is modest: the transport must be **reliable** (not lose messages, or at least report an error). It does *not* strictly require a connection-based protocol.
- Of the two common transports, **TCP** (reliable, connection-based) and **UDP** (fast, no guarantees), HTTP traditionally uses **TCP**.
- TCP opens a connection with a **3-way handshake**. That's network-engineering territory; look it up if curious.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (let's talk)
    S->>C: SYN-ACK (ok, let's talk)
    C->>S: ACK (connection open)
    C->>S: HTTP request
    S->>C: HTTP response
```
*Beyond the video: the TCP 3-way handshake that happens before the first HTTP byte.*

### The OSI model: where we work

[▶ 4:40](https://youtu.be/a3C1DMswClQ?t=280)

![[osi-7-layers.jpg|380]]

Backend engineers live mostly at the **top layer: L7, the Application layer**. Handshakes, TLS encryption and packets border on the lower layers. They're good to know, but a rabbit hole for now.

![[HTTP in the Network Stack.excalidraw]]

> [!note] Beyond the video
> HTTP/3 breaks the "always TCP" rule: it runs on **QUIC over UDP**. QUIC re-implements reliability itself, which still satisfies HTTP's "reliable transport" requirement. See [[Evolution of HTTP]].

---

## Quick recall

> [!question]- What does "stateless" mean in HTTP?
> The server keeps no memory of previous requests. Each request must carry all information needed to handle it (URL, method, headers, auth token/cookie).

> [!question]- Name three benefits of statelessness.
> Simpler servers (no session storage), easy horizontal scaling (any server can handle any request), and resilience (a crash loses no session state).

> [!question]- If HTTP is stateless, how do logins work?
> State is layered on top: the client sends a cookie, session ID or token with every request.

> [!question]- Who starts an HTTP exchange?
> Always the client. The server only responds.

> [!question]- What does HTTP need from its transport layer?
> Reliability: messages must not be lost silently. TCP provides this. HTTP/3 gets it from QUIC over UDP.

---
← [[00 Understanding HTTP - Index|Index]] · [[Evolution of HTTP|02 Evolution of HTTP]] →
