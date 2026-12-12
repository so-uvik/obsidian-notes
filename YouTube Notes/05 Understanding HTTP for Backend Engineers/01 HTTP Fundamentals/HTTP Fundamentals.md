---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "0:15 HTTP intro"
---

# 01 · HTTP Fundamentals

<div class="note-meta">Video section 0:15 – 5:46 · Sriniously, Understanding HTTP for backend engineers</div>

## What HTTP is [0:15](https://youtu.be/a3C1DMswClQ?t=15)

> [!cornell]
> > [!cue]
> > What is HTTP for?
> >
> > What are its two core ideas?
>
> > [!notes]
> > - The protocol browsers and other clients use to **send and receive data** from servers.
> > - Two ideas sit at its heart: it is **stateless**, and it follows the **client–server model**.

![[http-client-server-sketch.jpg|460]]
<div class="fig-caption">The whiteboard from the video, <a href="https://youtu.be/a3C1DMswClQ?t=24">0:24</a></div>

## Statelessness [0:30](https://youtu.be/a3C1DMswClQ?t=30)

> [!cornell]
> > [!cue]
> > What does "stateless" mean?
> >
> > What must every request carry?
> >
> > Why design it this way?
> >
> > How do apps get state anyway?
>
> > [!notes]
> > - The server keeps **no memory** of past interactions. Once it responds, it forgets the request.
> > - Every request carries everything needed to handle it: URL, method, headers, **auth token or cookie**. To load a profile, the credentials go along on *every* request.
> > - **Simplicity:** no session storage on the server.
> > - **Scalability:** any server can take any request.
> > - **Resilience:** a crash loses no session, because there is none.
> > - State (logins, carts) is **layered on top** with cookies, sessions or tokens, covered later in the series. [2:06](https://youtu.be/a3C1DMswClQ?t=126)

![[Stateless Client-Server Model.excalidraw]]

## The client–server model [2:20](https://youtu.be/a3C1DMswClQ?t=140)

> [!cornell]
> > [!cue]
> > Who starts the conversation?
> >
> > What does the server do?
> >
> > HTTP vs HTTPS?
>
> > [!notes]
> > - The **client** (browser, app) always **initiates**, and must supply the URL, headers and everything else the server needs.
> > - The **server** hosts resources (sites, APIs, files), **waits** for requests, processes them and responds: HTML, JSON, a file, an error.
> > - For this lesson they're interchangeable. HTTPS is HTTP plus encryption and certificates (TLS) → [[SSL TLS and HTTPS]]. [3:13](https://youtu.be/a3C1DMswClQ?t=193)

## What HTTP runs on [3:58](https://youtu.be/a3C1DMswClQ?t=238)

> [!cornell]
> > [!cue]
> > What does HTTP need from the transport?
> >
> > Why TCP and not UDP?
> >
> > What opens a TCP connection?
>
> > [!notes]
> > - A connection must exist before any message is exchanged. HTTP only requires the transport to be **reliable**, so messages aren't lost silently. It doesn't strictly need a connection-based protocol.
> > - **TCP** is reliable and connection-based. **UDP** is fast with no guarantees. So HTTP traditionally uses TCP.
> > - The **3-way handshake**. Network-engineering territory; look it up if curious.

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
<div class="fig-caption">The TCP 3-way handshake that happens before the first HTTP byte (extra, not drawn in the video)</div>

> [!extra]- Beyond the video
> HTTP/3 breaks the "always TCP" rule: it runs on **QUIC over UDP**, which re-implements reliability itself. See [[Evolution of HTTP]].

## Where backend engineers work [4:40](https://youtu.be/a3C1DMswClQ?t=280)

> [!cornell]
> > [!cue]
> > Which OSI layer is ours?
> >
> > What can we mostly ignore?
>
> > [!notes]
> > - **Layer 7, the Application layer**: methods, headers, status codes, bodies.
> > - Handshakes, encryption setup and packets sit lower down. They're good to know, but a rabbit hole for now.

![[osi-7-layers.jpg|360]]
<div class="fig-caption">The OSI model slide, <a href="https://youtu.be/a3C1DMswClQ?t=285">4:45</a></div>

![[HTTP in the Network Stack.excalidraw]]

> [!summary] Summary
> HTTP is a stateless, client-initiated protocol. Each request carries everything the server needs, which keeps servers simple, scalable and resilient. State is added on top with cookies, sessions or tokens. HTTP rides on a reliable transport, traditionally TCP, and backend work happens at the application layer.

## Flashcards
#flashcards/http/fundamentals

What does it mean that HTTP is stateless?::The server keeps no memory of earlier requests. Each request must carry everything needed to handle it.

Name three benefits of statelessness.::Simpler servers (no session storage), easy horizontal scaling, and resilience (a crash loses no session state).

If HTTP is stateless, how do logins work?::State is layered on top: the client sends a cookie, session ID or token with every request.

Who always starts an HTTP exchange?::The client. The server only responds.

What does HTTP require from its transport layer?::Reliability: messages must not be lost silently. TCP provides it, and HTTP/3 gets it from QUIC over UDP.

Which OSI layer do backend engineers mostly work in?::Layer 7, the application layer.

---
[[00 Understanding HTTP - Index|Index]] · next: [[Evolution of HTTP|02 Evolution of HTTP]]
