---
tags: [http, backend, caching, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "55:20 HTTP caching"
---

# 08 · HTTP Caching

<div class="note-meta">Video section 55:20 – 1:02:29</div>

## The idea [55:20](https://youtu.be/a3C1DMswClQ?t=3320)

> [!cornell]
> > [!cue]
> > What is HTTP caching?
> >
> > What are the three wins?
>
> > [!notes]
> > - Storing copies of responses for reuse, so the client doesn't repeat requests. If nothing changed, it reuses the old data.
> > - **Faster loads**, **less bandwidth** (the client downloads less, the server sends less), **less server load**.

![[Cache Freshness and Revalidation.excalidraw]]

## The headers [56:15](https://youtu.be/a3C1DMswClQ?t=3375)

> [!cornell]
> > [!cue]
> > Cache-Control: max-age=10?
> >
> > ETag?
> >
> > Last-Modified?
> >
> > How does the client ask "has it changed?"
> >
> > The "unchanged" answer?
>
> > [!notes]
> > - Sent by the server: keep this cached for at most **10 seconds**.
> > - A **fingerprint** (usually a hash) of the response. It changes whenever the content changes. The demo uses a random number, `3141`.
> > - When the resource last changed.
> > - Conditional GET: `If-None-Match: <etag>` and `If-Modified-Since: <date>`.
> > - **304 Not Modified**, with **no body**. The client uses its cached copy.

## Demo walkthrough [55:50](https://youtu.be/a3C1DMswClQ?t=3350)

> [!cornell]
> > [!cue]
> > First fetch returns?
> >
> > Second fetch?
> >
> > After the resource is updated?
> >
> > And the fetch after that?
>
> > [!notes]
> > 1. `200 OK` + body + `Cache-Control`, `ETag: 3141`, `Last-Modified`.
> > 2. The client sends `If-None-Match: 3141` + `If-Modified-Since`. Nothing changed, so **304**. [58:10](https://youtu.be/a3C1DMswClQ?t=3490)
> > 3. The update gives a new ETag, `2943`. The next GET still sends `3141`, so it gets **200** + new body + `ETag: 2943`. [59:50](https://youtu.be/a3C1DMswClQ?t=3590)
> > 4. It sends `2943`, which is current, so **304** again.

![[burp-caching-first-response.jpg]]
<div class="fig-caption">1. First fetch: 200 with Cache-Control, ETag 3141 and Last-Modified, <a href="https://youtu.be/a3C1DMswClQ?t=3380">56:20</a></div>

![[burp-caching-304-not-modified.jpg]]
<div class="fig-caption">2. Conditional GET with If-None-Match 3141 returns 304 Not Modified, <a href="https://youtu.be/a3C1DMswClQ?t=3501">58:21</a></div>

![[burp-caching-200-new-etag.jpg]]
<div class="fig-caption">3. After the update: an old ETag in the request, so 200 with the new ETag 2943, <a href="https://youtu.be/a3C1DMswClQ?t=3621">1:00:21</a></div>

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /api/resource
    S-->>C: 200 OK + body<br/>Cache-Control: max-age=10, public<br/>ETag: 3141<br/>Last-Modified: 13:48:33 GMT
    C->>S: GET /api/resource<br/>If-None-Match: 3141<br/>If-Modified-Since: 13:48:33 GMT
    S-->>C: 304 Not Modified (no body)
    C->>S: POST /api/update-resource
    S-->>C: 200 OK, new ETag is 2943
    C->>S: GET /api/resource<br/>If-None-Match: 3141
    S-->>C: 200 OK + new body<br/>ETag: 2943
    C->>S: GET /api/resource<br/>If-None-Match: 2943
    S-->>C: 304 Not Modified
```

## The speaker's take [1:01:30](https://youtu.be/a3C1DMswClQ?t=3690)

> [!cornell]
> > [!cue]
> > Main risk in production?
> >
> > What does he prefer?
>
> > [!notes]
> > - The server must manage ETags correctly. Forget to update one and clients keep showing **stale** data.
> > - **Client-side caching** like **React Query (TanStack Query)** for app data: full control over when to use cache vs refetch. HTTP caching is fine for simple cases.

> [!extra]- Beyond the video: Cache-Control cheat sheet
> - `max-age=N`: fresh for N seconds, so no request at all during that time.
> - `no-cache`: may store, but must revalidate (ETag check) before every use.
> - `no-store`: never store. Use it for sensitive data.
> - `public` / `private`: CDNs and proxies may store it / only the browser may.
> - `must-revalidate`: once stale, never serve without revalidating.
> - If a request has both conditional headers, servers give the **ETag priority**.
> - Express generates **weak ETags** (`W/"..."`) automatically, so many Express apps get 304s for free.

> [!summary] Summary
> The server labels responses with how long they stay fresh (`Cache-Control`) and a version fingerprint (`ETag`, plus `Last-Modified`). Later, the client asks with `If-None-Match` / `If-Modified-Since`. Unchanged gives `304` with no body; changed gives `200` with the new body and ETag. Keeping ETags correct is the hard part, which is why the speaker prefers client-side caching for app data.

## Flashcards
#flashcards/http/caching

What does an ETag represent?::A fingerprint (usually a hash) of the response content. It changes when the content changes.

Which request headers make a conditional GET?::`If-None-Match` (with the ETag) and `If-Modified-Since` (with the Last-Modified date).

What does 304 Not Modified mean, and what's missing from it?::The cached copy is still valid. There's no response body.

What does Cache-Control: max-age=10 mean?::The response may be reused from cache for 10 seconds without asking the server.

no-cache vs no-store?::no-cache: may store but must revalidate before each use. no-store: never store at all.

What's the speaker's main criticism of HTTP caching?::ETags must be managed carefully. A stale ETag leaves clients with outdated data, so he prefers client-side caching like React Query.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[HTTP Status Codes|07 Status Codes]] · next: [[Content Negotiation and Compression|09 Content Negotiation]]
