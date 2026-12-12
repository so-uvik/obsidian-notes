---
tags: [http, backend, cors, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "20:07 OPTIONS method and CORS workflow"
---

# 06 · CORS and the OPTIONS Method

<div class="note-meta">Video section 20:07 – 38:51 (theory to 29:44, then a Burp Suite demo)</div>

## OPTIONS and the same-origin policy [20:07](https://youtu.be/a3C1DMswClQ?t=1207)

> [!cornell]
> > [!cue]
> > What does OPTIONS do?
> >
> > What does the same-origin policy block?
> >
> > What is CORS?
> >
> > What makes two origins different?
>
> > [!notes]
> > - Asks the server about its **capabilities** for a URL. You'll rarely call it yourself, but you'll see it in the Network tab as **preflight** requests.
> > - Browsers stop a page from making requests to a **different domain** than the one that served it.
> > - **Cross-Origin Resource Sharing**: a **browser-enforced** mechanism that lets servers declare **who** may access their resources and **how**.
> > - Scheme + host + port. In the demo, `localhost:5173` (frontend) and `localhost:3001` (API) differ by port, so they're cross-origin.

![[CORS Simple vs Preflight Decision.excalidraw]]

## Flow 1: simple request [21:30](https://youtu.be/a3C1DMswClQ?t=1290)

> [!cornell]
> > [!cue]
> > What does the browser add automatically?
> >
> > What must the response contain?
> >
> > What if it doesn't?
>
> > [!notes]
> > - An `Origin` header with the page's origin. The method is a simple one: GET, POST or HEAD.
> > - `Access-Control-Allow-Origin` equal to our origin, or `*` for all origins.
> > - The browser **blocks** the response and logs a **CORS error** in the console and Network tab.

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

![[cors-simple-request-allowed-vs-blocked.jpg|620]]
<div class="fig-caption">Left response has no CORS header, so it's blocked. Right response has one, so it's allowed. <a href="https://youtu.be/a3C1DMswClQ?t=1420">23:40</a></div>

## Flow 2: preflighted request [23:50](https://youtu.be/a3C1DMswClQ?t=1430)

> [!cornell]
> > [!cue]
> > When does the browser preflight?
> >
> > Which everyday API call always triggers it?
>
> > [!notes]
> > Cross-origin **and any one** of:
> > 1. Method is not GET, POST or HEAD (e.g. `PUT`, `DELETE`).
> > 2. **Non-simple headers**, e.g. `Authorization`, `X-Custom-Header`.
> > 3. `Content-Type` other than `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`.
> >
> > Sending **JSON** alone triggers it, and so does an `Authorization` header. Most real API calls from a frontend are preflighted.

![[cors-preflight-conditions.jpg|520]]
<div class="fig-caption">The three triggers, <a href="https://youtu.be/a3C1DMswClQ?t=1449">24:09</a></div>

## The preflight exchange [26:20](https://youtu.be/a3C1DMswClQ?t=1580)

> [!cornell]
> > [!cue]
> > What does the OPTIONS request ask?
> >
> > What status code does a good preflight return?
> >
> > What does the browser check?
> >
> > What does Max-Age do?
>
> > [!notes]
> > - `Access-Control-Request-Method: PUT` and `Access-Control-Request-Headers: Authorization`, plus `Origin`. **No body.**
> > - **204 No Content**: success, with all the information in the headers.
> > - Allow-**Origin** includes us, Allow-**Methods** includes PUT, Allow-**Headers** includes Authorization. All pass, so the real request is sent. Headers missing means **blocked**.
> > - Caches the preflight result (86400 s = 24 h) so the browser doesn't preflight every call. [28:20](https://youtu.be/a3C1DMswClQ?t=1700)

```http
OPTIONS /api/resource HTTP/1.1
Origin: https://example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Authorization

HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Methods: PUT, DELETE
Access-Control-Allow-Headers: Authorization
Access-Control-Max-Age: 86400
```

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

![[cors-preflight-options-exchange.jpg|600]]
<div class="fig-caption">Preflight, its answer, then the real PUT, <a href="https://youtu.be/a3C1DMswClQ?t=1759">29:19</a></div>

## Demo with Burp Suite [29:44](https://youtu.be/a3C1DMswClQ?t=1784)

> [!cornell]
> > [!cue]
> > What is Burp Suite used for here?
> >
> > What happened when the server stopped sending Allow-Origin?
> >
> > What did the demo preflight return?
>
> > [!notes]
> > - An ethical-hacking tool, used to **intercept and view HTTP traffic**. No code is shown: understand the *what* before the *how*.
> > - Simple GET: the response carried `Access-Control-Allow-Origin` for the frontend's origin, so the product rendered. Without the header the **same request failed with a CORS error**. [33:20](https://youtu.be/a3C1DMswClQ?t=2000)
> > - The `PUT` (with `Authorization` and a JSON body) first sent `OPTIONS`, which got **204** with Allow-Methods `GET,POST,PUT,DELETE`, Allow-Headers `Content-Type,Authorization` and `Max-Age: 0` (testing only, so it preflights every time). Then the real PUT went through. [34:20](https://youtu.be/a3C1DMswClQ?t=2060)

![[burp-simple-cors-response.jpg]]
<div class="fig-caption">Simple request: the response allows the frontend's origin, <a href="https://youtu.be/a3C1DMswClQ?t=1938">32:18</a></div>

![[burp-preflight-options-204.jpg]]
<div class="fig-caption">The preflight's 204 response, <a href="https://youtu.be/a3C1DMswClQ?t=2117">35:17</a></div>

> [!extra]- Beyond the video: gotchas
> - **CORS protects users, not your server.** A simple cross-origin request still reaches and runs on the server; the browser only hides the response. It's no substitute for auth or CSRF protection.
> - **curl, Postman and server-to-server calls ignore CORS.** "Works in Postman, fails in the browser" almost always means CORS headers.
> - **Cookies across origins** need `credentials: "include"` on the fetch, plus `Access-Control-Allow-Credentials: true` and an explicit origin (not `*`).
> - Browsers cap `Max-Age`: Chromium at 2 hours, Firefox at 24 hours.
> - Express: `app.use(cors({ origin: "https://example.com", methods: ["GET","POST","PUT","DELETE"], allowedHeaders: ["Content-Type","Authorization"], maxAge: 600 }))`.

> [!summary] Summary
> Browsers block cross-origin responses unless the server opts in with `Access-Control-Allow-Origin`. Simple requests go straight out and the browser checks that header. A non-simple method, a non-simple header or a non-form Content-Type (e.g. JSON) triggers an OPTIONS preflight. The server must answer it with matching Allow-Origin/Methods/Headers before the real request is sent.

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
[[00 Understanding HTTP - Index|Index]] · prev: [[HTTP Methods and Idempotency|05 HTTP Methods]] · next: [[HTTP Status Codes|07 Status Codes]]
