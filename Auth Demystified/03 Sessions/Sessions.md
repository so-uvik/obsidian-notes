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
4. **Sessions expire.** Every session has a time limit, so a leaked ID can't be used forever. Once it runs out, the ID is useless and you have to log in again. There are two kinds of limit, explained in [[#When sessions expire]].

```http
HTTP/1.1 200 OK
Set-Cookie: sid=7f3a9c...; HttpOnly; Secure; SameSite=Lax; Max-Age=900
```

```http
GET /cart HTTP/1.1
Cookie: sid=7f3a9c...
```

# When sessions expire

A session can end on two different timers, and most real apps use both. The **idle timeout** counts from your last request and moves forward every time you do something. The **absolute timeout** counts from login and never moves.


![[Idle vs Absolute Timeout.sketch|700]]


| | Idle timeout | Absolute timeout |
|---|---|---|
| Counts from | The last request | Login |
| Moved by activity? | Yes, every request pushes it forward | No, it's fixed when the session is created |
| Catches | Someone who walked away and left the tab open | A session kept busy forever, including by someone who stole the ID |
| Typical value | 2–5 min for high-value apps, 15–30 min for low-risk ones | 4–8 hours, about a working day |

## What "inactive" means

The server can't see your mouse or keyboard. All it sees is requests, so **inactive** simply means no request carrying this session ID has arrived for a while. An idle timeout is built by resetting the session's expiry on every request:

```js
// at login: store the session with a 15-minute lifetime
await redis.set(`sess:${sid}`, JSON.stringify(data), { EX: 900 });

// on every request: read it and push the expiry 15 minutes forward
const data = await redis.getEx(`sess:${sid}`, { EX: 900 });
if (!data) return res.status(401).end(); // idled out, or never existed
```

Redis deletes the key by itself when its time runs out. With a 15-minute idle timeout:

- You log in at minute 0, so the session would expire at minute 15.
- You open a page at minute 10, which moves the expiry to minute 25.
- You go for lunch. At minute 25 the key disappears.
- You come back at minute 40. The cookie is still in your browser, but the ID points at nothing, so you get a `401` and log in again.

An absolute timeout is simpler: save a `createdAt` with the session data, and on every request check whether more than, say, 8 hours have passed. If so, delete the session and answer `401`. Libraries often handle the sliding part for you, for example `rolling: true` in `express-session`, which also sends a fresh cookie expiry with each response.

Both timers have to live on the server. A JavaScript countdown that warns "you'll be logged out in a minute" is a nice touch, but the browser's clock can be tampered with, so it can't be what actually ends the session.

>[!Caution]
>Background requests count as activity too. A page that polls for notifications every 30 seconds keeps the session alive forever, even with nobody at the keyboard. Either leave those endpoints out of the expiry reset, or track the last *real* user action separately.

## Why the server won't renew an expired session

It's tempting to think: the server issued this ID, so when it comes back expired, why not hand out a fresh one instead of a `401`? There are two reasons:

- `It no longer knows who you are`: a session ID is just a random string. Who it belongs to is stored only in the session store, and that record is deleted when the session expires. The expired ID now points at nothing, so to the server it looks exactly like an ID someone made up, and there's no user ID left to build a new session from.
- `Renewing would cancel the expiry`: even if the server kept the old record, giving a new session to whoever shows an expired ID would let anyone holding an old, stolen cookie back in. Expiry is the moment the server stops trusting whoever holds that ID, so the only way back is to prove who you are again: password, passkey, or Sign in with Google.

JWTs make the same rule easier to see. The server *can* still check an expired token's signature and confirm it once issued it, but libraries reject it anyway (`jsonwebtoken` throws a `TokenExpiredError`), because re-issuing it would make the `exp` claim pointless.

Renewing **before** expiry is fine, and common:

- `Sliding expiry`: the idle timeout above. The same session lives on while you're active.
- `ID rotation`: the server swaps the session ID for a new one every so often, keeping the old one valid for a moment so the browser can switch over. A stolen ID goes stale sooner.

## Staying logged in without the password

To bring someone back after expiry without asking for their password, the app needs a **second, longer-lived credential made for exactly that job**:

- `Refresh token`: used with JWTs (see [[JSON Web Tokens]]). The access token expires in minutes; the refresh token can get a new one.
- `"Remember me" token`: the same idea for sessions. A separate long-lived cookie that can start a brand-new session.

Both kinds are recorded on the server so they can be revoked, are sent to only one endpoint (such as `/auth/refresh`), are swapped for a new one every time they're used, and have their own absolute expiry. When that runs out, it's the password again.

So the server always needs some proof that is still valid: either your credentials or an unexpired refresh token. An expired session ID or access token is never enough on its own.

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
