---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "9:09 Why do we need HTTP headers"
---

# 04 · HTTP Headers

> [!abstract] TL;DR
> Headers are **key–value pairs of metadata** about a request or response. They sit *outside* the body so anyone handling the message can read them without "opening the package". They fall into four rough groups (request, general, representation, security). They make HTTP **extensible** and act as a **remote control** for the server.
>
> ▶ Watch: [9:09 Why headers](https://youtu.be/a3C1DMswClQ?t=549) · [11:22 Types of headers](https://youtu.be/a3C1DMswClQ?t=682)

---

## Why have headers at all?

Why not stuff everything into the URL or the body? [▶ 9:20](https://youtu.be/a3C1DMswClQ?t=560)

**The parcel analogy:** when you ship a parcel, the recipient's name, address, PIN code and phone number go **on a label on top**, not inside the box. Everyone who handles the parcel along the way needs that information. If it were inside, they'd have to open the box every time. [▶ 9:50](https://youtu.be/a3C1DMswClQ?t=590)

![[Headers Parcel Analogy.excalidraw]]

Headers work the same way: **quick access to metadata about the message** for the server and anything in between (proxies, load balancers, caches).

---

## The four categories

[▶ 11:22](https://youtu.be/a3C1DMswClQ?t=682)

![[Header Categories.excalidraw]]

### 1. Request headers (client → server)
Tell the server about the **client's environment, preferences and capabilities**.

| Header | Purpose |
|---|---|
| `User-Agent` | What kind of client this is: browser, Postman, another server, a mobile app |
| `Authorization` | Credentials (e.g. a `Bearer` token) so the server can identify the user |
| `Cookie` | Cookies the browser stored for this site |
| `Accept` | What content the client expects back: JSON, text, HTML… |

### 2. General headers (requests *and* responses)
Metadata about the **message itself**. [▶ 12:08](https://youtu.be/a3C1DMswClQ?t=728)

| Header | Purpose |
|---|---|
| `Date` | When the message was created |
| `Cache-Control` | Caching rules, e.g. `no-cache`, `max-age=…` → [[HTTP Caching]] |
| `Connection` | `keep-alive` or `close` → [[Persistent Connections and Keep-Alive]] |

### 3. Representation headers (describe the body)
How to **interpret the body**, whether it's in a request or a response. [▶ 12:22](https://youtu.be/a3C1DMswClQ?t=742)

| Header | Purpose |
|---|---|
| `Content-Type` | Media type of the body: `application/json`, `text/html`… |
| `Content-Length` | Size of the body in bytes |
| `Content-Encoding` | Encoding/compression applied, e.g. `gzip`, `deflate` → [[Content Negotiation and Compression]] |
| `ETag` | Unique identifier for this version of the resource, mostly used for caching |

### 4. Security headers
Control browser behaviour to protect client and server. [▶ 13:13](https://youtu.be/a3C1DMswClQ?t=793)

| Header | Protects against |
|---|---|
| `Strict-Transport-Security` (HSTS) | Forces HTTPS only, preventing **protocol downgrade** attacks |
| `Content-Security-Policy` (CSP) | Restricts where scripts, CSS and images can load from, mitigating **XSS** |
| `X-Frame-Options` | Stops the page being embedded in an `<iframe>`, preventing **clickjacking** |
| `X-Content-Type-Options` | Stops the browser guessing (sniffing) the MIME type, preventing **MIME-sniffing** attacks |
| `Set-Cookie` with `HttpOnly` / `Secure` | `HttpOnly`: JavaScript can't read the cookie. `Secure`: it's only sent over HTTPS |

![[representation-and-security-headers.jpg|600]]
*The board from the video ([13:20](https://youtu.be/a3C1DMswClQ?t=800))*

---

## Two big ideas

### Extensibility [▶ 14:08](https://youtu.be/a3C1DMswClQ?t=848)
You can **add or customise headers without changing the protocol**, and the whole interaction can change based on them.
- New security features arrive as new headers (e.g. HSTS).
- Apps can define **custom headers** (e.g. `X-Request-ID`, `X-Custom-Header`).
- `Accept`, `Accept-Language` and `Accept-Encoding` let servers serve different versions of the same content.

### Remote control [▶ 15:04](https://youtu.be/a3C1DMswClQ?t=904)
Client headers act like a **remote control for the server**. They send instructions and preferences that change how the server responds:
- **Content negotiation:** `Accept: text/html` gets HTML, `Accept: application/json` gets JSON.
- **Caching and expiry:** `Cache-Control` and `Expires` control how long something is cached.
- **Authentication:** `Authorization` influences access-control decisions.

> [!example] A sensible set of security headers on an API response
> ```http
> Strict-Transport-Security: max-age=31536000; includeSubDomains
> Content-Security-Policy: default-src 'self'
> X-Content-Type-Options: nosniff
> X-Frame-Options: DENY
> Set-Cookie: sessionId=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
> ```
> In Express, the `helmet` middleware sets most of these for you.

> [!note] Beyond the video
> - Header **names are case-insensitive** (`content-type` = `Content-Type`). HTTP/2 and 3 send them lowercase.
> - The `X-` prefix for custom headers is an old convention that has been officially discouraged (RFC 6648), but you'll still see it everywhere.
> - The four categories are a mental model, not strict spec categories: `Cache-Control`, for instance, appears in both requests and responses.

---

## Quick recall

> [!question]- Why are headers separate from the body?
> So metadata can be read quickly by the server and intermediaries without parsing ("opening") the body, like the address label on a parcel.

> [!question]- Which header category describes the body? Give 3 examples.
> Representation headers: `Content-Type`, `Content-Length`, `Content-Encoding` (also `ETag`).

> [!question]- What does HSTS prevent? And X-Frame-Options?
> HSTS prevents protocol downgrade (forces HTTPS). X-Frame-Options prevents clickjacking via iframes.

> [!question]- What does "headers as a remote control" mean?
> The client uses headers (Accept, Cache-Control, Authorization) to steer how the server processes and formats its response.

---
← [[HTTP Messages|03 HTTP Messages]] · [[00 Understanding HTTP - Index|Index]] · [[HTTP Methods and Idempotency|05 HTTP Methods]] →
