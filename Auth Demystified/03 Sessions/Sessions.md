A **session** is the server's short-term memory of a user. It lets a server recognise you on your next request, even though HTTP itself forgets you the moment it answers.

# Why sessions exist

HTTP is **stateless**: every request is handled on its own, with no memory of earlier ones (more in [[HTTP Fundamentals]]). That was fine for the early web of static pages you just read. It stopped being fine once sites became interactive:

- An online shop has to remember what's in your cart while you browse.
- You expect to stay logged in as you move from page to page.

Sessions add that memory on the server side.

# How a session works


![[Session Login Flow.sketch|700]]


1. **Create the session.** When you log in, the server checks your password, generates a long random **session ID**, and stores it in a session store together with the data it will need again: your user ID, your role, your cart.
2. **Hand the ID to the browser.** The server sends only the ID back, in a cookie (see [[Cookies]]). The data itself never leaves the server.
3. **Every later request carries the ID.** The browser attaches the cookie automatically. The server reads the ID, looks it up in the store, and knows who you are.
4. **Sessions expire.** A session lives for a limited time, say 15 minutes of inactivity. After that the ID is useless and you have to log in again (many apps slide the expiry forward on every request, so active users stay logged in).

```http
HTTP/1.1 200 OK
Set-Cookie: sid=7f3a9c...; HttpOnly; Secure; SameSite=Lax; Max-Age=900
```

```http
GET /cart HTTP/1.1
Cookie: sid=7f3a9c...
```

# Where sessions are stored

| Era | Store | Trade-off |
|---|---|---|
| Early | Files on the server's disk | Simple, but slow and stuck on one machine |
| Growing sites | A database table | Survives restarts and is shared between servers, but every request costs a query |
| Today | An in-memory store such as **Redis** or **Memcached** | Very fast lookups from RAM, shared by every server |

Most apps keep sessions in Redis today: the lookup on every request has to be quick.

>[!tip]
>Make session IDs long and cryptographically random, and issue a **new** ID right after login. Reusing an ID from before login lets an attacker who planted it ride along (a "session fixation" attack).

Sessions make authentication **stateful**: the server has to keep data for every logged-in user. That's what JWTs were invented to avoid; see [[JSON Web Tokens]] and the comparison in [[Stateful vs Stateless Authentication]].
