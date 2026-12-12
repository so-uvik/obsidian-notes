Every HTTP request has a **method**, and the method expresses the **intent** of the request. Instead of every request meaning "do something", the method tells the server *what* you want to do with the resource.

# The Common Methods

- `GET`: fetch data. A GET should never modify anything on the server, and it usually has no body.
- `POST`: create something new. The data for the new resource goes in the body.
- `PATCH`: update **part** of a resource. Only the fields you send are changed.
- `PUT`: **replace** a resource completely. Whatever is in the body becomes the new version, and anything you left out is gone.
- `DELETE`: remove a resource.
- `OPTIONS`: ask the server what it supports. You'll mostly see this in CORS. See [[CORS and the OPTIONS Method]].

## PATCH vs PUT

This is where people slip up the most. Let's say a user edits only their city on a profile page:


![[PUT vs PATCH.excalidraw|700]]


With `PATCH`, only `city` changes. With `PUT`, the body *is* the new resource, so `name` and `email` are wiped out because they weren't sent.

>[!tip]
>Developers often use PUT when what they really mean is PATCH, which breaks the meaning of the request. Use PATCH unless you specifically need a full replacement.

# Idempotency

A method is **idempotent** if calling it many times has the same effect as calling it once.

Take a notes app as an example:


![[Idempotent vs Non-Idempotent.excalidraw|700]]


- `GET` is idempotent: fetching note 7 three times returns the same note and changes nothing.
- `PUT` is idempotent: replacing note 7 with the same data three times leaves it in the same final state.
- `DELETE` is idempotent: you can only delete note 7 once. After that it's already gone, and repeating the request doesn't change anything.
- `POST` is **not** idempotent: submitting "create note" three times creates three separate notes.

Idempotent means the **server state** ends up the same, not that the response is the same. A second `DELETE /notes/7` might return `404` instead of `204`, and it's still idempotent.

`PATCH` isn't guaranteed to be idempotent. `{ "name": "Souvik" }` is, but a patch like "increment the view count by 1" changes the result every time.

| Method               | Changes data? | Idempotent?          |
| -------------------- | ------------- | -------------------- |
| GET / HEAD / OPTIONS | No            | Yes                  |
| PUT / DELETE         | Yes           | Yes                  |
| PATCH                | Yes           | Depends on the patch |
| POST                 | Yes           | No                   |

## Why it matters

Networks fail all the time. When a request times out, clients, proxies and load balancers can **safely retry** an idempotent request. Retrying a POST is dangerous, because it might charge a card twice or create a duplicate order.

>[!tip]
>To make a POST safe to retry, many APIs (Stripe, for example) accept an `Idempotency-Key` header. The client sends a unique key with the request, and if the same key arrives again, the server returns the original result instead of creating something new.
