HTTP caching means **storing a copy of a response and reusing it** instead of asking the server again. If the data hasn't changed, there's no reason to download it a second time.

The benefits are:

- `Faster loads`: the data is already on the client.
- `Less bandwidth`: the client downloads less and the server sends less.
- `Less server load`: fewer requests to handle.

# How It Works

![[Cache Freshness and Revalidation.excalidraw|700]]

The server attaches three headers to a response to make it cacheable:

- `Cache-Control: max-age=10`: the client may reuse this response for **10 seconds** without asking again.
- `ETag: "3141"`: a fingerprint of the response, usually a hash of its content. If the content changes, the ETag changes.
- `Last-Modified`: when the resource last changed.

Once those 10 seconds are up, the cached copy is **stale**. The client doesn't throw it away, though. It asks the server "has this changed?" by sending a **conditional request**:

- `If-None-Match: "3141"`: "only send the full response if your ETag is *not* 3141 anymore."
- `If-Modified-Since: <date>`: "only send it if it changed after this date."

If nothing changed, the server replies with **`304 Not Modified`** and **no body**, and the client keeps using its cached copy. If something did change, the server sends a normal `200 OK` with the new body and a new ETag.

If a request has both conditional headers, the server gives the ETag priority.

# Walking Through an Example

Here's how this plays out with real requests. The server below uses simple numbers as ETags to keep things readable.

**1. First fetch.** The client asks for the resource and gets a `200 OK` with the body, plus `Cache-Control: max-age=10, public`, `ETag: 3141` and a `Last-Modified` date.

![[burp-caching-first-response.jpg|700]]

**2. Fetch again.** This time the client sends `If-None-Match: 3141` and `If-Modified-Since` with that date. Nothing has changed on the server, so it replies `304 Not Modified` with no body.

![[burp-caching-304-not-modified.jpg|700]]

**3. The resource is updated.** Updating the resource on the server gives it a new ETag, `2943`. The client's next request still sends the old `If-None-Match: 3141`. That no longer matches, so the server replies `200 OK` with the new content and `ETag: 2943`.

![[burp-caching-200-new-etag.jpg|700]]

**4. Fetch once more.** The client now sends `If-None-Match: 2943`. That's the latest version, so the server replies `304` again.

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

# Cache-Control Directives

- `max-age=N`: fresh for N seconds. During that time the client doesn't contact the server at all.
- `no-cache`: the client may store it, but must revalidate (the ETag check above) before every use. Despite the name, it doesn't mean "don't cache".
- `no-store`: never store it at all. Use this for sensitive data.
- `public`: shared caches like CDNs and proxies may store it.
- `private`: only the user's own browser may store it.
- `must-revalidate`: once stale, never use it without revalidating first.

# Is HTTP Caching Worth It?

In production, HTTP caching gets complicated quickly. The server has to manage ETags correctly. If it forgets to update one after the data changes, clients keep showing stale data, and that bug can be hard to spot.

For application data, client-side caching libraries like **React Query (TanStack Query)** are often the easier choice: the client decides when to use the cache and when to refetch, and at what interval. HTTP caching still works well for simple cases and static files.

>[!tip]
>Express generates **weak ETags** (they look like `W/"3f-ToX5..."`) for responses automatically, so many Express apps already get `304`s for free. For static assets with hashed filenames (`app.3f9a1c.js`), the usual setting is `Cache-Control: public, max-age=31536000, immutable`, since a new version always gets a new filename.
