Headers are **key-value pairs of metadata** that travel with every request and response: things like what format the body is in, who's asking, and how long something can be cached.

# Why Do We Need Headers?

Why not just put all of this information in the URL or the body?

Think about shipping a parcel. The recipient's name, address, PIN code and phone number aren't put *inside* the box. They go on a label stuck on top, because everyone handling the parcel along the way needs that information, and they shouldn't have to open the box to find it.


![[Headers Parcel Analogy.excalidraw|700]]


Headers are that label. The server, and anything in between like proxies, load balancers and caches, can read them quickly without parsing the body.

# Types of Headers

Headers roughly fall into four groups:


![[Header Categories.excalidraw|700]]


## Request Headers

Sent by the client. They tell the server about the client's environment, preferences and capabilities.

- `User-Agent`: what kind of client this is: a browser, Postman, another server, a mobile app.
- `Authorization`: credentials, like a `Bearer` token, so the server knows who you are.
- `Cookie`: cookies the browser has stored for this site.
- `Accept`: what kind of content the client expects back: JSON, HTML, plain text.

## General Headers

Used in both requests and responses. They describe the message itself.

- `Date`: when the message was created.
- `Cache-Control`: caching rules like `no-cache` or `max-age=60`. See [[HTTP Caching]].
- `Connection`: whether to keep the connection open (`keep-alive`) or close it (`close`). See [[Persistent Connections and Keep-Alive]].

## Representation Headers

Describe the **body**, so the receiver knows how to read it.

- `Content-Type`: the format, e.g. `application/json` or `text/html`.
- `Content-Length`: the size of the body in bytes.
- `Content-Encoding`: any compression applied, e.g. `gzip`. See [[Content Negotiation and Compression]].
- `ETag`: an identifier for this exact version of the resource, mostly used for caching.


![[Representation and Security Headers.sketch|700]]


## Security Headers

Tell the browser how to behave in order to protect the user and the server.

- `Strict-Transport-Security` (HSTS): forces HTTPS from now on, which prevents protocol downgrade attacks.
- `Content-Security-Policy` (CSP): restricts where scripts, styles and images may load from, which helps against cross-site scripting (XSS).
- `X-Frame-Options`: stops your page from being embedded in an `<iframe>` on another site, which prevents clickjacking.
- `X-Content-Type-Options: nosniff`: stops the browser from guessing a file's type, which prevents MIME-sniffing attacks.
- `Set-Cookie` with `HttpOnly` and `Secure`: `HttpOnly` hides the cookie from JavaScript, and `Secure` only sends it over HTTPS.

>[!tip]
>A sensible set of security headers for an API looks something like this. If you use Express, the `helmet` middleware sets most of them for you.
>```http
>Strict-Transport-Security: max-age=31536000; includeSubDomains
>Content-Security-Policy: default-src 'self'
>X-Content-Type-Options: nosniff
>X-Frame-Options: DENY
>```

These four groups are a mental model rather than strict rules. `Cache-Control`, for example, shows up in both requests and responses.

# Extensibility

You can add new headers, or your own custom ones, **without changing the protocol** itself. That's how new features like HSTS were added over the years, and why apps can send things like `X-Request-ID` to trace a request across services.

The same idea lets one URL serve different versions of the same content. The client says what it prefers with `Accept`, `Accept-Language` and `Accept-Encoding`, and the server adapts.

Header names are case-insensitive, so `content-type` and `Content-Type` are the same header. HTTP/2 and 3 always send them in lowercase.

# Remote Control

Headers act like a remote control for the server. The client uses them to steer how the server processes the request and what comes back:

- `Accept: application/json` gets you JSON, while `Accept: text/html` gets you HTML.
- `Cache-Control` decides how long a response can be cached.
- `Authorization` decides whether you're allowed to access the resource at all.
