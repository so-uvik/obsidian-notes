---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "1:08:51 Persistent connections and keep-alive"
---

# 10 · Persistent Connections and Keep-Alive

<div class="note-meta">Video section 1:08:51 – 1:11:04</div>

## The problem and the fix [1:08:51](https://youtu.be/a3C1DMswClQ?t=4131)

> [!cornell]
> > [!cue]
> > What was slow in HTTP/1.0?
> >
> > What did HTTP/1.1 change?
> >
> > What is keep-alive?
>
> > [!notes]
> > - Every request/response cycle needed a **separate TCP connection**. Opening and closing them is resource-intensive and slow.
> > - **Persistent connections**: one TCP connection is reused for multiple requests and responses.
> > - The mechanism behind it: client and server keep reusing the connection **until one of them closes it**.

![[Keep-Alive Timeline.excalidraw]]

## Three things to remember [1:09:46](https://youtu.be/a3C1DMswClQ?t=4186)

> [!cornell]
> > [!cue]
> > Are 1.1 connections persistent by default?
> >
> > What do the Keep-Alive options mean?
> >
> > What does Connection: close do?
> >
> > Do you need to touch any of this?
>
> > [!notes]
> > - **Yes.** They stay open unless explicitly closed, which means lower latency and fewer resources.
> > - `Connection: keep-alive` asks explicitly. `Keep-Alive: timeout=5, max=100`: **timeout** is how many seconds an idle connection stays open, **max** is how many requests it serves before closing.
> > - Closes the connection right after the response. It was the HTTP/1.0 default and can still be forced in 1.1. [1:10:42](https://youtu.be/a3C1DMswClQ?t=4242)
> > - Rarely. **The defaults are fine.** Every Express response in the demos already carried `Keep-Alive: timeout=5`, Node's default.

```http
Connection: keep-alive
Keep-Alive: timeout=5, max=100
```

> [!extra]- Beyond the video: a classic production gotcha
> If your Node app sits behind a load balancer (AWS ALB, nginx…) whose idle timeout is **longer** than Node's `keepAliveTimeout` (5 s by default), the balancer may reuse a connection Node has already closed, causing **random 502s**. Make the app's timeout longer than the balancer's:
> ```js
> const server = app.listen(3000);
> server.keepAliveTimeout = 65_000; // > ALB's default 60 s
> server.headersTimeout = 66_000;   // a bit higher than keepAliveTimeout
> ```
> In HTTP/2 and 3, `Connection` and `Keep-Alive` headers aren't allowed at all; those versions always reuse one connection → [[Evolution of HTTP]].

> [!summary] Summary
> HTTP/1.0 paid for a new TCP connection on every request. HTTP/1.1 keeps connections open by default and reuses them until a side closes them or they time out. `Keep-Alive` tunes this and `Connection: close` turns it off, but the defaults are usually right.

## Flashcards
#flashcards/http/keep-alive

Are HTTP/1.1 connections persistent by default?::Yes. They stay open until a side closes them or they time out.

What do timeout and max mean in the Keep-Alive header?::timeout: seconds an idle connection may stay open. max: number of requests allowed before it's closed.

What does Connection: close do?::Closes the TCP connection after this response (the HTTP/1.0 default).

Why are persistent connections faster?::They skip the TCP handshake and teardown for every request after the first.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[Content Negotiation and Compression|09 Content Negotiation]] · next: [[Large Requests and Responses|11 Large Requests and Responses]]
