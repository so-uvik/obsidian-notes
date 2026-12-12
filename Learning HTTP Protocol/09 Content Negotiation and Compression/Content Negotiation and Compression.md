The same resource can often be sent in more than one way: as JSON or XML, in English or Spanish, compressed or not. **Content negotiation** is how the client and server agree on which version to use.

# Content Negotiation

The client says what it prefers using request headers. The server picks the best match it has, and if it can't match the request, it falls back to a default.


![[Content Negotiation Flow.excalidraw|700]]


There are three kinds:

- `Media type`: the client sends `Accept` (e.g. `application/json`, `application/xml`), and the server replies with the matching `Content-Type`.
- `Language`: the client sends `Accept-Language` (e.g. `en`, `es`), and the server replies in that language.
- `Encoding`: the client sends `Accept-Encoding` (e.g. `gzip, deflate, br`), and the server compresses the body and says how in `Content-Encoding`.

## An example

By default the client sends `Accept: application/json` and `Accept-Language: en`, so the server responds with JSON in English: `{"message": "Hello, world!"}`.


![[burp-content-negotiation-json-english.jpg|700]]


Change only `Accept-Language` to `es` and the same endpoint replies in Spanish. Then change `Accept` to `application/xml` too, and the response comes back as XML (`Content-Type: application/xml`):

```xml
<response>
  <message>Hola, mundo!</message>
  <description>Esta es una demostración de negociación de contenido.</description>
</response>
```


![[burp-content-negotiation-xml-spanish.jpg|700]]


Two details from those requests are worth understanding:

- `Accept-Language: en-GB,en;q=0.9`: the `q` value is a preference weight between 0 and 1. This one means "British English first, but any English is fine as a fallback (0.9)".
- `Vary: Accept-Encoding` in the response tells caches that this response **depends on** the request's `Accept-Encoding`, so they should store a separate copy for each encoding.

If the server can't produce anything the client accepts, the formal answer is `406 Not Acceptable`. In practice, most APIs just fall back to JSON.

# Compression

Compression is the encoding part of content negotiation. Large responses can be squeezed down a lot before they're sent.

1. The browser advertises what it can decompress: `Accept-Encoding: gzip, deflate, br, zstd`.
2. The server compresses the body (say with gzip) and labels it: `Content-Encoding: gzip`.
3. The browser decompresses it automatically. Your JavaScript sees the same JSON as if nothing happened.

Here's a real example: a large JSON response with 11,000 entries, fetched twice. The first time it's compressed with gzip, and the second time compression is turned off on the server:


![[devtools-gzip-vs-uncompressed-size.jpg|700]]


**3.8 MB with gzip vs 26.1 MB without**, about 85% smaller. Imagine every user of your app downloading the 26 MB version.


![[Compression Savings.excalidraw|700]]


>[!tip]
>- **Brotli** (`br`) usually compresses text better than gzip. **zstd** is newer and fast. gzip is the safe fallback that everything supports.
>- Don't bother compressing files that are already compressed, like JPEG, PNG, MP4 or ZIP. You burn CPU for almost no gain.
>- Compression costs CPU, so it's often done at the reverse proxy or CDN (e.g. `gzip on;` in nginx) instead of in your app. In Express, the `compression` middleware does it.
