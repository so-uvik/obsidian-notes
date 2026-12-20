An **API key** is a long random string that gives a *program* access to a service. Sessions and JWTs assume a person typed a password into a login form; API keys are for when no person is involved at all.

# The problem they solve

Think about ChatGPT. When you use it, you type into a web page, and somewhere behind it OpenAI's servers run the model and send the answer back for the page to display. That's a **person using a UI**.

But plenty of people want that same model *without* the UI: inside their own app, behind their own design, or called from their own server to, say, summarise a paragraph a user submitted. They need **programmatic access** to the server, and they need it limited: only their own account, only certain permissions, maybe an expiry date. API keys provide exactly that.


![[API Keys Machine to Machine.sketch|700]]


# How API keys work

1. In the provider's dashboard you click "Generate API key" and get a cryptographically random string.
2. You store it somewhere safe on your side, such as an environment variable or a secrets manager.
3. Your program sends it with every request, usually in a header:

```http
POST /v1/responses HTTP/1.1
Host: api.openai.com
Authorization: Bearer sk-proj-...
Content-Type: application/json
```

4. The provider looks the key up and finds out who owns it, which plan they're on, how much quota is left and what the key may do, then handles the request as that account.

Some APIs use a custom header such as `x-api-key` instead of `Authorization`; it works the same way.

# Why they're used

- `Easy to create`: one click in a dashboard, no login flow to build.
- `Made for machine-to-machine traffic`: a login form, a password check and a returned token all need a human to start them. A server can't fill in a form, but it can attach a key to every request.

# Human vs machine access

| | Person using a UI | Program using an API key |
|---|---|---|
| Starts with | A login form | A key stored in configuration |
| Proves identity with | Password, then a session or JWT | The key, sent with every request |
| Typical caller | A browser or mobile app | Your backend, a script, a cron job |

>[!Caution]
>Never put an API key in frontend code or a mobile app bundle: anyone can open DevTools or unpack the app and copy it. Keep keys on servers, give each one only the permissions it needs, set expiry dates, and rotate them if one leaks.

If you're the one *issuing* keys, store only a hash of each key, the same way you'd store passwords, and show the full key to the user only once, when it's created.
