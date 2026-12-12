---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "5:46 Evolution of HTTP"
---

# 02 · Evolution of HTTP

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=346">5:46 Evolution of HTTP</a></small>

Each HTTP version changed **how clients and servers use connections**. 1.0 opened a new connection per request, 1.1 reused one, 2 multiplexed many streams over one, and 3 moved to QUIC over UDP.

![[evolution-of-http-versions.jpg|420]]
<small>Slide from the video (<a href="https://youtu.be/a3C1DMswClQ?t=347">5:47</a>)</small>

![[HTTP Versions and Connections.excalidraw]]

## Version by version

| Version | Year | What changed | Problem it solved |
|---|---|---|---|
| **HTTP/1.0** | 1996 | Each request opened a **new connection**, closed after the response | n/a (this *was* the problem: slow, wasteful) |
| **HTTP/1.1** | 1997 | **Persistent connections**: many requests/responses over the same TCP connection. Also **chunked transfer encoding** and **better caching** | Constant connection setup/teardown |
| **HTTP/2** | 2015 | **Multiplexing**: many requests/responses *at the same time* over one connection. **Binary framing** instead of text, **header compression (HPACK)**, **server push** | Requests on 1.1 waiting in line |
| **HTTP/3** | 2022 | Built on **QUIC**, a transport over **UDP** instead of TCP. Faster connection setup, lower latency, better handling of packet loss, multiplexing **without head-of-line blocking** | TCP-level head-of-line blocking in HTTP/2 |

[1.0 & 1.1 at 5:55](https://youtu.be/a3C1DMswClQ?t=355) · [HTTP/2 at 6:25](https://youtu.be/a3C1DMswClQ?t=385) · [HTTP/3 at 6:41](https://youtu.be/a3C1DMswClQ?t=401)

## Head-of-line blocking, in plain words

- **HTTP/1.1:** one connection handles one request at a time, so a slow response blocks everything queued behind it.
- **HTTP/2:** many streams share one TCP connection. But TCP delivers bytes strictly *in order*, so if **one packet is lost, every stream waits** for its retransmission.
- **HTTP/3:** QUIC tracks each stream separately over UDP, so a lost packet only stalls **its own** stream.

> [!tip] What to actually remember (the speaker's advice)
> This is a networking rabbit hole. For backend work, remember that **the client and server establish some kind of network connection, and messages are sent and received over it.** [7:10](https://youtu.be/a3C1DMswClQ?t=430)

### Where things stand today

<small>Extra context, not from the video.</small>

- HTTP/1.1 is still the **universal baseline**: every client and server speaks it, and it's what you'll read in tools like Burp, curl and DevTools.
- HTTP/2 **server push** never caught on. Chrome turned it off in 2022, so treat it as historical. Preload hints are used instead.
- The slide in the video dates HTTP/3 to 2019, when drafts were around. The standard (RFC 9114) was published in 2022.
- The persistent connections that 1.1 introduced get their own note: [[Persistent Connections and Keep-Alive]].

## Flashcards
#flashcards/http/evolution

What was the main inefficiency of HTTP/1.0?::A new TCP connection was opened and closed for every request/response.

What three improvements did HTTP/1.1 bring?::Persistent connections, chunked transfer encoding, and better caching.

What is multiplexing in HTTP/2?::Sending multiple requests/responses concurrently over a single connection, split into binary frames.

What transport does HTTP/3 use?::QUIC, which runs over UDP.

Why does HTTP/2 still have head-of-line blocking?::All streams share one TCP connection, and TCP delivers in order, so one lost packet stalls every stream.

---
← [[HTTP Fundamentals|01 HTTP Fundamentals]] · [[00 Understanding HTTP - Index|Index]] · [[HTTP Messages|03 HTTP Messages]] →
