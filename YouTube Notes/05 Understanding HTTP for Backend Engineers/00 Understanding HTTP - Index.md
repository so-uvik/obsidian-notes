---
tags: [http, backend, youtube-notes, index]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
channel: Sriniously
published: 2024-09-27
duration: "1:18:13"
---

# Understanding HTTP for Backend Engineers

<div class="note-meta">Sriniously · part 5 of the backend-from-first-principles series · published 27 Sep 2024 · 1 h 18 min</div>

![](https://www.youtube.com/watch?v=a3C1DMswClQ)

## The lesson at a glance

> [!cornell]
> > [!cue]
> > What is HTTP, at its core?
> >
> > What does every exchange look like?
> >
> > How do methods differ?
> >
> > What do browsers add?
> >
> > What makes responses efficient?
> >
> > What handles big payloads and security?
>
> > [!notes]
> > - **Stateless** and **client-initiated**, over a reliable transport (TCP; QUIC for HTTP/3) → 01, 02
> > - A **request** and a **response**: first line, **headers**, blank line, optional **body** → 03, 04
> > - Methods carry intent. GET/PUT/DELETE are **idempotent**, POST isn't. Prefer PATCH → 05
> > - **CORS**: simple requests check `Access-Control-Allow-Origin`; others get an **OPTIONS preflight** → 06
> > - **Status codes**, **caching** (ETag → 304), **negotiation** and **compression** → 07, 08, 09
> > - **Keep-alive** connections, **multipart** uploads, **streamed** downloads, **TLS** → 10, 11, 12

![[Life of an HTTP Request.excalidraw]]

Visual overview: [[Topic Map.canvas|Topic Map canvas]]

## Topics

| # | Note | Video | Core idea |
|---|---|---|---|
| 01 | [[HTTP Fundamentals]] | [0:15](https://youtu.be/a3C1DMswClQ?t=15) | Stateless, client–server, runs on TCP |
| 02 | [[Evolution of HTTP]] | [5:46](https://youtu.be/a3C1DMswClQ?t=346) | 1.0 → 1.1 → 2 → 3, and how each uses connections |
| 03 | [[HTTP Messages]] | [7:29](https://youtu.be/a3C1DMswClQ?t=449) | First line · headers · blank line · body |
| 04 | [[HTTP Headers]] | [9:09](https://youtu.be/a3C1DMswClQ?t=549) | Metadata, four categories, extensibility, remote control |
| 05 | [[HTTP Methods and Idempotency]] | [16:23](https://youtu.be/a3C1DMswClQ?t=983) | Intent of a request; idempotent vs not; PUT vs PATCH |
| 06 | [[CORS and the OPTIONS Method]] | [20:07](https://youtu.be/a3C1DMswClQ?t=1207) | Same-origin policy, simple vs preflight, Burp demo |
| 07 | [[HTTP Status Codes]] | [38:51](https://youtu.be/a3C1DMswClQ?t=2331) | 1xx–5xx and the codes you'll actually use |
| 08 | [[HTTP Caching]] | [55:20](https://youtu.be/a3C1DMswClQ?t=3320) | Cache-Control, ETag, Last-Modified, 304 |
| 09 | [[Content Negotiation and Compression]] | [1:02:29](https://youtu.be/a3C1DMswClQ?t=3749) | Accept headers; gzip 26 MB → 3.8 MB |
| 10 | [[Persistent Connections and Keep-Alive]] | [1:08:51](https://youtu.be/a3C1DMswClQ?t=4131) | Reuse one TCP connection; defaults are fine |
| 11 | [[Large Requests and Responses]] | [1:11:04](https://youtu.be/a3C1DMswClQ?t=4264) | Multipart uploads, streamed responses |
| 12 | [[SSL TLS and HTTPS]] | [1:15:18](https://youtu.be/a3C1DMswClQ?t=4518) | TLS encrypts and authenticates; HTTPS = HTTP over TLS |

## Cheat sheets

> [!extra]- Headers you'll meet every day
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

> [!extra]- Status codes you'll actually use
> `200` OK · `201` Created · `204` No Content · `301` Moved Permanently · `302` Found (temporary) · `304` Not Modified · `400` Bad Request · `401` Unauthenticated · `403` Forbidden · `404` Not Found · `405` Method Not Allowed · `409` Conflict · `429` Too Many Requests · `500` Internal Server Error · `502` Bad Gateway · `503` Service Unavailable · `504` Gateway Timeout

## How to use these notes

- **Cornell layout:** cover the right column and answer the questions on the left, then check yourself.
- **Flashcards:** every note ends with cards in the `#flashcards/http/...` decks for the Spaced Repetition plugin.
- **Timestamps:** the small pills next to headings jump to that moment in the video.
- **Beyond the video:** the folded asides are context I added. Everything else follows the video.
