If you've built a frontend that talks to an API, you've almost certainly hit a **CORS error** at some point. This note covers why it happens and how the browser and server negotiate it. For what this looks like with real traffic, see [[CORS Demo with Burp Suite]].

# The OPTIONS Method

`OPTIONS` is an HTTP method that asks the server what it supports for a given URL: which methods, which headers, and so on. You'll rarely send one yourself, but you'll see them all the time in the Network tab as **preflight requests**, which are part of CORS.

# Same-Origin Policy

By default, browsers don't let a web page read responses from a **different origin** than the one the page itself was loaded from.

An origin is the combination of **scheme + host + port**:

```
https://example.com        page
https://api.example.com    different host   -> different origin
http://example.com         different scheme -> different origin
https://example.com:8080   different port   -> different origin
```

A very common case in development: your frontend runs on `localhost:5173` and your API on `localhost:3001`. Same host, different port, so they're different origins.

# CORS

**CORS (Cross-Origin Resource Sharing)** is the mechanism that relaxes the same-origin policy. It lets a server declare which origins may access its resources, and how. The **browser** enforces it, based on headers the server sends back.

There are two flows, depending on what kind of request is being made:

![[CORS Simple vs Preflight Decision.excalidraw|700]]

## Simple Requests

1. The browser sends the request and automatically adds an `Origin` header with the page's origin.
2. The server checks that origin against its CORS policy. If it's allowed, it adds an `Access-Control-Allow-Origin` header to the response.
3. The browser checks the response. Is the header there, and does it equal our origin (or `*`, which means "anyone")?
   - Yes: the response is handed to your JavaScript.
   - No: the browser blocks it, and you see a CORS error in the console.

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

Here's the same request with two different responses. The one on the left has no CORS header, so it's blocked; the one on the right has it, so it's allowed:

![[cors-simple-request-allowed-vs-blocked.jpg|700]]

## Preflighted Requests

For anything that isn't a simple request, the browser first asks for permission with an `OPTIONS` request, called a **preflight**. It does this when the request is cross-origin **and** any one of these is true:

1. The method is not `GET`, `POST` or `HEAD` (e.g. `PUT`, `DELETE`).
2. It has headers outside the basic, "safelisted" set (`Accept`, `Accept-Language`, `Content-Language`, `Content-Type`). Common culprits are `Authorization` and custom `X-...` headers.
3. The `Content-Type` is something other than `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`.

![[cors-preflight-conditions.jpg|700]]

>[!Caution]
>Sending JSON (`Content-Type: application/json`) is enough on its own to trigger a preflight. So is sending an `Authorization` header. That means most real API calls from a frontend are preflighted.

### The preflight exchange

The preflight has no body. It just describes the real request that's coming:

```http
OPTIONS /api/resource HTTP/1.1
Origin: https://example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Authorization
```

If the server allows it, it answers with `204 No Content`. The answer lives entirely in the headers:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Methods: PUT, DELETE
Access-Control-Allow-Headers: Authorization
Access-Control-Max-Age: 86400
```

The browser checks:

- Is our origin in `Access-Control-Allow-Origin`?
- Is `PUT` in `Access-Control-Allow-Methods`?
- Is `Authorization` in `Access-Control-Allow-Headers`?

If everything passes, the browser sends the real request. If the server doesn't handle CORS at all, these headers are missing and the real request is never sent.

`Access-Control-Max-Age` tells the browser how long it can cache this answer, in seconds (86400 is 24 hours), so it doesn't need to preflight every single call.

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

The whole exchange written out: the preflight, its answer, then the real `PUT`:

![[cors-preflight-options-exchange.jpg|700]]

# Things Worth Knowing

>[!Caution]
>CORS protects **users**, not your server. A simple cross-origin request still reaches your server and runs; the browser only hides the response from the page. Don't treat CORS as a replacement for authentication.

- CORS is a browser rule. curl, Postman and server-to-server calls ignore it completely. If something works in Postman but fails in the browser, it's almost always missing CORS headers.
- To send cookies across origins, the fetch needs `credentials: "include"`. The server must also send `Access-Control-Allow-Credentials: true` together with an explicit origin; `*` isn't allowed in that case.
- Browsers cap `Access-Control-Max-Age`: Chromium at 2 hours, Firefox at 24 hours.

>[!tip]
>In Express, the `cors` package handles all of this:
>```js
>import cors from "cors";
>app.use(cors({
>  origin: "https://example.com",
>  methods: ["GET", "POST", "PUT", "DELETE"],
>  allowedHeaders: ["Content-Type", "Authorization"],
>  maxAge: 600,
>}));
>```
