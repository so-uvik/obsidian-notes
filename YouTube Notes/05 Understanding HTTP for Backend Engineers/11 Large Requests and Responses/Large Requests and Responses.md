---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "1:11:04 Multipart data and chunked transfer"
---

# 11 · Large Requests and Responses

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=4264">1:11:04 Large requests & responses</a></small>

- **Sending big things to the server** (files, images, video, audio): use **`multipart/form-data`**. The body is split into **parts** separated by a **boundary** string declared in `Content-Type`.
- **Receiving big things from the server:** **stream** the response in **chunks**. The demo uses `Content-Type: text/event-stream` + `Connection: keep-alive`, and the client appends each chunk as it arrives.

## 1. Large requests: multipart

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=4290">1:11:30</a></small>

- Used for **sending files** (or any large binary data) from client to server, instead of a normal JSON body.
- The binary data travels in the body as **separate parts**, hence "multi-part".
- **Demo:** upload an image (`Zenitsu-dark.png`) with `POST /api/upload`. [1:12:20](https://youtu.be/a3C1DMswClQ?t=4340)

Key request headers from the demo:
```http
POST /api/upload HTTP/1.1
Content-Length: 912097
Content-Type: multipart/form-data; boundary=----WebKitFormBoundarycn7JAzmAvSCc5fPB
```

### What the `boundary` is for
Because the body holds several parts, the server needs a **delimiter** that marks where each part starts and ends. The boundary string appears at the **start** of the data and again at the **end**. [1:12:40](https://youtu.be/a3C1DMswClQ?t=4360)

![[Multipart Body Anatomy.excalidraw]]

![[burp-multipart-upload-request.jpg|560]]
<small>The real upload in Burp: the boundary in <code>Content-Type</code>, and the server's JSON reply with file details (<code>mimetype: image/png</code>, <code>size: 911908</code>) (<a href="https://youtu.be/a3C1DMswClQ?t=4338">1:12:18</a>)</small>

> [!tip] Rule from the video
> **Whenever you transfer large files to the server, use multipart requests.**

> [!tip] Uploading files in practice
> Each **part = one form field**, with its own mini-headers (`Content-Disposition`, `Content-Type`), a blank line, then its content. A single file is usually **one** part. Its bytes aren't chopped into many parts. Multiple files or extra text fields become additional parts.
> - Browser: `const fd = new FormData(); fd.append("file", input.files[0]); fetch(url, { method: "POST", body: fd })`. **Don't set `Content-Type` yourself**: the browser adds it with the boundary.
> - Express: parse it with middleware like **multer**. Its response format (`fieldname`, `originalname`, `mimetype`, `size`…) matches what you see in the demo screenshot.
> - For *very* large files (GBs), use **resumable / chunked uploads** or upload directly to object storage (e.g. S3 multipart upload with presigned URLs).

## 2. Large responses: streaming in chunks

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=4410">1:13:30</a></small>

- **Demo:** the server holds a large text file (a Project Gutenberg Sherlock Holmes e-book) and **streams** it to the client instead of sending it in one go.
- Click "Stream Data" and chunks **keep arriving**. The client keeps **appending** them and builds up the whole text.
- The request is an ordinary `GET /api/stream-data`. The response is where it gets interesting:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
```

| Header | Why |
|---|---|
| `Content-Type: text/event-stream` | "This isn't one text blob. I'll **stream** data to you as a series of events" |
| `Connection: keep-alive` | "Keep the connection open **until all the data is sent**" |

![[burp-streaming-event-stream-response.jpg|560]]
<small>Streaming response with <code>text/event-stream</code>; each <code>data:</code> line is a chunk (<a href="https://youtu.be/a3C1DMswClQ?t=4446">1:14:06</a>)</small>

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /api/stream-data
    S-->>C: 200 OK, Content-Type: text/event-stream, Connection: keep-alive
    S-->>C: data: chunk 1
    S-->>C: data: chunk 2
    S-->>C: data: chunk 3 ...
    Note over C: appends each chunk as it arrives
    S-->>C: last chunk, then the stream ends
```

### SSE vs chunked transfer encoding

<small>Extra context, not from the video.</small>

The video calls this "chunked transfer". Two related but different things are involved:
- **`Transfer-Encoding: chunked`** (HTTP/1.1) is the **transport-level** mechanism for sending a body whose size isn't known up front. Each chunk is prefixed with its length, and a zero-length chunk ends it. (HTTP/2 and 3 use frames instead.)
- **Server-Sent Events** (`text/event-stream`) is a **format** on top of a streaming response: lines like `data: …`. The browser API is `EventSource`, which auto-reconnects.
- Any response can be read incrementally with `fetch` + `response.body.getReader()`. In Node, piping a file stream (`fs.createReadStream(path).pipe(res)`) streams it without loading it all into memory.

## Flashcards
#flashcards/http/large-payloads

Which Content-Type do you use to upload files?::`multipart/form-data`, with a `boundary=` parameter.

What is the multipart boundary for?::It's a delimiter that separates the parts of the body and marks its end (the final boundary has a trailing `--`).

Which two response headers made the streaming demo work?::`Content-Type: text/event-stream` and `Connection: keep-alive`.

Why shouldn't you set Content-Type yourself when sending FormData with fetch?::The browser adds it with the generated boundary. Setting it yourself drops the boundary and breaks parsing.

---
← [[Persistent Connections and Keep-Alive|10 Keep-Alive]] · [[00 Understanding HTTP - Index|Index]] · [[SSL TLS and HTTPS|12 SSL, TLS and HTTPS]] →
