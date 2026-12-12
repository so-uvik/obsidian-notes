---
tags: [http, backend, security, youtube-notes]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "1:15:18 SSL, TLS and HTTPS"
---

# 12 · SSL, TLS and HTTPS

> [!abstract] TL;DR
> - **SSL** was the original protocol for encrypting client–server traffic. It's **outdated** because of security flaws.
> - **TLS** is its modern, more secure successor. It **encrypts data in transit** (no eavesdropping, no tampering) and uses **certificates** to prove the server's identity. TLS 1.3 is the recommended version.
> - **HTTPS = HTTP over TLS.** Same HTTP, just encrypted.
>
> ▶ Watch: [1:15:18 SSL, TLS and HTTPS](https://youtu.be/a3C1DMswClQ?t=4518)

---

## The three terms

| Term | What it is | From the video |
|---|---|---|
| **SSL** (Secure Sockets Layer) | The **original** encryption protocol between client (browser) and server | Encrypts data so passwords and card numbers can't be intercepted. Now **outdated** due to vulnerabilities, and replaced by TLS [▶ 1:15:25](https://youtu.be/a3C1DMswClQ?t=4525) |
| **TLS** (Transport Layer Security) | The **modern, more secure** version of SSL | Encrypts data **in transit**, protecting it from **interception and tampering**. Uses **certificates to authenticate the server** and set up an encrypted connection. Continuously updated, with **TLS 1.3** recommended now [▶ 1:16:00](https://youtu.be/a3C1DMswClQ?t=4560) |
| **HTTPS** | **HTTP + the security of TLS** (originally SSL) | When you visit an `https://` site, TLS encrypts everything between your browser and the server, e.g. login credentials [▶ 1:16:30](https://youtu.be/a3C1DMswClQ?t=4590) |

![[HTTPS and TLS.excalidraw]]

> [!tip] How much you need to know (the speaker's words)
> You don't work with these directly at the application level. Knowing what they are and why they exist is **enough** for backend work. [▶ 1:17:09](https://youtu.be/a3C1DMswClQ?t=4629)

---

## Beyond the video: what happens when the connection starts

A simplified **TLS 1.3 handshake**, which runs after the TCP handshake and before the first HTTP request:

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: ClientHello: supported ciphers + key share
    S->>B: ServerHello: chosen cipher + key share<br/>Certificate + proof it owns the private key<br/>Finished
    Note over B: Verifies the certificate chain<br/>against trusted certificate authorities
    B->>S: Finished
    Note over B,S: Both sides derive the same session keys
    B->>S: Encrypted HTTP request
    S->>B: Encrypted HTTP response
```

> [!note] Beyond the video: practical bits
> - People still say "**SSL certificate**", but today they're all TLS certificates. Free ones come from **Let's Encrypt**.
> - **SSL 2.0/3.0 and TLS 1.0/1.1 are deprecated.** Servers should allow **TLS 1.2 and 1.3** only.
> - In many deployments TLS is **terminated** at a load balancer or reverse proxy (nginx, a cloud LB, Cloudflare), and your app receives plain HTTP from it on a private network.
> - Pair HTTPS with the **HSTS** header so browsers never try plain HTTP again → [[HTTP Headers]].

---

## Wrap-up from the video

[▶ 1:17:09](https://youtu.be/a3C1DMswClQ?t=4629)

> If you understand and internalise everything covered here, and can **visualise the whole flow** of all these components, you know what you need about HTTP to work on backend systems and **debug most problems**. Rewatch sections until they stick.

→ Use the [[00 Understanding HTTP - Index|Index]] and the **Topic Map** canvas to review the whole flow.

---

## Quick recall

> [!question]- SSL vs TLS?
> TLS is the modern, secure successor of SSL. SSL is outdated and has known vulnerabilities.

> [!question]- What two things does TLS give you?
> Encryption of data in transit (confidentiality and integrity) and server authentication via certificates.

> [!question]- What is HTTPS?
> HTTP running over a TLS-encrypted connection.

> [!question]- Which TLS version is recommended today?
> TLS 1.3 (with 1.2 still widely accepted).

---
← [[Large Requests and Responses|11 Large Requests and Responses]] · [[00 Understanding HTTP - Index|Index]]
