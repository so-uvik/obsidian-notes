---
tags: [http, backend, caching, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "55:20 HTTP caching"
---

# 08 · HTTP Caching

> [!abstract] TL;DR
> HTTP caching means **reusing a stored copy of a response** instead of downloading it again: faster loads, less bandwidth, less server load. The server marks responses with **`Cache-Control`** (how long they stay fresh), an **`ETag`** (a fingerprint) and **`Last-Modified`** (a timestamp). Later, the client asks "has it changed?" with **`If-None-Match`** / **`If-Modified-Since`**. If nothing changed, the server replies **`304 Not Modified`** with no body.
>
> ▶ Watch: [55:20 HTTP caching](https://youtu.be/a3C1DMswClQ?t=3320)

---

## The idea

[▶ 55:20](https://youtu.be/a3C1DMswClQ?t=3320)

> Store copies of responses for reuse, so you don't repeat requests to the server. If the data hasn't changed, the client just reuses the old data.

**Wins:** faster load times · less bandwidth (the client downloads less, the server sends less) · less server load.

![[Cache Freshness and Revalidation.excalidraw]]

## The headers involved

| Header | Sent by | Role |
|---|---|---|
| `Cache-Control: max-age=10` | Server (response) | "Keep this cached for at most **10 seconds**" |
| `ETag: "3141"` | Server (response) | A **hash/fingerprint** of the response. Changes whenever the content changes |
| `Last-Modified: <date>` | Server (response) | When the resource last changed |
| `If-None-Match: "3141"` | Client (request) | "Send the full thing only if your ETag is **not** 3141" |
| `If-Modified-Since: <date>` | Client (request) | "Send the full thing only if it changed **after** this date" |
| `304 Not Modified` | Server (status) | "Nothing changed, use your cached copy" (no body) |

> [!info] About the ETag in the demo
> The demo uses a random number (`3141`) as the ETag for simplicity. Real ETags are usually **hashes computed from the response body**. [▶ 57:00](https://youtu.be/a3C1DMswClQ?t=3420)

---

## Demo walkthrough

[▶ 55:50](https://youtu.be/a3C1DMswClQ?t=3350)

**1. First fetch** → `200 OK` with the body and the three caching headers. [▶ 56:15](https://youtu.be/a3C1DMswClQ?t=3375)

![[burp-caching-first-response.jpg]]

**2. Fetch again** → the client sends `If-None-Match: 3141` and `If-Modified-Since: …13:48:33 GMT`. The server sees nothing changed → **`304 Not Modified`**, no body. The client uses its cached version. [▶ 58:10](https://youtu.be/a3C1DMswClQ?t=3490)

![[burp-caching-304-not-modified.jpg]]

**3. Update the resource** (`POST /api/update-resource`, ideally PATCH/PUT, but POST for the demo) → the server returns a **new ETag `2943`**. The next GET still sends the **old** ETag `3141`, so the server replies **`200 OK`** with the new body and `ETag: 2943`. [▶ 59:50](https://youtu.be/a3C1DMswClQ?t=3590)

![[burp-caching-200-new-etag.jpg]]

**4. Fetch again** with `If-None-Match: 2943` → it's the latest version → **`304`** again. [▶ 1:00:59](https://youtu.be/a3C1DMswClQ?t=3659)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /api/resource
    S-->>C: 200 OK + body<br/>Cache-Control: max-age=10, public<br/>ETag: 3141<br/>Last-Modified: 13:48:33 GMT
    Note over C: stores body + ETag
    C->>S: GET /api/resource<br/>If-None-Match: 3141<br/>If-Modified-Since: 13:48:33 GMT
    S-->>C: 304 Not Modified (no body)
    Note over C: reuses the cached copy
    C->>S: POST /api/update-resource
    S-->>C: 200 OK, new ETag is 2943
    C->>S: GET /api/resource<br/>If-None-Match: 3141
    S-->>C: 200 OK + new body<br/>ETag: 2943
    C->>S: GET /api/resource<br/>If-None-Match: 2943
    S-->>C: 304 Not Modified
```

---

## The speaker's take on real-world use

[▶ 1:01:30](https://youtu.be/a3C1DMswClQ?t=3690)

- In production this gets **complicated**: the server must manage ETags correctly. Forget to update one and clients keep serving an **outdated** cached version.
- For app data, he prefers **client-side caching** like **React Query (TanStack Query)**. The client fully controls when to use cache vs refetch, at what interval, and so on.
- HTTP caching is still good to know, and fine **when the use case is simple**.

> [!note] Beyond the video: `Cache-Control` cheat sheet
> | Directive | Meaning |
> |---|---|
> | `max-age=N` | Fresh for N seconds. No request at all during that time |
> | `no-cache` | May store, but must **revalidate** (ETag check) before every use |
> | `no-store` | **Never** store. Use for sensitive data (banking pages, tokens) |
> | `public` / `private` | Shared caches (CDN, proxy) may store it / only the user's browser may |
> | `must-revalidate` | Once stale, never serve it without revalidating |
> | `s-maxage=N` | Like `max-age`, but only for shared caches (CDNs) |
>
> - If a request has **both** `If-None-Match` and `If-Modified-Since`, servers give **ETag priority**.
> - **Weak ETags** look like `W/"3f-ToX5…"`. Express generates these **automatically** for responses (you can see one in the CORS demo screenshot), so many Express apps get 304s for free.
> - Static assets with hashed filenames (`app.3f9a1c.js`) are usually served with `Cache-Control: public, max-age=31536000, immutable`.

---

## Quick recall

> [!question]- What does ETag represent?
> A fingerprint (usually a hash) of the response content. It changes when the content changes.

> [!question]- Which request headers make a conditional GET?
> `If-None-Match` (with the ETag) and `If-Modified-Since` (with the Last-Modified date).

> [!question]- What does 304 mean and what's missing from it?
> Not Modified: the client should use its cached copy. There's no response body.

> [!question]- no-cache vs no-store?
> no-cache: may store but must revalidate before each use. no-store: never store at all.

> [!question]- What's the speaker's main criticism of HTTP caching in production?
> Managing ETags manually is error-prone. A stale ETag means clients keep outdated data. He prefers client-side caching like React Query for app data.

---
← [[HTTP Status Codes|07 Status Codes]] · [[00 Understanding HTTP - Index|Index]] · [[Content Negotiation and Compression|09 Content Negotiation]] →
