---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "1:02:29 HTTP content negotiation"
---

# 09 · Content Negotiation and Compression

<div class="note-meta">Video section 1:02:29 – 1:08:51</div>

## Content negotiation [1:02:29](https://youtu.be/a3C1DMswClQ?t=3749)

> [!cornell]
> > [!cue]
> > What is content negotiation?
> >
> > The three kinds, and their headers?
> >
> > What if the server can't match?
>
> > [!notes]
> > - Client and server **agree on the best format** for the data. The client states preferences, and the server responds in a compatible format.
> > - **Media type**: `Accept` (JSON, XML…). **Language**: `Accept-Language` (en, es…). **Encoding**: `Accept-Encoding` (gzip, deflate, br…). [1:03:20](https://youtu.be/a3C1DMswClQ?t=3800)
> > - It falls back to a **default** format.

![[Content Negotiation Flow.excalidraw]]

## Demo [1:04:20](https://youtu.be/a3C1DMswClQ?t=3860)

> [!cornell]
> > [!cue]
> > Default response?
> >
> > Changing only the language?
> >
> > Asking for XML?
>
> > [!notes]
> > - `Accept: application/json` + `Accept-Language: en` → `{"message": "Hello, world!"}`.
> > - `Accept-Language: es` → the same JSON in Spanish. [1:05:20](https://youtu.be/a3C1DMswClQ?t=3920)
> > - `Accept: application/xml` → `Content-Type: application/xml`, with `<message>Hola, mundo!</message>`. [1:06:00](https://youtu.be/a3C1DMswClQ?t=3960)

![[burp-content-negotiation-json-english.jpg]]
<div class="fig-caption">The default: JSON in English, <a href="https://youtu.be/a3C1DMswClQ?t=3885">1:04:45</a></div>

![[burp-content-negotiation-xml-spanish.jpg]]
<div class="fig-caption">Asking for XML in Spanish, <a href="https://youtu.be/a3C1DMswClQ?t=3986">1:06:26</a></div>

## Details hidden in the screenshots

> [!cornell]
> > [!cue]
> > What does q=0.9 mean?
> >
> > What does Vary: Accept-Encoding tell caches?
>
> > [!notes]
> > - In `Accept-Language: en-GB,en;q=0.9`, the **q value** is a preference weight from 0 to 1: British English first, any English as a 0.9 fallback.
> > - The response **depends on** that request header, so caches must store a separate copy per encoding.

## Compression [1:06:53](https://youtu.be/a3C1DMswClQ?t=4013)

> [!cornell]
> > [!cue]
> > How does the client offer compression?
> >
> > How does the server say what it used?
> >
> > The demo's numbers?
> >
> > Who decompresses?
>
> > [!notes]
> > - `Accept-Encoding: gzip, deflate, br, zstd`.
> > - `Content-Encoding: gzip`.
> > - An 11,000-entry JSON file: **3.8 MB with gzip vs 26.1 MB without**, about 85% smaller. [1:07:50](https://youtu.be/a3C1DMswClQ?t=4070)
> > - The **browser**, automatically. Your JS sees the same JSON. Imagine every client downloading the 26 MB version: a lot of wasted bandwidth.

![[devtools-gzip-vs-uncompressed-size.jpg|560]]
<div class="fig-caption">The same resource twice: 3.8 MB with gzip, 26.1 MB without, <a href="https://youtu.be/a3C1DMswClQ?t=4091">1:08:11</a></div>

![[Compression Savings.excalidraw]]

> [!extra]- Beyond the video
> - **Brotli (`br`)** usually beats gzip on text. **zstd** is newer and fast. gzip is the universal fallback.
> - Don't compress already-compressed formats (JPEG, PNG, MP4, ZIP).
> - Compression costs CPU, so it's often done at the reverse proxy or CDN (nginx `gzip on;`). In Express, use the `compression` middleware.
> - The formal reply when nothing in `Accept` can be served is `406 Not Acceptable`, though most APIs just fall back to JSON.

> [!summary] Summary
> The client states preferences with Accept, Accept-Language and Accept-Encoding, and the server picks the best representation or falls back to a default. Compression is the encoding part: the server announces it with Content-Encoding and the browser decompresses it. In the demo, gzip cut 26.1 MB to 3.8 MB.

## Flashcards
#flashcards/http/negotiation

Name the three kinds of content negotiation and their request headers.::Media type (`Accept`), language (`Accept-Language`), encoding (`Accept-Encoding`).

How does the server say which compression it used?::With the `Content-Encoding` response header, e.g. `Content-Encoding: gzip`.

What does q=0.9 mean in Accept-Language?::A relative preference weight from 0 to 1. Higher is preferred.

What does Vary: Accept-Encoding tell caches?::The response depends on the request's Accept-Encoding, so they should store separate copies per encoding.

What was the size difference in the compression demo?::About 3.8 MB with gzip vs 26.1 MB without, roughly 85% smaller.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[HTTP Caching|08 HTTP Caching]] · next: [[Persistent Connections and Keep-Alive|10 Keep-Alive]]
