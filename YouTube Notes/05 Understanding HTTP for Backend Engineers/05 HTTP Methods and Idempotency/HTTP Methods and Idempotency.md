---
tags: [http, backend, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "16:23 HTTP methods"
---

# 05 · HTTP Methods and Idempotency

<div class="note-meta">Video section 16:23 – 20:07</div>

## Methods express intent [16:23](https://youtu.be/a3C1DMswClQ?t=983)

> [!cornell]
> > [!cue]
> > Why do methods exist?
> >
> > GET?
> >
> > POST?
> >
> > PATCH vs PUT?
> >
> > DELETE?
>
> > [!notes]
> > - They give every request a clear **semantic meaning** instead of one generic action.
> > - `GET`: **fetch** data. No body, must **not modify** anything.
> > - `POST`: **create** data. The body carries it.
> > - `PATCH`: **partial update**, only the fields sent change. `PUT`: **full replacement** of the resource. [17:20](https://youtu.be/a3C1DMswClQ?t=1040)
> > - `DELETE`: remove a resource.
> > - `OPTIONS` asks what the server supports → [[CORS and the OPTIONS Method]].

![[PUT vs PATCH.excalidraw]]

## The speaker's rule of thumb [17:40](https://youtu.be/a3C1DMswClQ?t=1060)

> [!cornell]
> > [!cue]
> > PATCH or PUT by default?
>
> > [!notes]
> > - Developers often write PUT when they mean PATCH, which breaks the semantics. **Use PATCH unless you have a specific use case for PUT.**

## Idempotency [18:03](https://youtu.be/a3C1DMswClQ?t=1083)

> [!cornell]
> > [!cue]
> > Define idempotent.
> >
> > Which methods are idempotent?
> >
> > Why is DELETE idempotent?
> >
> > Why isn't POST?
>
> > [!notes]
> > - Calling a method **N times** leaves the **same result** as calling it once.
> > - `GET`, `PUT`, `DELETE`.
> > - You can only delete something once. After that it's already gone, so the state stays the same.
> > - Each "create note" call creates **another** note: same request, different results. [19:00](https://youtu.be/a3C1DMswClQ?t=1140)

![[Idempotent vs Non-Idempotent.excalidraw]]

| Method | Safe (no changes) | Idempotent |
|---|---|---|
| GET / HEAD / OPTIONS | yes | yes |
| PUT / DELETE | no | yes |
| PATCH | no | depends on the patch |
| POST | no | no |

> [!extra]- Beyond the video: why it matters
> - **Retries.** Clients, proxies and load balancers can safely retry idempotent requests after a timeout. Retrying a POST can double-charge or duplicate an order.
> - **Idempotency keys** make POST retry-safe: the client sends an `Idempotency-Key` header (as Stripe's API does) and the server returns the original result instead of creating a duplicate.
> - **Same state, not same response:** a second `DELETE /notes/7` may return `404` instead of `204`. It's still idempotent.
> - **PATCH isn't guaranteed idempotent:** `{ "op": "increment" }` changes the result every time.

> [!summary] Summary
> Methods carry intent: GET reads, POST creates, PATCH partially updates, PUT replaces, DELETE removes. Prefer PATCH over PUT. GET, PUT and DELETE are idempotent, so repeating them gives the same end state. POST isn't, because each call creates something new.

## Flashcards
#flashcards/http/methods

What's the difference between PUT and PATCH?::PUT replaces the whole resource. PATCH changes only the fields sent.

By default, should you reach for PATCH or PUT?::PATCH, unless you specifically need a full replacement.

Define idempotent.::Repeating the same request any number of times leaves the server in the same state as doing it once.

Which of GET, POST, PUT and DELETE is not idempotent?::POST. Each call creates a new resource.

Why is DELETE idempotent?::Once a resource is deleted it stays deleted, so repeat calls leave the same state.

Why does idempotency matter for retries?::Idempotent requests can be retried safely after a timeout. Retrying POST risks duplicates unless you use an idempotency key.

---
[[00 Understanding HTTP - Index|Index]] · prev: [[HTTP Headers|04 HTTP Headers]] · next: [[CORS and the OPTIONS Method|06 CORS]]
