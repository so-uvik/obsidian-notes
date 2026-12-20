With four ways to authenticate on the table, the choice mostly comes down to one question: **who is calling your API?**


![[Auth Method Decision.sketch|700]]


- `Stateful sessions`: your own web app running in a browser, which covers most SaaS products. User data lives on the server, a cookie carries the session ID, and you can log anyone out instantly. See [[Sessions]].
- `Stateless JWTs`: APIs called by mobile apps or other services, and systems spread over many servers or regions. The token carries the user's details, so no shared session store is needed. See [[JSON Web Tokens]].
- `OAuth 2.0 + OpenID Connect`: "Sign in with Google/GitHub/Discord", or when your app needs a user's data on another platform. See [[OAuth]] and [[OpenID Connect]].
- `API keys`: another program calling your API, server to server, or a single-purpose client. See [[API Keys]].

In practice, stateful and stateless authentication cover most of what you'll build. They're also often mixed in one system: sessions for the browser, tokens for mobile and integrations. The trade-offs are laid out in [[Stateful vs Stateless Authentication]].

# Build it or use a provider?

Authentication has a lot of small details that are easy to get wrong: password hashing and salting, token expiry and rotation, account lockout, timing attacks (see [[Auth Security Best Practices]]), email verification, MFA.

>[!tip]
>Implement auth yourself at least once while learning backend engineering; it's the best way to understand these trade-offs. For a production system of any real size, use an auth provider such as Auth0 or Clerk (or your framework's well-tested auth library) unless you're very confident in your own implementation.
