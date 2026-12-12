---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "7:29 HTTP messages"
---

# 03 · HTTP Messages

<div class="note-meta">Video section 7:29 – 9:09</div>

![[http-request-response-message.jpg]]
<div class="fig-caption">The example messages from the video, <a href="https://youtu.be/a3C1DMswClQ?t=465">7:45</a>. They're intentionally complex so every part shows up.</div>

## Two messages, one shape [7:29](https://youtu.be/a3C1DMswClQ?t=449)

> [!cornell]
> > [!cue]
> > The two kinds of message?
> >
> > The four parts of every message?
>
> > [!notes]
> > - A **request** goes from client to server. A **response** comes back.
> > - Both have: a **first line** → **headers** → a **blank line** → an optional **body**.

![[Anatomy of an HTTP Message.excalidraw]]

## Request message [8:00](https://youtu.be/a3C1DMswClQ?t=480)

> [!cornell]
> > [!cue]
> > What's on a request's first line?
> >
> > Which header names the domain?
> >
> > What marks the end of the headers?
>
> > [!notes]
> > - **Method** (`PUT`), **resource URL** (`/api/users/12345`), **HTTP version** (`HTTP/1.1`).
> > - `Host: example.com`. Then the other headers as `key: value` → [[HTTP Headers]].
> > - A **blank line**. Then the **body**: data the client sends, here a JSON user object.

```http
PUT /api/users/12345 HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) ...
Content-Type: application/json
Content-Length: 123
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Cookie: sessionId=abc123xyz456; lang=en-US

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "age": 30
}
```

## Response message [8:32](https://youtu.be/a3C1DMswClQ?t=512)

> [!cornell]
> > [!cue]
> > What's on a response's first line?
> >
> > Then what?
>
> > [!notes]
> > - **Version** + **status code** + reason phrase: `HTTP/1.1 200 OK` → [[HTTP Status Codes]].
> > - Response headers, a blank line, then the response body.

```http
HTTP/1.1 200 OK
Date: Fri, 20 Sep 2024 12:00:00 GMT
Content-Type: application/json
Content-Length: 85
Cache-Control: no-store
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Set-Cookie: sessionId=abc123xyz456; Path=/; Secure; HttpOnly
Vary: Accept-Encoding
Connection: keep-alive

{
  "message": "User updated successfully",
  "userId": 12345,
  "status": "success"
}
```

> [!extra]- Beyond the video
> - See real messages: `curl -v https://example.com` prints the request (lines starting `>`) and the response (`<`). In DevTools: Network → a request → Headers → *Raw*.
> - Line breaks are technically `CRLF` (`\r\n`), and the blank line is an empty `CRLF`.
> - `Host` is **mandatory** in HTTP/1.1. It lets one server host many domains.
> - `GET` requests normally have **no body**.
> - HTTP/2 and 3 send the same information as binary frames. Tools still show it as text.

> [!summary] Summary
> Every HTTP exchange is a request and a response with the same shape: a first line (method, path, version / version, status), headers, a blank line, and an optional body.

## Flashcards
#flashcards/http/messages

What separates the headers from the body?::A blank line.

What three things are on the first line of a request?::Method, resource path and HTTP version, e.g. `PUT /api/users/12345 HTTP/1.1`.

What three things are on the first line of a response?::HTTP version, status code and reason phrase, e.g. `HTTP/1.1 200 OK`.

Which request header is mandatory in HTTP/1.1?::`Host`.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[Evolution of HTTP|02 Evolution of HTTP]] · next: [[HTTP Headers|04 HTTP Headers]]
