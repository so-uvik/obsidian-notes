Everything in HTTP is a message. The client sends a **request message**, and the server answers with a **response message**. Both follow the same shape:

1. A first line
2. Headers
3. A blank line
4. An optional body

Here's an example of each. They're intentionally a bit busy so that every part shows up:


![[http-request-response-message.jpg|700]]


![[Anatomy of an HTTP Message.excalidraw|700]]


# Request Message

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

The first line has three parts:

- `PUT`: the **method**, which says what we want to do. See [[HTTP Methods and Idempotency]].
- `/api/users/12345`: the **resource** we're asking about.
- `HTTP/1.1`: the **version** of HTTP being used.

After that come the **headers**, one `key: value` per line. `Host` tells the server which domain we're calling. It's mandatory in HTTP/1.1, because one server often hosts many domains. The rest describe the request: what's in the body, who's asking, what we accept back. See [[HTTP Headers]].

Then there's a **blank line**. That's how the server knows the headers are over. Everything after it is the **body**, the actual data we're sending, in this case the updated user.

`GET` requests usually don't have a body, since they only fetch data.

# Response Message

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

The response has the same structure. The only difference is the first line, called the **status line**. It holds the HTTP version, a **status code** (`200`) and a short reason phrase (`OK`). See [[HTTP Status Codes]].

After that come the response headers, a blank line, and the response body.

>[!tip]
>You can see real messages yourself. `curl -v https://example.com` prints the request (lines starting with `>`) and the response (lines starting with `<`). In the browser, open DevTools → Network → click a request → Headers, and toggle "Raw".

HTTP/2 and HTTP/3 send this same information as binary frames rather than text. Tools still *display* it in the text form above, so this is the format you'll always be reading.
