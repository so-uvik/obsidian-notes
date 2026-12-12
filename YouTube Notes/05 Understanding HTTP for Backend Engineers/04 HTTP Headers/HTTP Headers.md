---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "9:09 Why do we need HTTP headers"
---

# 04 · HTTP Headers

<div class="note-meta">Video section 9:09 – 16:23</div>

## Why headers exist [9:09](https://youtu.be/a3C1DMswClQ?t=549)

> [!cornell]
> > [!cue]
> > What are headers?
> >
> > Why not put this in the URL or body?
> >
> > The parcel analogy?
>
> > [!notes]
> > - **Key–value pairs of metadata** about a request or response.
> > - Everyone handling the message (server, proxies, load balancers, caches) needs quick access to it **without parsing the body**.
> > - A parcel's address, PIN code and phone number go on a **label on top**, not inside the box, so nobody has to open it to deliver it. Headers are that label. [9:50](https://youtu.be/a3C1DMswClQ?t=590)

![[Headers Parcel Analogy.excalidraw]]

## The four categories [11:22](https://youtu.be/a3C1DMswClQ?t=682)

> [!cornell]
> > [!cue]
> > Request headers tell the server…?
> >
> > General headers describe…?
> >
> > Representation headers describe…?
> >
> > Security headers do…?
>
> > [!notes]
> > - **Request:** the client's environment, preferences and capabilities. `User-Agent` (browser, Postman, app…), `Authorization` (credentials), `Cookie`, `Accept` (JSON, HTML…).
> > - **General:** the message itself, in requests *and* responses. `Date`, `Cache-Control`, `Connection`. [12:08](https://youtu.be/a3C1DMswClQ?t=728)
> > - **Representation:** how to read the body. `Content-Type`, `Content-Length` (bytes), `Content-Encoding` (gzip…), `ETag` (version id, for caching). [12:22](https://youtu.be/a3C1DMswClQ?t=742)
> > - **Security:** control browser behaviour to protect client and server. [13:13](https://youtu.be/a3C1DMswClQ?t=793)

![[Header Categories.excalidraw]]

![[representation-and-security-headers.jpg|560]]
<div class="fig-caption">The board from the video, <a href="https://youtu.be/a3C1DMswClQ?t=800">13:20</a></div>

## Security headers in detail [13:13](https://youtu.be/a3C1DMswClQ?t=793)

> [!cornell]
> > [!cue]
> > HSTS prevents…?
> >
> > CSP prevents…?
> >
> > X-Frame-Options prevents…?
> >
> > X-Content-Type-Options prevents…?
> >
> > HttpOnly and Secure on cookies?
>
> > [!notes]
> > - `Strict-Transport-Security`: HTTPS only. Stops **protocol downgrade** attacks.
> > - `Content-Security-Policy`: limits where scripts, CSS and images may load from. Mitigates **XSS**.
> > - `X-Frame-Options`: no embedding in iframes. Stops **clickjacking**.
> > - `X-Content-Type-Options: nosniff`: the browser won't guess MIME types. Stops **MIME sniffing**.
> > - `HttpOnly`: JavaScript can't read the cookie. `Secure`: only sent over HTTPS.

## Two big ideas [14:08](https://youtu.be/a3C1DMswClQ?t=848)

> [!cornell]
> > [!cue]
> > Why is HTTP "extensible"?
> >
> > What's the "remote control" idea?
>
> > [!notes]
> > - New or custom headers (`X-Request-ID`, HSTS when it was new) change behaviour **without changing the protocol**. `Accept`, `Accept-Language` and `Accept-Encoding` let one URL serve different versions of content.
> > - Client headers **steer the server**: `Accept` picks the format, `Cache-Control` / `Expires` control caching, `Authorization` drives access decisions. [15:04](https://youtu.be/a3C1DMswClQ?t=904)

> [!extra]- Beyond the video
> - Header names are **case-insensitive**. HTTP/2 and 3 send them lowercase.
> - The `X-` prefix for custom headers is officially discouraged (RFC 6648) but still everywhere.
> - The four categories are a mental model, not strict spec groups: `Cache-Control` appears in both requests and responses.
> - A sensible API response set: `Strict-Transport-Security`, `Content-Security-Policy: default-src 'self'`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`. In Express, `helmet` sets most of these.

> [!summary] Summary
> Headers are the message's label: metadata anyone can read without opening the body. They fall into request, general, representation and security headers. They make HTTP extensible and let the client remote-control how the server responds.

## Flashcards
#flashcards/http/headers

Why are headers kept separate from the body?::So the server and anything in between can read the metadata without parsing the body, like the address label on a parcel.

Which header category describes the body? Give three examples.::Representation headers: `Content-Type`, `Content-Length`, `Content-Encoding` (also `ETag`).

Name four request headers from the video.::`User-Agent`, `Authorization`, `Cookie`, `Accept`.

What does HSTS protect against?::Protocol downgrade attacks. It forces HTTPS.

What does X-Frame-Options protect against?::Clickjacking, by blocking the page from being embedded in iframes.

What does CSP mitigate?::Cross-site scripting (XSS), by restricting where scripts, styles and images can load from.

What do HttpOnly and Secure do on a cookie?::HttpOnly hides it from JavaScript. Secure sends it only over HTTPS.

What does "headers as a remote control" mean?::Client headers like Accept, Cache-Control and Authorization steer how the server processes and formats its response.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[HTTP Messages|03 HTTP Messages]] · next: [[HTTP Methods and Idempotency|05 HTTP Methods]]
