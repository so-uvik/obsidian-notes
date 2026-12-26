There are four main ways a backend authenticates requests:

- `Stateful`: the server keeps a record of every logged-in user (sessions).
- `Stateless`: the user carries a signed token that proves who they are (JWTs).
- `API keys`: for programs rather than people. See [[API Keys]].
- `OAuth 2.0`: for logging in through, or accessing data on, another platform. See [[OAuth]].

This note compares the first two, the ones you'll build most often.

# Stateful authentication

1. The client sends an email and password.
2. The server checks them, creates a session ID, and stores the ID plus the user's data in a store, usually Redis because it's fast.
3. The server returns the ID in an `HttpOnly` cookie, so JavaScript can't read it.
4. Every later request carries the cookie. The server looks the ID up, checks it exists and hasn't expired, and knows who's calling.

The full sequence is drawn in [[Sessions]]. The ID is usually a cryptographically random string, but some setups store a JWT the same way.

# Stateless authentication


![[Stateless JWT Flow.sketch|700]]


1. The client sends an email and password.
2. The server checks them and creates a JWT containing the user's ID and role, signed with its **secret key**. The key has to be stored securely, because anyone who has it can create valid tokens.
3. The server returns the JWT.
4. On every later request the client sends it, normally as `Authorization: Bearer <token>`.
5. The server verifies the signature with its key and reads the user ID straight from the token. If verification fails, it responds with `401`.

```http
GET /orders HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI0MiIsInJvbGUiOiJ1c2VyIn0.Sfl...
```

It's called stateless because the server stores nothing: everything it needs is inside the token.

# Comparing them

|                                               | Stateful (sessions)                               | Stateless (JWTs)                             |
| --------------------------------------------- | ------------------------------------------------- | -------------------------------------------- |
| Where the state lives                         | On the server, in a session store                 | In the token the client holds                |
| Per-request cost                              | One store lookup                                  | Verifying a signature, no lookup             |
| Logging someone out / revoking access         | Delete the session, effective immediately         | Hard: the token stays valid until it expires |
| Real-time view of who's logged in             | Yes                                               | No                                           |
| Scaling across many servers and regions       | Every server needs the shared store; adds latency | Any server with the key can verify           |
| Works without cookies (mobile, other servers) | Awkward                                           | Natural                                      |

Neither is "better". Stateful gives you **control**, stateless gives you **scale**: the weaknesses of one are the strengths of the other.

>[!tip]
>For most web apps, stateful sessions are the better default: they're simpler to secure and you can revoke access instantly. Reach for stateless tokens when you really have many servers, many regions, or clients without cookies.

# Mixing both

Many systems use each where it fits: **stateful sessions for the browser app**, and **stateless tokens for mobile apps and third-party integrations**. You get instant revocation where most users are, and easy scaling where it matters. A decision guide for all four methods is in [[Choosing an Auth Method]].
