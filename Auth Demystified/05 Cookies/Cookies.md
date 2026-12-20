A **cookie** is a small piece of data that a server asks the browser to store, and that the browser then sends back to that same server with every request. It's how a server can keep something on your machine and get it back automatically, which makes it the usual way to carry a session ID or a token.

# How cookies move


![[How Cookies Travel.sketch|700]]


1. The server includes a `Set-Cookie` header in a response, typically the one that answers a successful login.
2. The browser stores the cookie for that site.
3. On every following request to that site, the browser adds a `Cookie` header on its own. No JavaScript is needed.

```http
HTTP/1.1 200 OK
Set-Cookie: sid=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=900
```

```http
GET /notes HTTP/1.1
Host: app.example.com
Cookie: sid=abc123
```

Browsers keep cookies separate per site: a cookie set by `app.example.com` is never sent to `other-site.com`, and one site can't read another's cookies.

# Cookie attributes that matter for auth

- `HttpOnly`: JavaScript on the page can't read the cookie (`document.cookie` won't show it), so an XSS attack can't steal the session.
- `Secure`: the cookie is only sent over HTTPS.
- `SameSite`: controls whether the cookie is sent on requests that start from other sites. `Lax` (the default in modern browsers) or `Strict` blocks most cross-site request forgery (CSRF).
- `Max-Age` / `Expires`: how long the browser keeps the cookie. Without either, it's deleted when the browser closes.
- `Domain` / `Path`: which hosts and paths receive the cookie.

# Cookies in authentication

The login flow becomes almost automatic:

- `Stateful`: the cookie holds a random session ID that points to data on the server. See [[Sessions]].
- `Stateless`: the cookie holds a JWT itself. See [[JSON Web Tokens]].

Either way, the server sets the cookie once and the browser does the rest, so frontend code never has to handle the credential.

>[!tip]
>Mobile apps and other servers don't have a browser's cookie jar. They usually send their token in an `Authorization: Bearer ...` header instead, which is one reason APIs for them lean towards stateless tokens. See [[Stateful vs Stateless Authentication]].
