**OpenID Connect (OIDC)** adds the missing *authentication* layer on top of [[OAuth]] 2.0. Every "Sign in with Google", "Sign in with Facebook" or "Sign in with Discord" button uses it: the app learns who you are from a provider you already trust, without running its own password system.

# What OIDC adds

OAuth 2.0 solved authorization (delegated access) but not authentication (identity). OpenID Connect, finalised in 2014, reuses OAuth's flows and security and adds one thing: the **ID token**.

The ID token is a [[JSON Web Tokens|JWT]] whose payload describes you:

```json
{
  "iss": "https://accounts.google.com",
  "sub": "110248495921238986420",
  "aud": "your-app-client-id.apps.googleusercontent.com",
  "iat": 1734681600,
  "exp": 1734685200,
  "email": "jane@example.com",
  "name": "Jane Doe",
  "picture": "https://lh3.googleusercontent.com/..."
}
```

- `iss` (issuer): who issued the token, here Google.
- `sub` (subject): your unique ID at that provider. Use it, not your email, as the key that links the provider account to your app's user.
- `aud` (audience): which app the token was issued for.
- `iat` / `exp`: when it was issued and when it expires.
- `email`, `name`, `picture`: profile details, if you asked for them.

The app can store these details in its own database or just use them to know who you are, without building its own login.

# Signing in with Google, step by step

Say you open a note-taking app and click **Sign in with Google**, and the app also wants to read your Google Keep notes:


![[Sign In With Google Flow.sketch|700]]


1. The app redirects your browser to Google, listing what it wants (`openid email` plus access to Keep).
2. You log in **on Google's site**, not on the app's, and approve those permissions.
3. Google redirects you back to the app with a short-lived **authorization code**.
4. The app's server sends the code, together with its own client secret, directly to Google's token endpoint. This happens server to server, so the browser never sees the tokens.
5. Google returns two tokens:
   - an **ID token**: who you are. The app reads it and logs you in.
   - an **access token**: what the app may do. The app uses it to call the Keep API on your behalf, and can only do what you approved.

You'll sometimes see step 4 described as swapping the code with the *resource server*. It's actually done at the authorization server's token endpoint; the resource server (the Keep API) only ever sees the access token.

| | ID token | Access token |
|---|---|---|
| Answers | Who is this user? | What may this app do? |
| Format | Always a JWT | Often a JWT, but can be any string |
| Read by | The app (the client) | The API (the resource server) |
| Send it to APIs? | No | Yes, as `Authorization: Bearer ...` |

>[!Caution]
>Before trusting an ID token, verify its signature against the provider's public keys and check that `iss` is the provider, `aud` is your app's client ID, and `exp` hasn't passed. Most OIDC libraries do this for you; don't skip it.

Together, OAuth 2.0 and OpenID Connect replaced the password-sharing chaos with a system where every app gets only the access it asked for, and the user stays in control of it.
