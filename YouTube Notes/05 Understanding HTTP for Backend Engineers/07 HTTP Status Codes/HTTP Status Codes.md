---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "38:51 Response status codes"
---

# 07 · HTTP Status Codes

> [!abstract] TL;DR
> A status code is a **standardised 3-digit summary** of what happened, so the client can react without parsing the body. The first digit gives the family: **1xx** informational, **2xx** success, **3xx** redirection, **4xx** client error, **5xx** server error. About 20 codes cover 95% of real work.
>
> ▶ Watch: [38:51 Status codes](https://youtu.be/a3C1DMswClQ?t=2331) · [52:20 Demo](https://youtu.be/a3C1DMswClQ?t=3140)

---

## Why status codes exist

[▶ 38:51](https://youtu.be/a3C1DMswClQ?t=2331)

- **Quick, standard outcome.** Without them, clients would have to **guess** from the body ("if it worked I'd expect this structure, if it crashed maybe `null`…"), which is inconsistent and inefficient.
- **Actionable errors.** The client can branch on the code. [▶ 39:46](https://youtu.be/a3C1DMswClQ?t=2386)
  - `401` → log the user out and ask them to sign in again.
  - `400` from a form submission → ask the user to fix the form and resubmit.
- **Standardisation.** Python, Go, Rust, JavaScript, Ruby: every server follows the same rules. Success returns `200`, creating something returns `201`. [▶ 40:20](https://youtu.be/a3C1DMswClQ?t=2420)

![[Status Code Families.excalidraw]]

---

## The codes you'll actually use

### 1xx: Informational (rare day to day) [▶ 41:37](https://youtu.be/a3C1DMswClQ?t=2497)
| Code | Meaning | When |
|---|---|---|
| `100 Continue` | Headers received, go ahead and send the body | Large uploads: the client sends headers first, and the server OKs before the body is sent |
| `101 Switching Protocols` | Switching protocols as the client asked | Upgrading HTTP → **WebSocket** |

### 2xx: Success [▶ 42:25](https://youtu.be/a3C1DMswClQ?t=2545)
| Code | Meaning | When |
|---|---|---|
| `200 OK` | Success, here's the resource / result | Successful `GET`, most operations |
| `201 Created` | A **new resource** was created | `POST`, new form submissions |
| `204 No Content` | Success, **nothing to return** | CORS preflight responses, often `DELETE` |

### 3xx: Redirection [▶ 43:30](https://youtu.be/a3C1DMswClQ?t=2610)
| Code | Meaning | When |
|---|---|---|
| `301 Moved Permanently` | The resource has a **new URL for good**. Use it from now on | Renamed `/user` → `/person`. Keep old clients working by redirecting |
| `302 Found` | **Temporary** redirect. Keep using the original URL later | Send a route somewhere else during a few-hour campaign, then revert |
| `304 Not Modified` | Unchanged since you last fetched it, so **use your cached copy** | Conditional `GET` with ETags → [[HTTP Caching]] |

### 4xx: Client errors (you'll write these the most) [▶ 46:00](https://youtu.be/a3C1DMswClQ?t=2760)
| Code | Meaning | Example from the video |
|---|---|---|
| `400 Bad Request` | Invalid or illogical data | Expected a number, got an array. Expected an email, got a phone number |
| `401 Unauthorized` | **Not authenticated**: credentials missing, invalid or expired | JWT expired or not sent |
| `403 Forbidden` | Authenticated, but **not permitted** | User A tries to delete user B's resource |
| `404 Not Found` | The resource doesn't exist (wrong URL or deleted) | |
| `405 Method Not Allowed` | The route doesn't accept this method | `PUT` on a route that only accepts `GET`/`POST`, often a frontend typo (PATCH vs PUT) |
| `409 Conflict` | Conflicts with the current state | Folder names must be unique, and that name already exists |
| `429 Too Many Requests` | **Rate limit** exceeded | Limit of 60 requests per second per client, exceeded |

### 5xx: Server errors [▶ 49:45](https://youtu.be/a3C1DMswClQ?t=2985)
| Code | Meaning | Notes |
|---|---|---|
| `500 Internal Server Error` | Something unexpected broke (an unhandled exception) | Return this instead of hanging or sending an empty response |
| `501 Not Implemented` | The server doesn't support this method or feature (yet) | |
| `502 Bad Gateway` | A proxy (nginx, load balancer) got an **invalid response** from the upstream server | Usually produced by proxies, not your code |
| `503 Service Unavailable` | Temporarily can't handle it (overload, maintenance) | "Try again later" |
| `504 Gateway Timeout` | A proxy got **no response in time** from the upstream server | e.g. nginx waiting on your crashed or slow app |

![[status-codes-board.jpg|520]]
*The board from the video ([51:50](https://youtu.be/a3C1DMswClQ?t=3110))*

---

## Which code should my API return?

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
*My summary of the guidance in the video; the order of checks is a common convention.*

---

## Demo

[▶ 52:20](https://youtu.be/a3C1DMswClQ?t=3140)

- A small frontend fires one request per status code against a mock server.
- Every request is preceded by an **`OPTIONS` preflight**, because frontend and API are cross-origin → [[CORS and the OPTIONS Method]].
- Response bodies mirror the code, e.g. `{"message": "Request was successful", "statusCode": 200}`, `"Resource already exists"` for 409, `"Service unavailable, please try again later"` for 503.
- The 500 response just says **"Internal Server Error"**, with **no details, for security reasons**. Never leak stack traces to clients.

> [!note] Beyond the video
> - **`307` / `308`** are the "strict" versions of 302/301: they guarantee the **method and body are kept** (a POST stays a POST). With 301/302, clients may switch a POST to a GET.
> - **`401` is misnamed:** it really means *unauthenticated*. `403` is the true "unauthorised".
> - **`422 Unprocessable Content`** is a popular alternative to `400` for validation errors (the JSON parsed fine but the values are invalid).
> - Pair **`429`** and **`503`** with a `Retry-After` header so well-behaved clients know when to come back.

---

## Quick recall

> [!question]- 401 vs 403?
> 401: not authenticated (no, invalid or expired credentials). 403: authenticated but not permitted.

> [!question]- 301 vs 302?
> 301: moved permanently, so use the new URL from now on. 302: temporary, so keep using the original URL.

> [!question]- When do you return 201 vs 204?
> 201 when a new resource was created (POST). 204 when it succeeded but there's no body (DELETE, preflight).

> [!question]- 502 vs 504?
> Both come from a proxy or load balancer. 502: the upstream sent an invalid response. 504: the upstream didn't respond in time.

> [!question]- What would you return when a user creates a folder whose name already exists?
> 409 Conflict.

---
← [[CORS and the OPTIONS Method|06 CORS]] · [[00 Understanding HTTP - Index|Index]] · [[HTTP Caching|08 HTTP Caching]] →
