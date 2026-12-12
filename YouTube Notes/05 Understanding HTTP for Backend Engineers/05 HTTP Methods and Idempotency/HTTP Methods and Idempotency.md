---
tags: [http, backend, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "16:23 HTTP methods"
---

# 05 · HTTP Methods and Idempotency

<small>Video: <a href="https://youtu.be/a3C1DMswClQ?t=983">16:23 Methods</a> · <a href="https://youtu.be/a3C1DMswClQ?t=1083">18:03 Idempotency</a></small>

Methods express the **intent** of a request. Use `GET` to read, `POST` to create, `PATCH` for a partial update, `PUT` for a full replace and `DELETE` to remove. An **idempotent** method gives the same result no matter how many times you repeat it (GET, PUT, DELETE). POST is **not idempotent**: every call creates something new.

## Methods = intent

Instead of every request doing the same thing, the method gives each request a **clear semantic meaning**. [16:23](https://youtu.be/a3C1DMswClQ?t=983)

| Method | Intent | Body? | Notes from the video |
|---|---|---|---|
| `GET` | Fetch data | No | Must **not modify** anything on the server |
| `POST` | Create data | Yes | The body carries the new data |
| `PATCH` | Update **part** of a resource | Yes | e.g. user edits their name on a profile page |
| `PUT` | **Replace** a resource completely | Yes | Whatever is in the body replaces the old version entirely |
| `DELETE` | Remove a resource | Usually no | |
| `OPTIONS` | Ask the server what it supports | No | Used by CORS preflight → [[CORS and the OPTIONS Method]] |

> [!tip] PATCH vs PUT: the speaker's rule of thumb
> PATCH is a **selective replacement** (only the fields you send change). PUT is a **complete replacement**. Developers often use PUT when they mean PATCH, which breaks the semantics.
> **Rule: use PATCH unless you have a specific use case for PUT.** [17:20](https://youtu.be/a3C1DMswClQ?t=1040)

![[PUT vs PATCH.excalidraw]]

## Idempotent vs non-idempotent

**Idempotent:** calling the method **multiple times** gives the **same result** as calling it once. [18:03](https://youtu.be/a3C1DMswClQ?t=1083)

![[Idempotent vs Non-Idempotent.excalidraw]]

| Method | Idempotent? | Why (from the video) |
|---|---|---|
| `GET` | ✅ | Fetching any number of times returns the same data and changes nothing |
| `PUT` | ✅ | Replacing old data with the same new data N times leaves the same end state |
| `DELETE` | ✅ | You can only delete a resource once. After that it's already gone, so the state stays the same |
| `POST` | ❌ | Submitting "create note" twice creates **two** notes: different results for the same request [19:00](https://youtu.be/a3C1DMswClQ?t=1140) |

> [!tip] Why idempotency matters in practice
> - **Retries.** Networks fail. Clients, proxies and load balancers can safely **retry idempotent requests** automatically. Retrying a POST might double-charge a card or create duplicate orders.
> - **Making POST safe to retry:** APIs like Stripe accept an `Idempotency-Key` header. The server remembers the key and returns the original result instead of creating a duplicate.
> - **Idempotent ≠ same response.** A second `DELETE /notes/7` may return `404` instead of `204`. It's still idempotent, because the **server state** is the same.
> - **Safe methods** (`GET`, `HEAD`, `OPTIONS`) don't change server state at all. All safe methods are idempotent, but not all idempotent methods are safe (PUT, DELETE).
> - **PATCH is not guaranteed idempotent.** `{ "op": "increment", "field": "views" }` changes the result every time, while `{ "name": "Souvik" }` happens to be idempotent.

| Method | Safe | Idempotent |
|---|---|---|
| GET / HEAD / OPTIONS | ✅ | ✅ |
| PUT / DELETE | ❌ | ✅ |
| PATCH | ❌ | ⚠️ depends on the patch |
| POST | ❌ | ❌ |

## Flashcards
#flashcards/http/methods

What's the difference between PUT and PATCH?::PUT replaces the whole resource. PATCH changes only the fields sent.

By default, should you reach for PATCH or PUT?::PATCH, unless you specifically need a full replacement.

Define idempotent.::Repeating the same request any number of times leaves the server in the same state as doing it once.

Which of GET, POST, PUT and DELETE is not idempotent?::POST. Each call creates a new resource.

Why is DELETE idempotent?::Once a resource is deleted it stays deleted, so repeat calls leave the same state.

Why does idempotency matter for retries?::Idempotent requests can be retried safely after a timeout. Retrying POST risks duplicates unless you use an idempotency key.

---
← [[HTTP Headers|04 HTTP Headers]] · [[00 Understanding HTTP - Index|Index]] · [[CORS and the OPTIONS Method|06 CORS]] →
