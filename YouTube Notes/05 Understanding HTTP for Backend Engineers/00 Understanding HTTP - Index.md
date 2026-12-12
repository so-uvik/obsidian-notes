---
tags: [http, backend, youtube-notes, index]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
channel: Sriniously
published: 2024-09-27
duration: "1:18:13"
---

# Understanding HTTP for Backend Engineers

> [!info] Source
> **"5. Understanding HTTP for backend engineers, where it all starts"** by *Sriniously*, part 5 of his backend-from-first-principles series (published 27 Sep 2024, 1 h 18 min).
> [Open on YouTube](https://www.youtube.com/watch?v=a3C1DMswClQ)

![](https://www.youtube.com/watch?v=a3C1DMswClQ)

## The whole lesson in six lines

1. HTTP is **stateless** and **client-initiated**, and runs on a reliable transport (TCP; QUIC for HTTP/3).
2. Every exchange is a **request** and a **response**: a first line, **headers**, a blank line, an optional **body**.
3. **Methods** carry intent. GET/PUT/DELETE are **idempotent** and POST isn't. Use PATCH for partial updates.
4. Browsers enforce **CORS**: simple requests check `Access-Control-Allow-Origin`, others get an **OPTIONS preflight** first.
5. **Status codes** say what happened (2xx ok, 3xx redirect, 4xx your fault, 5xx our fault). **Caching** (ETag → 304), **content negotiation** and **compression** make responses efficient.
6. Connections are **kept alive**, big uploads use **multipart**, big downloads are **streamed**, and **TLS** turns HTTP into HTTPS.

![[Life of an HTTP Request.excalidraw]]

🗺️ **Visual overview:** [[Topic Map.canvas|Open the Topic Map canvas]]

---

## Topics

| # | Note | Video | Core idea |
|---|---|---|---|
| 01 | [[HTTP Fundamentals]] | [0:15](https://youtu.be/a3C1DMswClQ?t=15) | Stateless, client–server, runs on TCP |
| 02 | [[Evolution of HTTP]] | [5:46](https://youtu.be/a3C1DMswClQ?t=346) | 1.0 → 1.1 → 2 → 3, and how each uses connections |
| 03 | [[HTTP Messages]] | [7:29](https://youtu.be/a3C1DMswClQ?t=449) | Start line · headers · blank line · body |
| 04 | [[HTTP Headers]] | [9:09](https://youtu.be/a3C1DMswClQ?t=549) | Metadata, four categories, extensibility, remote control |
| 05 | [[HTTP Methods and Idempotency]] | [16:23](https://youtu.be/a3C1DMswClQ?t=983) | Intent of a request; idempotent vs not; PUT vs PATCH |
| 06 | [[CORS and the OPTIONS Method]] | [20:07](https://youtu.be/a3C1DMswClQ?t=1207) | Same-origin policy, simple vs preflight flows, Burp demo |
| 07 | [[HTTP Status Codes]] | [38:51](https://youtu.be/a3C1DMswClQ?t=2331) | 1xx–5xx and the ~20 codes you'll actually use |
| 08 | [[HTTP Caching]] | [55:20](https://youtu.be/a3C1DMswClQ?t=3320) | Cache-Control, ETag, Last-Modified, 304 |
| 09 | [[Content Negotiation and Compression]] | [1:02:29](https://youtu.be/a3C1DMswClQ?t=3749) | Accept / Accept-Language / Accept-Encoding; gzip 26 MB → 3.8 MB |
| 10 | [[Persistent Connections and Keep-Alive]] | [1:08:51](https://youtu.be/a3C1DMswClQ?t=4131) | Reuse one TCP connection; defaults are fine |
| 11 | [[Large Requests and Responses]] | [1:11:04](https://youtu.be/a3C1DMswClQ?t=4264) | multipart/form-data uploads, streamed responses |
| 12 | [[SSL TLS and HTTPS]] | [1:15:18](https://youtu.be/a3C1DMswClQ?t=4518) | TLS encrypts and authenticates; HTTPS = HTTP over TLS |

---

## Cheat sheet

> [!example]- Headers you'll meet every day
> | Header | Direction | One-liner |
> |---|---|---|
> | `Authorization` | req | Credentials, e.g. `Bearer <jwt>` |
> | `Content-Type` | both | Media type of the body |
> | `Accept` / `Accept-Language` / `Accept-Encoding` | req | Preferred format / language / compression |
> | `Content-Encoding` | res | Compression actually used |
> | `Cache-Control` | both | Caching rules (`max-age`, `no-cache`, `no-store`) |
> | `ETag` / `If-None-Match` | res / req | Version fingerprint / "only if changed" |
> | `Origin` | req | Who's calling (added by the browser) |
> | `Access-Control-Allow-Origin` | res | Which origin may read this (CORS) |
> | `Connection` / `Keep-Alive` | both | Keep the TCP connection open |
> | `Set-Cookie` (`HttpOnly`, `Secure`) | res | Store a cookie safely |
> | `Strict-Transport-Security` | res | HTTPS only from now on |

> [!example]- Status codes you'll actually use
> `200` OK · `201` Created · `204` No Content · `301` Moved Permanently · `302` Found (temporary) · `304` Not Modified · `400` Bad Request · `401` Unauthenticated · `403` Forbidden · `404` Not Found · `405` Method Not Allowed · `409` Conflict · `429` Too Many Requests · `500` Internal Server Error · `502` Bad Gateway · `503` Service Unavailable · `504` Gateway Timeout

---

## How these notes are organised

- Each topic has its **own folder** with the note, its **Excalidraw diagrams** (open them to edit) and an **`assets/`** folder of **screenshots from the video**.
- Every section has a ▶ timestamp link that jumps straight to that moment in the video.
- **`Beyond the video`** callouts are extra context I added (accuracy notes, practical gotchas). Everything else follows the video.
- Each note ends with **Quick recall** questions. They're folded, so try to answer before expanding.
