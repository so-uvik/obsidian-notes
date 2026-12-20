**OAuth** ("open authorization") lets one app access your data on another platform **without you giving it your password**. Instead, the platform hands the app a token that can do only what you approved, and that you can take back at any time.

# The problems before OAuth

Password-based logins created two problems as the web grew:

- `Security`: people reused the same password everywhere, so one breach exposed many accounts.
- `Fatigue`: one account per website means a pile of credentials to remember and manage.

And a new kind of need appeared, the **delegation problem**: one website needing access to your resources on another. A travel app wants to scan your Gmail for flight tickets; a social app wants to import your contacts.

The first "solution" was to give the app your password. It was a disaster:


![[Password Sharing vs Scoped Tokens.sketch|700]]


- A password gives **full access**: the travel app could read every email, delete your photos, anything.
- There's **no way to limit** what it does.
- The only way to **revoke** access is to change your password, everywhere you reused it.

# The idea: share tokens, not passwords

In 2007 engineers from companies including Google and Twitter published **OAuth 1.0**. A token carries **specific permissions** (called **scopes**): "read contacts" lets the app read your contacts, not delete them, add to them, or look at anything else.

OAuth defines four roles:

- `Resource owner`: you, the person who owns the data.
- `Client`: the app asking for access (the travel app).
- `Resource server`: the server that holds the data (the Gmail API).
- `Authorization server`: the server that checks who you are and issues tokens (Google's sign-in).


![[OAuth Roles and Flow.sketch|700]]


1. The client sends you to the authorization server.
2. You log in **there** (never on the client) and approve the permissions it asked for.
3. The authorization server gives the client a token.
4. The client calls the resource server with that token, and can do only what you approved.

In practice step 3 happens in two parts: the authorization server first redirects you back to the client with a short-lived **authorization code**, and the client's server swaps that code for the token. The full sequence is drawn in [[OpenID Connect]].

# OAuth 2.0

OAuth 1.0 worked, but it was hard to implement: every request had to be cryptographically signed, which was easy to get wrong. **OAuth 2.0** replaced it. You'll often see it dated to 2010, when work on it started; the spec itself (RFC 6749) was published in 2012.

It changed two big things:

- `Bearer tokens`: whoever holds the token can use it, no per-request signature needed. Much simpler, but a stolen token works for the thief too, so tokens must only travel over HTTPS (see [[SSL TLS and HTTPS]]) and should expire quickly.
- `Flows for different kinds of apps`:

| Flow | For | Status today |
|---|---|---|
| Authorization code | Apps with a backend server | The standard flow; add **PKCE** for mobile apps and single-page apps |
| Implicit | Browser-only apps (the token came back in the URL) | Deprecated: the OAuth security best practices (RFC 9700, January 2025) say not to use it |
| Client credentials | Server to server, no user involved | In use, for machine-to-machine access |
| Device code | Devices with no keyboard, like smart TVs ("go to this URL and enter this code") | In use |

>[!Caution]
>OAuth answers *what can this app do on my behalf* (authorization). It was never designed to tell the app *who you are*. Using an OAuth access token as proof of identity is a known source of security bugs. That gap is what [[OpenID Connect]] fills.
