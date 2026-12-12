---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "5:46 Evolution of HTTP"
---

# 02 · Evolution of HTTP

<div class="note-meta">Video section 5:46 – 7:29</div>

![[evolution-of-http-versions.jpg|420]]
<div class="fig-caption">Slide from the video, <a href="https://youtu.be/a3C1DMswClQ?t=347">5:47</a></div>

## Version by version [5:55](https://youtu.be/a3C1DMswClQ?t=355)

> [!cornell]
> > [!cue]
> > HTTP/1.0's big inefficiency?
> >
> > Three things HTTP/1.1 added?
> >
> > What made HTTP/2 faster?
> >
> > What changed underneath in HTTP/3?
>
> > [!notes]
> > - **1.0 (1996):** a **new TCP connection for every request**, closed after the response. Slow and wasteful.
> > - **1.1 (1997):** **persistent connections** (many requests over one connection), **chunked transfer encoding**, **better caching**.
> > - **2 (2015):** **multiplexing** (many requests at the same time over one connection), **binary framing**, **header compression (HPACK)**, **server push**. [6:25](https://youtu.be/a3C1DMswClQ?t=385)
> > - **3 (2022):** built on **QUIC over UDP**. Faster setup, lower latency, better packet-loss handling, multiplexing **without head-of-line blocking**. [6:41](https://youtu.be/a3C1DMswClQ?t=401)

![[HTTP Versions and Connections.excalidraw]]

## Head-of-line blocking

> [!cornell]
> > [!cue]
> > What is head-of-line blocking?
> >
> > Why does HTTP/2 still suffer from it?
> >
> > How does HTTP/3 fix it?
>
> > [!notes]
> > - Something slow at the front of a queue holds up everything behind it.
> > - **1.1:** one request at a time per connection, so a slow response blocks the queue.
> > - **2:** streams share one TCP connection, and TCP delivers bytes strictly in order. **One lost packet stalls every stream.**
> > - **3:** QUIC tracks each stream separately, so a lost packet only stalls **its own** stream.

## What to remember [7:10](https://youtu.be/a3C1DMswClQ?t=430)

> [!cornell]
> > [!cue]
> > The one-line takeaway?
>
> > [!notes]
> > - This is a networking rabbit hole. For backend work: **client and server establish a connection, and messages are sent and received over it.**

> [!extra]- Beyond the video
> - The slide says HTTP/3 is from 2019. Drafts were around then; the standard (RFC 9114) was published in 2022.
> - HTTP/1.1 is still the **universal baseline**, and it's what tools like Burp, curl and DevTools display.
> - HTTP/2 **server push** never caught on. Chrome turned it off in 2022.
> - Persistent connections get their own note: [[Persistent Connections and Keep-Alive]].

> [!summary] Summary
> Each version changed how connections are used. 1.0 opened one per request, 1.1 reused one, 2 multiplexed many streams over one TCP connection, and 3 moved to QUIC over UDP to remove TCP's head-of-line blocking.

## Flashcards
#flashcards/http/evolution

What was the main inefficiency of HTTP/1.0?::A new TCP connection was opened and closed for every request/response.

What three improvements did HTTP/1.1 bring?::Persistent connections, chunked transfer encoding, and better caching.

What is multiplexing in HTTP/2?::Sending multiple requests/responses concurrently over a single connection, split into binary frames.

What transport does HTTP/3 use?::QUIC, which runs over UDP.

Why does HTTP/2 still have head-of-line blocking?::All streams share one TCP connection, and TCP delivers in order, so one lost packet stalls every stream.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[HTTP Fundamentals|01 HTTP Fundamentals]] · next: [[HTTP Messages|03 HTTP Messages]]
