Every response starts with a **status code**: a 3-digit number that summarises what happened to the request.

# Why Status Codes Exist

Without status codes, the client would have to guess what happened by inspecting the body. "If it worked I'd expect this structure, and if it crashed maybe I get `null`..." That's fragile and inconsistent.

A status code gives a quick, standard answer that the client can act on directly:

- `401` from any request → log the user out and ask them to sign in again.
- `400` after submitting a form → show the user what's wrong and let them fix it.

Status codes are also **standard** across every language and framework. Whether the server is written in Go, Python, Rust or Node, `200` means success and `201` means something was created, so clients behave the same way everywhere.

# The Five Families

The first digit tells you the category:

![[Status Code Families.excalidraw|700]]

## 1xx: Informational

Rare in day-to-day backend work.

- `100 Continue`: used for large uploads. The client sends just the headers first, and the server replies "go ahead" before the client sends the (big) body.
- `101 Switching Protocols`: the server agrees to switch protocols, typically when upgrading an HTTP connection to a **WebSocket**.

## 2xx: Success

- `200 OK`: the request worked. This is the default for successful `GET`s and most other operations.
- `201 Created`: a new resource was created, typically after a `POST`.
- `204 No Content`: it worked, but there's nothing to send back. CORS preflights return this, and so do many `DELETE`s.

## 3xx: Redirection

- `301 Moved Permanently`: the resource has a new URL for good, so use the new one from now on. Say you rename the route `/user` to `/person`; old clients can still be redirected to the new one.
- `302 Found`: a **temporary** redirect. Keep using the original URL in future. Useful for things like sending a route somewhere else during a short campaign.
- `304 Not Modified`: nothing changed since you last fetched it, so use your cached copy. See [[HTTP Caching]].

## 4xx: Client Errors

The client did something wrong. These are the ones you'll write the most.

- `400 Bad Request`: the data is invalid. For example, the server expected a number and got an array, or expected an email and got a phone number.
- `401 Unauthorized`: the client isn't **authenticated**. The token is missing, invalid or expired.
- `403 Forbidden`: the client *is* authenticated but isn't **allowed** to do this, e.g. user A trying to delete user B's resource.
- `404 Not Found`: the resource doesn't exist. The URL is wrong, or the resource was deleted.
- `405 Method Not Allowed`: the route exists, but not for this method, e.g. sending a `PUT` to a route that only accepts `GET` and `POST`. Often it's just a typo on the frontend (PATCH vs PUT).
- `409 Conflict`: the request clashes with the current state, e.g. creating a folder with a name that already exists when names must be unique.
- `429 Too Many Requests`: the client hit a **rate limit**, e.g. more than 60 requests per second.

`401` is a confusing name. It really means *unauthenticated* ("I don't know who you are"). `403` is the actual "unauthorised" ("I know who you are, and you can't do this").

## 5xx: Server Errors

Something went wrong on the server's side.

- `500 Internal Server Error`: something unexpected broke, like an unhandled exception. Return this instead of letting the request hang or sending an empty response.
- `501 Not Implemented`: the server doesn't support this method or feature.
- `502 Bad Gateway`: a proxy or load balancer (like nginx) got an **invalid** response from the server behind it.
- `503 Service Unavailable`: the server is overloaded or down for maintenance. Try again later.
- `504 Gateway Timeout`: a proxy or load balancer got **no response in time** from the server behind it.

>[!Caution]
>A `500` response should just say something like "Internal Server Error". Never send stack traces or error details to the client; they leak information about your system.

# Which Code Should My API Return?

A rough decision path for a typical API request:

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

>[!tip]
>A few more codes worth knowing:
>- `307` and `308` are the strict versions of `302` and `301`. They guarantee the method and body are kept, so a POST stays a POST after the redirect.
>- `422 Unprocessable Content` is a popular alternative to `400` for validation errors.
>- Send a `Retry-After` header with `429` and `503`, so clients know when to try again.
