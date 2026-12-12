---
tags: [http, backend, cors, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "20:07 OPTIONS method and CORS workflow"
---

# 06 · CORS and the OPTIONS Method

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=1207">20:07 Theory</a> · <a href="https://youtu.be/a3C1DMswClQ?t=1784">29:44 Burp Suite demo</a></small>

Browsers enforce the **same-origin policy**: a page may not read responses from a different origin. **CORS** is how a server tells the browser "this origin is allowed". There are two flows:
- **Simple request:** sent directly. The browser checks `Access-Control-Allow-Origin` on the response.
- **Preflighted request:** the browser first sends an **`OPTIONS`** request asking about allowed methods and headers, and only sends the real request if the answer checks out.

Most JSON APIs trigger preflights.

## The OPTIONS method

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=1207">20:07</a></small>

- `OPTIONS` asks the server about its **capabilities** for a URL.
- You'll rarely call it yourself, but you'll see it constantly in the **Network tab** as **preflight requests**.

## Same-origin policy → why CORS exists

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=1235">20:35</a></small>

- By default, browsers restrict a web page from making requests to a **different domain** than the one that served it.
- **CORS (Cross-Origin Resource Sharing)** is a security mechanism **enforced by browsers**. It lets servers specify **who** can access their resources and **how**.
- Without CORS, a page on `example.com` calling `api.example.com` would be blocked.

**What counts as a "different origin"?** Origin = **scheme + host + port**. In the demo, the frontend at `localhost:5173` and the API at `localhost:3001` are **cross-origin**: same host, different port. [31:50](https://youtu.be/a3C1DMswClQ?t=1910)

![[CORS Simple vs Preflight Decision.excalidraw]]

## Flow 1: Simple request

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=1290">21:30</a></small>

1. The client sends the request. The **browser automatically adds `Origin`**.
2. The method is a simple one (`GET`, `POST`, `HEAD`).
3. The server checks `Origin` against its CORS policy. If allowed, it adds **`Access-Control-Allow-Origin`** to the response.
4. The browser compares: is the header present, and does it equal our origin (or `*` = all origins)?
   - ✅ Yes: the response is handed to your JavaScript.
   - ❌ No (header missing or a different origin): the browser **blocks** it. You'll see a **CORS error** in the console and Network tab.

```mermaid
sequenceDiagram
    participant JS as JS on example.com
    participant B as Browser
    participant API as api.example.com
    JS->>B: fetch GET /api/products/123
    B->>API: GET /api/products/123<br/>Origin: https://example.com
    API-->>B: 200 OK<br/>Access-Control-Allow-Origin: https://example.com
    alt header present and matches (or *)
        B-->>JS: response delivered
    else header missing or wrong
        B-->>JS: blocked, CORS error in console
    end
```

![[cors-simple-request-allowed-vs-blocked.jpg|650]]
<small>Left response: no CORS header, so it's blocked. Right response: has <code>Access-Control-Allow-Origin</code>, so it's allowed (<a href="https://youtu.be/a3C1DMswClQ?t=1420">23:40</a>)</small>

## Flow 2: Preflighted request

### When does the browser preflight?

It must be **cross-origin**, plus **any one** of these: [23:50](https://youtu.be/a3C1DMswClQ?t=1430)

1. The method is **not** `GET`, `POST` or `HEAD` (e.g. `PUT`, `DELETE`).
2. The request includes **non-simple headers**, e.g. `Authorization` or custom `X-…` headers.
3. `Content-Type` is something **other than** `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`.

![[cors-preflight-conditions.jpg|520]]

> [!warning] Practical consequence
> Sending **JSON** (`Content-Type: application/json`) alone triggers a preflight. So does sending an `Authorization` header. **Most real API calls from a frontend are preflighted.** [25:55](https://youtu.be/a3C1DMswClQ?t=1555)

### The preflight exchange

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=1580">26:20</a></small>

```http
OPTIONS /api/resource HTTP/1.1
Host: api.anotherdomain.com
Origin: https://example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Authorization
```
No body. It's just an **inquiry about capabilities**.

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Methods: PUT, DELETE
Access-Control-Allow-Headers: Authorization
Access-Control-Max-Age: 86400
```

| Response header | Browser's check |
|---|---|
| `204 No Content` | Success, with no body (the info is in the headers) |
| `Access-Control-Allow-Origin` | Is our origin allowed (or `*`)? |
| `Access-Control-Allow-Methods` | Is the method we asked about (`PUT`) in the list? |
| `Access-Control-Allow-Headers` | Is `Authorization` allowed? |
| `Access-Control-Max-Age` | Cache this preflight result for N seconds (86400 = 24 h), so we don't preflight every call. Saves bandwidth on both sides. [28:20](https://youtu.be/a3C1DMswClQ?t=1700) |

If the server doesn't handle CORS, these headers are missing and the browser **blocks the request automatically**. If every check passes, the browser sends the **original** request.

```mermaid
sequenceDiagram
    participant JS as JS on example.com
    participant B as Browser
    participant API as api.example.com
    JS->>B: fetch PUT /api/resource (JSON body + Authorization)
    Note over B: Not a simple request, so preflight first
    B->>API: OPTIONS /api/resource<br/>Origin: https://example.com<br/>Access-Control-Request-Method: PUT<br/>Access-Control-Request-Headers: Authorization
    API-->>B: 204 No Content<br/>Access-Control-Allow-Origin: https://example.com<br/>Access-Control-Allow-Methods: PUT, DELETE<br/>Access-Control-Allow-Headers: Authorization<br/>Access-Control-Max-Age: 86400
    Note over B: All checks pass (result cached for Max-Age)
    B->>API: PUT /api/resource + JSON body
    API-->>B: 200 OK + Access-Control-Allow-Origin
    B-->>JS: response delivered
```

![[cors-preflight-options-exchange.jpg|620]]
<small>Preflight, its answer, then the real PUT (<a href="https://youtu.be/a3C1DMswClQ?t=1759">29:19</a>)</small>

## Demo with Burp Suite

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=1784">29:44</a></small>

**Setup.** No code is shown (first-principles approach: understand the *what* before the *how*). **Burp Suite** is an ethical-hacking tool, used here to **intercept and visualise HTTP traffic**. The frontend runs on `localhost:5173` and the API on `localhost:3001`, with Express (`X-Powered-By: Express`).

**Simple request** [31:20](https://youtu.be/a3C1DMswClQ?t=1880)
- The request's `Origin` is the frontend (localhost, port 5173), a different port from the API, so it's cross-origin.
- The response echoes that origin in `Access-Control-Allow-Origin`, so the browser lets it through and the product renders.

![[burp-simple-cors-response.jpg]]
<small>Simple request: the response allows the frontend's origin (<a href="https://youtu.be/a3C1DMswClQ?t=1938">32:18</a>)</small>

- Then the server was changed to **stop sending** `Access-Control-Allow-Origin` (with caching disabled in DevTools). The same request now shows a **CORS error** and the browser blocks the response. [33:20](https://youtu.be/a3C1DMswClQ?t=2000)

**Preflighted request** [34:20](https://youtu.be/a3C1DMswClQ?t=2060)
- Two entries appear: first `OPTIONS` (the preflight), then the real `PUT`.
- All three preflight triggers were present: method `PUT`, an `Authorization` header, and `Content-Type: application/json`. Any one would have been enough.
- The server answered **204 No Content** with:
  - `Access-Control-Allow-Origin` set to the frontend's origin
  - `Access-Control-Allow-Methods: GET,POST,PUT,DELETE`
  - `Access-Control-Allow-Headers: Content-Type,Authorization`
  - `Access-Control-Max-Age: 0`, set to 0 only for testing, so a preflight fires every time
- Then the real `PUT` went through with its JSON body and got its response.

![[burp-preflight-options-204.jpg]]
<small>The preflight's 204 response (<a href="https://youtu.be/a3C1DMswClQ?t=2117">35:17</a>)</small>

> [!tip] The same policy in Express
> ```js
> import cors from "cors";
> app.use(cors({
>   origin: "https://example.com",          // or an array / function
>   methods: ["GET", "POST", "PUT", "DELETE"],
>   allowedHeaders: ["Content-Type", "Authorization"],
>   maxAge: 600,                             // seconds to cache the preflight
> }));
> ```

> [!warning] Gotchas worth knowing
> - **CORS protects users, not your server.** A *simple* cross-origin request still **reaches and runs on** the server. The browser only hides the response from JS. Don't rely on CORS instead of auth or CSRF protection.
> - **curl, Postman and server-to-server calls ignore CORS entirely.** It's a browser rule. "Works in Postman, fails in the browser" almost always means CORS.
> - **Cookies across origins** need `credentials: "include"` on the fetch, plus `Access-Control-Allow-Credentials: true` and an **explicit origin** on the response. `*` is not allowed with credentials.
> - Browsers **cap Max-Age**: Chromium at 2 hours, Firefox at 24 hours.
> - The CORS-safelisted request headers are `Accept`, `Accept-Language`, `Content-Language` and `Content-Type` (with the three simple values). Anything else triggers a preflight.

## Flashcards
#flashcards/http/cors

What three parts make up an origin?::Scheme, host and port.

Who enforces CORS: browser or server?::The browser. The server only declares its policy in response headers.

What header must a simple CORS response contain?::`Access-Control-Allow-Origin` with the requesting origin (or `*`).

Which methods count as "simple" for CORS?::GET, POST and HEAD.

What three conditions trigger a preflight?::A method other than GET/POST/HEAD, a non-simple header (e.g. `Authorization`), or a Content-Type other than form-urlencoded, multipart/form-data or text/plain.

Which method and status code does a successful preflight use?::Request method OPTIONS, response 204 No Content.

Which two request headers does a preflight send to describe the real request?::`Access-Control-Request-Method` and `Access-Control-Request-Headers`.

What does Access-Control-Max-Age do?::Tells the browser how long to cache the preflight result so it doesn't preflight every request.

Why does an API call work in Postman but fail in the browser?::CORS is enforced only by browsers, and the server isn't sending the right Access-Control-Allow-* headers.

---
← [[HTTP Methods and Idempotency|05 HTTP Methods]] · [[00 Understanding HTTP - Index|Index]] · [[HTTP Status Codes|07 Status Codes]] →
