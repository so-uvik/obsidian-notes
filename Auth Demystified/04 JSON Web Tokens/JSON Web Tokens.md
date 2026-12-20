A **JSON Web Token (JWT)** is a small, signed piece of JSON that says who you are. The server gives it to you at login, you send it back with each request, and the server can check it **without looking anything up**: everything it needs is inside the token.

# Why JWTs appeared

By the mid-2000s web apps had become globally distributed, and stateful [[Sessions]] started to hurt:

- `Memory`: keeping session data for millions of users on the server side costs a lot.
- `Replication`: with servers in several regions, every session has to be synchronised between them, which adds delay and consistency problems.

Developers wanted a way to move that state off the server while keeping it secure. JWTs were standardised in 2015 (RFC 7519) as a **stateless** way to pass **claims** (statements about a user) between two parties.

# What a JWT looks like

A JWT is three base64url-encoded parts joined by dots: `header.payload.signature`.


![[Anatomy of a JWT.sketch|700]]


- `Header`: metadata about the token, mainly the signing algorithm (`alg`), such as `HS256`.
- `Payload`: the claims. The common ones are:
  - `sub` (subject): the user's ID. It can be your database's ID or the ID from an auth provider.
  - `iat` (issued at): when the token was created, as a Unix timestamp.
  - `exp` (expires): when it stops being valid.
  - Anything else you need, such as `name` or `role`.
- `Signature`: computed from the header, the payload and a **secret key** that only the server knows. If anyone changes a single character of the header or payload, the signature no longer matches and verification fails.

You can paste any token into jwt.io to decode it:


![[jwt-io-encoded-and-decoded.jpg|700]]


The colours match the three parts: the red header, the purple payload and the cyan signature on the left decode into the panels on the right.

>[!Caution]
>Base64url is an encoding, not encryption. Anyone holding a JWT can read its payload, so never put passwords or other secrets in it. The signature only proves the contents weren't changed.

`HS256` uses one shared secret to both sign and verify. With `RS256` or `ES256`, the server signs with a private key and other services verify with the matching public key, so they never hold anything that could create tokens.

# Why people like them

- `Stateless`: no session store and no lookup per request, so no storage cost.
- `Scalable`: any server, in any region or microservice, can verify a token as long as it has the key. A cookie set for one domain doesn't automatically reach another service; a JWT can be sent to any of them.
- `Portable`: a JWT is a compact, URL-safe string. It fits in an `Authorization` header, a cookie, or a URL.

>[!Caution]
>A JWT can be kept in `localStorage`, but any script running on the page (including injected XSS code) can read it from there. An `HttpOnly` cookie is safer; see [[Cookies]].

# The catch

- `Token theft`: a JWT is a bearer token, so whoever holds it *is* you until it expires.
- `Revocation`: the server keeps no record of issued tokens, so it can't cancel one early. The only server-side "off switch" is changing the secret key, which logs out **every** user at once.

The usual fixes are short-lived access tokens (minutes) paired with longer-lived refresh tokens that the server *can* revoke, or a **denylist**:


![[JWT Denylist Check.sketch|700]]


After the signature checks out, the server looks up the token's ID in a fast store like Redis. If it's listed (the account was hacked, the user logged out everywhere), the request is refused.

That raises an awkward question: if you look something up on every request anyway, why not use stateful sessions in the first place? It's a common debate, and both answers are reasonable; see [[Stateful vs Stateless Authentication]].

>[!tip]
>Build your own auth while you're learning, because that's how you understand the trade-offs. For a real product, an auth provider such as Auth0 or Clerk handles hashing, salting, token rotation and the rest. That's their full-time job.
