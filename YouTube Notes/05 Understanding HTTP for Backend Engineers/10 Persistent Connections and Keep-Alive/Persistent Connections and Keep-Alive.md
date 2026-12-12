---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "1:08:51 Persistent connections and keep-alive"
---

# 10 · Persistent Connections and Keep-Alive

> [!abstract] TL;DR
> Opening and closing a TCP connection for every request (HTTP/1.0) is slow and resource-hungry. **HTTP/1.1 keeps connections open by default** and reuses one connection for many requests until either side closes it. The `Connection: keep-alive` / `Keep-Alive: timeout=…, max=…` headers can tune this, and `Connection: close` turns it off. **The defaults are fine. You'll rarely touch this.**
>
> ▶ Watch: [1:08:51 Keep-alive](https://youtu.be/a3C1DMswClQ?t=4131)

---

## The problem and the fix

[▶ 1:08:51](https://youtu.be/a3C1DMswClQ?t=4131)

- **HTTP/1.0:** every request/response cycle needed a **separate connection**. Establishing and closing TCP connections is **resource-intensive and slow**.
- **HTTP/1.1:** **persistent connections**, so one TCP connection is reused for **multiple requests and responses**, avoiding the open/close overhead each time.
- **Keep-alive** is the mechanism behind this: client and server reuse the connection **until one of them decides to close it**.

![[Keep-Alive Timeline.excalidraw]]

## Three things to remember

[▶ 1:09:46](https://youtu.be/a3C1DMswClQ?t=4186)

1. **In HTTP/1.1, connections are persistent by default.** You don't need to do anything. They stay open for further requests unless explicitly closed. Fewer connections means lower latency and fewer resources used.
2. **`Connection: keep-alive`** is still sometimes sent to **explicitly** ask for the connection to stay open. The `Keep-Alive` header can add options:
   ```http
   Connection: keep-alive
   Keep-Alive: timeout=5, max=100
   ```
   `timeout` = how long (seconds) an idle connection stays open · `max` = how many requests before it's closed.
3. **`Connection: close`** closes the connection right after the response. This was the **HTTP/1.0 default**, and you can still force it in 1.1. [▶ 1:10:42](https://youtu.be/a3C1DMswClQ?t=4242)

> [!tip] You've already seen this in the demos
> Every Express response in the Burp screenshots carries `Connection: keep-alive` and `Keep-Alive: timeout=5`. That's Node's default 5-second idle timeout (e.g. [[HTTP Caching]] screenshots).

> [!note] Beyond the video: a classic production gotcha
> If your Node app sits behind a **load balancer** (AWS ALB, nginx…) whose idle timeout is **longer** than Node's `keepAliveTimeout` (5 s by default), the balancer may reuse a connection Node has already closed. The result is **random 502s**.
> Fix: make the app's keep-alive timeout **longer than the balancer's**:
> ```js
> const server = app.listen(3000);
> server.keepAliveTimeout = 65_000; // > ALB default of 60 s
> server.headersTimeout = 66_000;   // must be a bit higher than keepAliveTimeout
> ```
> Also: in **HTTP/2 and HTTP/3**, `Connection` and `Keep-Alive` headers are **not allowed**. Those versions always reuse one connection by design → [[Evolution of HTTP]].

---

## Quick recall

> [!question]- Are HTTP/1.1 connections persistent by default?
> Yes. They stay open until a side closes them or they time out.

> [!question]- What do timeout and max in the Keep-Alive header mean?
> timeout: seconds an idle connection may stay open. max: number of requests allowed on it before closing.

> [!question]- What does Connection: close do?
> It closes the TCP connection after this response (the HTTP/1.0 default behaviour).

---
← [[Content Negotiation and Compression|09 Content Negotiation]] · [[00 Understanding HTTP - Index|Index]] · [[Large Requests and Responses|11 Large Requests and Responses]] →
