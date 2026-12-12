---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "1:02:29 HTTP content negotiation"
---

# 09 · Content Negotiation and Compression

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=3749">1:02:29 Content negotiation</a> · <a href="https://youtu.be/a3C1DMswClQ?t=4013">1:06:53 Compression</a></small>

**Content negotiation** is how client and server agree on the best format for the data. The client states preferences in `Accept` (media type), `Accept-Language` (language) and `Accept-Encoding` (compression). The server picks the best match it has, or falls back to a default. **Compression** is the encoding part: in the demo, gzip cut a **26.1 MB** JSON response down to **3.8 MB**.

## Content negotiation

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=3749">1:02:29</a></small>

> A mechanism by which client and server **agree on the best format** to exchange data. The client says what it prefers. The server responds in a compatible format, or a **fallback** if it can't match.

![[Content Negotiation Flow.excalidraw]]

| Type | Request header | Example | Server answers with |
|---|---|---|---|
| **Media type** | `Accept` | `application/json`, `application/xml` | `Content-Type` |
| **Language** | `Accept-Language` | `en`, `es` | the content in that language |
| **Encoding** | `Accept-Encoding` | `gzip, deflate, br, zstd` | `Content-Encoding` |

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=3800">1:03:20</a></small>

### Demo

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=3860">1:04:20</a></small>

1. **Default:** `Accept: application/json` + `Accept-Language: en` → `{"message": "Hello, world!", ...}`

![[burp-content-negotiation-json-english.jpg]]

2. **Switch language to Spanish:** only `Accept-Language` changes, to `es`. The server replies in Spanish. [1:05:20](https://youtu.be/a3C1DMswClQ?t=3920)
3. **Switch format to XML:** `Accept: application/xml` + `Accept-Language: es` → `Content-Type: application/xml` with `<message>Hola, mundo!</message>`. [1:06:00](https://youtu.be/a3C1DMswClQ?t=3960)

![[burp-content-negotiation-xml-spanish.jpg]]

### Details in the screenshots

- `Accept-Language: en-GB,en;q=0.9`. The **`q` value** is a preference weight from 0 to 1: British English first, any English as a 0.9 fallback.
- `Vary: Accept-Encoding` in the response tells caches "this response **depends on** the request's Accept-Encoding, so store separate copies per encoding."

## Compression

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=4013">1:06:53</a></small>

**Demo:** the server returns a huge JSON file with **11,000 entries**.
- The browser sends `Accept-Encoding: gzip, deflate, br, zstd`.
- The server compresses with gzip and labels it `Content-Encoding: gzip`, so **3.8 MB** goes over the wire (the raw body in Burp looks like gibberish because it's compressed).
- Compression is then **disabled on the server**. The same file is **26.1 MB**. [1:07:50](https://youtu.be/a3C1DMswClQ?t=4070)
- The browser **decompresses automatically**. Your JavaScript sees the same JSON either way.

![[devtools-gzip-vs-uncompressed-size.jpg|560]]
<small>Same resource twice: 3.8 MB with gzip vs 26.1 MB without (<a href="https://youtu.be/a3C1DMswClQ?t=4091">1:08:11</a>)</small>

![[Compression Savings.excalidraw]]

Imagine **every client** downloading the 26 MB version. It wastes a lot of bandwidth. Compress large responses, and let the browser decompress them.

> [!tip] Compression in practice
> - **Brotli (`br`)** usually compresses text better than gzip. **zstd** is newer and fast. gzip remains the universal fallback.
> - **Don't compress already-compressed formats** (JPEG, PNG, MP4, ZIP). You burn CPU for almost no gain.
> - Compression costs CPU, so it's often done at the **reverse proxy or CDN** (e.g. nginx `gzip on;`) rather than in the app. In Express, the `compression` middleware does it.
> - If a server can't satisfy `Accept` at all, the formal answer is **`406 Not Acceptable`**, though most APIs just fall back to JSON.

## Flashcards
#flashcards/http/negotiation

Name the three kinds of content negotiation and their request headers.::Media type (`Accept`), language (`Accept-Language`), encoding (`Accept-Encoding`).

How does the server say which compression it used?::With the `Content-Encoding` response header, e.g. `Content-Encoding: gzip`.

What does q=0.9 mean in Accept-Language?::A relative preference weight from 0 to 1. Higher is preferred.

What does Vary: Accept-Encoding tell caches?::The response depends on the request's Accept-Encoding, so they should store separate copies per encoding.

What was the size difference in the compression demo?::About 3.8 MB with gzip vs 26.1 MB without, roughly 85% smaller.

---
← [[HTTP Caching|08 HTTP Caching]] · [[00 Understanding HTTP - Index|Index]] · [[Persistent Connections and Keep-Alive|10 Keep-Alive]] →
