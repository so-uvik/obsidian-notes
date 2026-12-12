---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "7:29 HTTP messages"
---

# 03 · HTTP Messages

> [!abstract] TL;DR
> There are two kinds of message. A **request** is sent by the client and a **response** is sent back by the server. Both have the same shape: a **first line**, **headers**, a **blank line**, then an optional **body**.
>
> ▶ Watch: [7:29 HTTP messages](https://youtu.be/a3C1DMswClQ?t=449)

![[http-request-response-message.jpg]]
*The example messages from the video ([7:50](https://youtu.be/a3C1DMswClQ?t=470)). They're intentionally complex so every component shows up.*

![[Anatomy of an HTTP Message.excalidraw]]

---

## Request message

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
Referer: https://example.com/dashboard
Cookie: sessionId=abc123xyz456; lang=en-US

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "age": 30
}
```

| Part             | In the example                     | Meaning                                                           |
| ---------------- | ---------------------------------- | ----------------------------------------------------------------- |
| **Method**       | `PUT`                              | The intent of the request → [[HTTP Methods and Idempotency]]      |
| **Resource URL** | `/api/users/12345`                 | What we're requesting from the server                             |
| **HTTP version** | `HTTP/1.1`                         | Version in use (1.1 was the most common at the time of the video) |
| **Host**         | `example.com`                      | The domain being called                                           |
| **Headers**      | `Content-Type`, `Authorization`, … | Key–value metadata → [[HTTP Headers]]                             |
| **Blank line**   | *(empty)*                          | Signals "headers are over, body starts"                           |
| **Body**         | the JSON                           | Data the client sends to the server                               |

[▶ 8:00](https://youtu.be/a3C1DMswClQ?t=480)

## Response message

```http
HTTP/1.1 200 OK
Date: Fri, 20 Sep 2024 12:00:00 GMT
Content-Type: application/json
Content-Length: 85
Server: Apache/2.4.41 (Ubuntu)
Cache-Control: no-store
X-Request-ID: abcdef123456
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

- **Status line:** HTTP version + **status code** + reason phrase (`200 OK`) → [[HTTP Status Codes]]
- **Response headers**, then a **blank line**, then the **response body**. [▶ 8:32](https://youtu.be/a3C1DMswClQ?t=512)

> [!tip] See real messages yourself
> `curl -v https://example.com` prints the raw exchange: lines starting with `>` are the request, lines starting with `<` are the response. Browser DevTools → Network tab → a request → "Headers" (toggle *Raw*) shows the same thing.

> [!note] Beyond the video
> - The line breaks in HTTP/1.x are technically `CRLF` (`\r\n`), and the "blank line" is an empty `CRLF`.
> - `Host` is **mandatory** in HTTP/1.1 requests. It lets one server/IP host many domains.
> - `GET` requests normally have **no body**.
> - In HTTP/2 and 3 the same information travels as binary frames. Tools still *display* it in this text form.

---

## Quick recall

> [!question]- What separates the headers from the body?
> A blank line.

> [!question]- What three things are on the first line of a request?
> Method, resource path (URL) and HTTP version, e.g. `PUT /api/users/12345 HTTP/1.1`.

> [!question]- What three things are on the first line of a response?
> HTTP version, status code and reason phrase, e.g. `HTTP/1.1 200 OK`.

---
← [[Evolution of HTTP|02 Evolution of HTTP]] · [[00 Understanding HTTP - Index|Index]] · [[HTTP Headers|04 HTTP Headers]] →
