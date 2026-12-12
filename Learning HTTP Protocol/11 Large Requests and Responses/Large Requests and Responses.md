Most requests and responses are small: a bit of JSON, a few headers. Two cases need different handling: **sending** large data to the server (like uploading a file), and **receiving** large data from it.

# Large Requests: Multipart

To upload files (images, videos, audio, any binary data), you don't use a normal JSON body. You use a **multipart request**:

```http
POST /api/upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundarycn7JAzmAvSCc5fPB
Content-Length: 912097
```

The body of a multipart request is split into **parts**. Each part is one form field: a file, or a regular text field. Each part has its own small set of headers (`Content-Disposition`, `Content-Type`), a blank line, and then its content.

## The boundary

Since the body contains several parts, the server needs to know where one ends and the next begins. That's what the **boundary** is: a unique string declared in the `Content-Type` header, which appears in the body between the parts. It shows up once more at the very end with two extra dashes (`--`) to mark the end of the body.

![[Multipart Body Anatomy.excalidraw|700]]

Here's an actual upload of an image, `Zenitsu-dark.png`. The request on the left shows the boundary in `Content-Type`, and the server's response on the right confirms what it received (`mimetype: image/png`, `size: 911908`):

![[burp-multipart-upload-request.jpg|700]]

>[!tip]
>- Whenever you send large files to a server, use multipart requests.
>- In the browser, build the body with `FormData`: `const fd = new FormData(); fd.append("file", input.files[0]); fetch(url, { method: "POST", body: fd })`. **Don't set `Content-Type` yourself.** The browser adds it, including the generated boundary, and setting it by hand drops the boundary and breaks parsing.
>- In Express, parse multipart bodies with middleware like **multer**. The response in the screenshot above (`fieldname`, `originalname`, `mimetype`, `size`) is exactly what multer gives you.
>- For very large files (gigabytes), use resumable uploads, or upload directly to object storage (e.g. S3 with presigned URLs).

# Large Responses: Streaming

When the server needs to send something huge, it doesn't have to send it all in one go. It can **stream** the response in chunks, and the client processes each chunk as it arrives.

Let's say the server has a large text file, like a whole book. With streaming, the client receives the book a chunk at a time and keeps appending each chunk to what it already has, until the full text is built up.

The request is just a normal `GET`. The response headers are what make it a stream:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
```

- `Content-Type: text/event-stream` tells the client "this isn't one block of text; I'll send you data as a series of events".
- `Connection: keep-alive` keeps the connection open until all the data has been sent.

![[burp-streaming-event-stream-response.jpg|700]]

Each `data:` line in the response above is one chunk of the book.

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

## SSE vs chunked transfer encoding

These two are related but not the same thing:

- `Transfer-Encoding: chunked` is HTTP/1.1's built-in way of sending a body whose total size isn't known in advance. Each chunk is prefixed with its length, and a zero-length chunk marks the end. (HTTP/2 and 3 use frames instead.)
- **Server-Sent Events** (`text/event-stream`, the example above) is a *format* on top of a streaming response: lines of `data: ...`. In the browser you read it with the `EventSource` API.

You can also read any streamed response incrementally with `fetch` and `response.body.getReader()`. On a Node server, piping a file stream (`fs.createReadStream(path).pipe(res)`) sends a file in chunks without loading the whole thing into memory.
