Two easy-to-miss details make the difference between a login system that merely works and one that's hard to attack: **what your error messages reveal**, and **how long your responses take**.

# Keep authentication errors generic

Helpful error messages feel friendly, but in the login flow they help attackers too:

| Message | What it tells an attacker |
|---|---|
| "User not found" | That email isn't registered: move on to the next one on the list |
| "Incorrect password" | The email **is** registered: now only the password needs guessing, by brute force or a dictionary attack |
| "Account locked after too many failed attempts" | The account exists, and roughly how the lockout works |

Each specific message narrows the attacker's search. For anything in the authentication flow, return **one generic message** whatever went wrong:

```json
{ "error": "Invalid email or password" }
```

The attacker can't tell which part failed. Save the friendly, specific messages for other flows, such as form validation, where they don't leak anything about accounts.

>[!tip]
>Registration and "forgot password" forms leak the same information ("this email is already taken"). Answer the same way whether or not the account exists, for example "If that email is registered, we've sent you a link".

# Timing attacks

Even with identical messages, the **time** a response takes can give the game away. A typical login does three things in order:

1. Find the user by email.
2. Check whether the account is locked after too many failed attempts.
3. Hash the submitted password and compare it with the stored hash.

If the email doesn't exist, the server stops at step 1 and answers almost immediately. If the email exists but the password is wrong, it gets all the way to step 3, and password hashing is deliberately slow. The difference can be a couple of hundred milliseconds, which is easy to measure.


![[Timing Attack.sketch|700]]


By timing many attempts, an attacker learns which emails are registered, even though every error message is the same.

# Defending against timing attacks

The goal is that every failure takes about the same time:

- `Always do the expensive work`: if the user doesn't exist, still hash the submitted password, against a dummy hash, so both paths spend the same time hashing.
- `Use constant-time comparisons`: compare hashes and tokens with functions whose running time doesn't depend on how many characters match, such as `crypto.timingSafeEqual` in Node or `hmac.compare_digest` in Python. The verify functions in bcrypt and Argon2 libraries already compare this way.
- `Add a delay` only as an extra layer: a `setTimeout` in Node or `time.Sleep` in Go before responding to a failed login. A fixed delay on just one path can still leave a difference, so pad every failure to the same minimum time instead.

```js
// Node: compare two secrets without leaking how much of them matched
import { timingSafeEqual } from "node:crypto";

const a = Buffer.from(providedHash, "hex");
const b = Buffer.from(storedHash, "hex");
const ok = a.length === b.length && timingSafeEqual(a, b);
```

Pair these with rate limiting and account lockout, so an attacker can't make thousands of guesses in the first place.
