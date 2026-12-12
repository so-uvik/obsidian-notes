---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "38:51 Response status codes"
---

# 07 · HTTP Status Codes

<div class="note-meta">Video section 38:51 – 55:20 (demo from 52:20)</div>

## Why status codes exist [38:51](https://youtu.be/a3C1DMswClQ?t=2331)

> [!cornell]
> > [!cue]
> > What problem do status codes solve?
> >
> > How does a client use them?
> >
> > Why does standardisation matter?
>
> > [!notes]
> > - A **quick, standard summary** of the outcome. Without them clients would have to guess from the body's shape.
> > - They branch on the code. `401` means log out and ask to sign in again. `400` on a form means ask the user to fix it. [39:46](https://youtu.be/a3C1DMswClQ?t=2386)
> > - Go, Python, Rust, Node: every server speaks the same codes, so clients behave the same everywhere. [40:20](https://youtu.be/a3C1DMswClQ?t=2420)

![[Status Code Families.excalidraw]]

## 1xx and 2xx [41:37](https://youtu.be/a3C1DMswClQ?t=2497)

> [!cornell]
> > [!cue]
> > 100 Continue?
> >
> > 101 Switching Protocols?
> >
> > 200 vs 201 vs 204?
>
> > [!notes]
> > - Large uploads: the client sends headers first, and the server says "go ahead" before the body is sent.
> > - Switching as the client asked, e.g. HTTP → **WebSocket**.
> > - `200 OK`: success with a result. `201 Created`: a new resource exists (POST). `204 No Content`: success with no body (preflights, often DELETE). [42:25](https://youtu.be/a3C1DMswClQ?t=2545)

## 3xx redirection [43:30](https://youtu.be/a3C1DMswClQ?t=2610)

> [!cornell]
> > [!cue]
> > 301 vs 302?
> >
> > 304?
>
> > [!notes]
> > - `301 Moved Permanently`: the new URL is for good. Use it from now on (e.g. `/user` renamed to `/person`). `302 Found`: a **temporary** redirect, so keep using the original later (e.g. a few-hour campaign).
> > - `304 Not Modified`: unchanged since you last fetched it, so use your cached copy → [[HTTP Caching]]. [45:15](https://youtu.be/a3C1DMswClQ?t=2715)

## 4xx client errors [46:00](https://youtu.be/a3C1DMswClQ?t=2760)

> [!cornell]
> > [!cue]
> > 400?
> >
> > 401 vs 403?
> >
> > 404 vs 405?
> >
> > 409?
> >
> > 429?
>
> > [!notes]
> > - **Bad Request**: invalid data, e.g. expected a number and got an array, or expected an email and got a phone number.
> > - **401**: not authenticated (JWT missing or expired). **403**: authenticated but not allowed (user A deleting user B's resource).
> > - **404**: the resource doesn't exist. **405**: the route exists but not for this method (PUT on a GET/POST route, often a PATCH vs PUT typo).
> > - **Conflict** with current state, e.g. folder names must be unique and the name is taken.
> > - **Too Many Requests**: a rate limit was exceeded (e.g. 60 requests per second). [49:05](https://youtu.be/a3C1DMswClQ?t=2945)

## 5xx server errors [49:45](https://youtu.be/a3C1DMswClQ?t=2985)

> [!cornell]
> > [!cue]
> > 500?
> >
> > 501?
> >
> > 502 vs 504?
> >
> > 503?
>
> > [!notes]
> > - **Internal Server Error**: something unexpected broke. Return it instead of hanging or sending an empty response.
> > - **Not Implemented**: the server doesn't support this method or feature yet.
> > - Both come from a **proxy or load balancer** (nginx). **502**: the upstream sent an *invalid* response. **504**: the upstream sent *no response in time*.
> > - **Service Unavailable**: overloaded or in maintenance. Try again later.

```mermaid
flowchart TD
    A["Request arrives"] --> R{"Over the rate limit?"}
    R -- yes --> E429["429 Too Many Requests"]
    R -- no --> B{"Route exists?"}
    B -- no --> E404["404 Not Found"]
    B -- "yes, wrong method" --> E405["405 Method Not Allowed"]
    B -- yes --> C{"Authenticated?"}
    C -- "no or expired token" --> E401["401 Unauthorized"]
    C -- yes --> D{"Allowed to do this?"}
    D -- no --> E403["403 Forbidden"]
    D -- yes --> V{"Valid input?"}
    V -- no --> E400["400 Bad Request"]
    V -- yes --> K{"Clashes with existing data?"}
    K -- yes --> E409["409 Conflict"]
    K -- no --> X{"Did it succeed?"}
    X -- "unexpected crash" --> E500["500 Internal Server Error"]
    X -- "read or updated" --> S200["200 OK"]
    X -- "created" --> S201["201 Created"]
    X -- "done, nothing to return" --> S204["204 No Content"]
```
<div class="fig-caption">Which code should my API return? My summary of the video's guidance; the order of checks is a common convention.</div>

## Demo [52:20](https://youtu.be/a3C1DMswClQ?t=3140)

> [!cornell]
> > [!cue]
> > Why did every request show an OPTIONS first?
> >
> > What should a 500 body contain?
>
> > [!notes]
> > - The frontend and the mock API are cross-origin, so each request was preflighted → [[CORS and the OPTIONS Method]].
> > - Just "Internal Server Error". **No details, for security.** Never leak stack traces to clients.

> [!extra]- Beyond the video
> - `307` / `308` are the strict versions of 302 / 301: they guarantee the method and body are kept (a POST stays a POST).
> - `401` is misnamed: it really means *unauthenticated*. `403` is the true "unauthorised".
> - `422 Unprocessable Content` is a popular alternative to `400` for validation errors.
> - Pair `429` and `503` with a `Retry-After` header.

> [!summary] Summary
> The first digit gives the family: 1xx info, 2xx success, 3xx redirect, 4xx the client should fix something, 5xx the server or something behind it failed. Around 20 codes cover nearly everything. The key pairs to keep straight are 401/403, 404/405, 301/302 and 502/504.

## Flashcards
#flashcards/http/status-codes

What do the five status code families mean?::1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error.

401 vs 403?::401: not authenticated (missing/invalid/expired credentials). 403: authenticated but not permitted.

301 vs 302?::301: moved permanently, use the new URL from now on. 302: temporary, keep using the original.

When do you return 201 vs 204?::201 when a new resource was created (POST). 204 for success with no body (DELETE, preflight).

502 vs 504?::Both come from a proxy/load balancer. 502: the upstream sent an invalid response. 504: the upstream didn't respond in time.

What status for a duplicate folder name?::409 Conflict.

What status when a client exceeds a rate limit?::429 Too Many Requests.

What does 101 Switching Protocols typically do?::Upgrades the connection, e.g. HTTP to WebSocket.

What does 405 mean?::The route exists but doesn't accept this HTTP method.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[CORS and the OPTIONS Method|06 CORS]] · next: [[HTTP Caching|08 HTTP Caching]]
