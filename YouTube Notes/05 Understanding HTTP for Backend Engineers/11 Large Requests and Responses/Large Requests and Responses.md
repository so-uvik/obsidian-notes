---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "1:11:04 Multipart data and chunked transfer"
---

# 11 · Large Requests and Responses

<div class="note-meta">Video section 1:11:04 – 1:15:18</div>

## Sending large data: multipart [1:11:30](https://youtu.be/a3C1DMswClQ?t=4290)

> [!cornell]
> > [!cue]
> > How do you upload a file?
> >
> > Where is the boundary declared?
> >
> > What is the boundary for?
> >
> > What did the demo upload?
>
> > [!notes]
> > - Use a **multipart request**: `Content-Type: multipart/form-data`. The body is split into **parts** instead of a normal JSON body.
> > - In the same header: `multipart/form-data; boundary=----WebKitFormBoundary…`.
> > - It's a **delimiter**: it marks where each part starts and ends. It appears at the start and again at the end (with a trailing `--`). [1:12:40](https://youtu.be/a3C1DMswClQ?t=4360)
> > - `Zenitsu-dark.png` via `POST /api/upload`. The server replied with the file's details (`mimetype: image/png`, `size: 911908`). [1:12:20](https://youtu.be/a3C1DMswClQ?t=4340)

![[Multipart Body Anatomy.excalidraw]]

![[burp-multipart-upload-request.jpg|560]]
<div class="fig-caption">The upload in Burp: boundary in Content-Type, file details in the response, <a href="https://youtu.be/a3C1DMswClQ?t=4338">1:12:18</a></div>

> [!extra]- Beyond the video: what the parts really are
> - Each part is **one form field**, with its own mini-headers (`Content-Disposition`, `Content-Type`), a blank line, then its content. A single file is usually **one** part, not chopped into many.
> - Browser: `const fd = new FormData(); fd.append("file", input.files[0]); fetch(url, { method: "POST", body: fd })`. Don't set Content-Type yourself; the browser adds the boundary.
> - Express parses it with middleware like **multer**. Its fields (`fieldname`, `originalname`, `mimetype`, `size`) match the demo's response.
> - For very large files (GBs), use resumable uploads or upload straight to object storage (e.g. S3 with presigned URLs).

## Receiving large data: streaming [1:13:30](https://youtu.be/a3C1DMswClQ?t=4410)

> [!cornell]
> > [!cue]
> > How does the server send something huge?
> >
> > What does the client do?
> >
> > Which two response headers make it work?
>
> > [!notes]
> > - It **streams** the response **in chunks** instead of sending it in one go. The demo streams a Project Gutenberg Sherlock Holmes e-book.
> > - Keeps **appending** chunks as they arrive, building up the full text.
> > - `Content-Type: text/event-stream` ("I'll stream this as a series of events") and `Connection: keep-alive` ("keep the connection open until all the data is sent").

![[burp-streaming-event-stream-response.jpg|560]]
<div class="fig-caption">The streaming response: each data line is a chunk, <a href="https://youtu.be/a3C1DMswClQ?t=4446">1:14:06</a></div>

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

> [!extra]- Beyond the video: SSE vs chunked transfer encoding
> - `Transfer-Encoding: chunked` (HTTP/1.1) is the transport mechanism for a body whose size isn't known up front. Each chunk is prefixed with its length, and a zero-length chunk ends it. HTTP/2 and 3 use frames instead.
> - **Server-Sent Events** (`text/event-stream`) is a format on top of a streaming response (`data: …` lines), read in the browser with `EventSource`.
> - `fetch` + `response.body.getReader()` reads any streamed response. In Node, `fs.createReadStream(path).pipe(res)` streams a file without loading it into memory.

> [!summary] Summary
> Big uploads go as `multipart/form-data`, with a boundary string separating the parts of the body. Big downloads are streamed in chunks; the demo used `text/event-stream` with `Connection: keep-alive`, and the client appended chunks as they arrived.

## Flashcards
#flashcards/http/large-payloads

Which Content-Type do you use to upload files?::`multipart/form-data`, with a `boundary=` parameter.

What is the multipart boundary for?::It's a delimiter that separates the parts of the body and marks its end (the final boundary has a trailing `--`).

Which two response headers made the streaming demo work?::`Content-Type: text/event-stream` and `Connection: keep-alive`.

Why shouldn't you set Content-Type yourself when sending FormData with fetch?::The browser adds it with the generated boundary. Setting it yourself drops the boundary and breaks parsing.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[Persistent Connections and Keep-Alive|10 Keep-Alive]] · next: [[SSL TLS and HTTPS|12 SSL, TLS and HTTPS]]
