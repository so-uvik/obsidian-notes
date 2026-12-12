---
tags: [http, backend, security, youtube-notes]
cssclasses: [cornell]
source: https://www.youtube.com/watch?v=a3C1DMswClQ
chapter: "1:15:18 SSL, TLS and HTTPS"
---

# 12 · SSL, TLS and HTTPS

<div class="note-meta">Video section 1:15:18 – end</div>

## The three terms [1:15:18](https://youtu.be/a3C1DMswClQ?t=4518)

> [!cornell]
> > [!cue]
> > What was SSL?
> >
> > What is TLS, and what does it give you?
> >
> > Which TLS version is recommended?
> >
> > What is HTTPS?
>
> > [!notes]
> > - **Secure Sockets Layer**: the original protocol for encrypting client–server traffic (passwords, card numbers). It's **outdated** because of vulnerabilities. [1:15:25](https://youtu.be/a3C1DMswClQ?t=4525)
> > - **Transport Layer Security**, SSL's modern successor. It **encrypts data in transit** (no interception or tampering) and uses **certificates to authenticate the server**. [1:16:00](https://youtu.be/a3C1DMswClQ?t=4560)
> > - **TLS 1.3**.
> > - **HTTP + TLS.** Visiting an `https://` site encrypts everything between browser and server, e.g. your login. [1:16:30](https://youtu.be/a3C1DMswClQ?t=4590)

![[HTTPS and TLS.excalidraw]]

## How much you need to know [1:17:09](https://youtu.be/a3C1DMswClQ?t=4629)

> [!cornell]
> > [!cue]
> > Do backend devs work with TLS directly?
> >
> > The closing advice?
>
> > [!notes]
> > - Not at the application level. Knowing what it is and why it exists is enough.
> > - If you understand everything in this lesson and can **visualise the whole flow**, you know enough HTTP to work on backend systems and debug most problems. Rewatch until it sticks.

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
<div class="fig-caption">A simplified TLS 1.3 handshake, after the TCP handshake and before the first HTTP request (extra, not in the video)</div>

> [!extra]- Beyond the video
> - People still say "SSL certificate", but they're all TLS certificates now. Free ones come from **Let's Encrypt**.
> - SSL 2.0/3.0 and TLS 1.0/1.1 are deprecated. Servers should allow only **TLS 1.2 and 1.3**.
> - TLS is often **terminated** at a load balancer or reverse proxy (nginx, Cloudflare), and the app receives plain HTTP on a private network.
> - Pair HTTPS with the **HSTS** header so browsers never fall back to plain HTTP → [[HTTP Headers]].

> [!summary] Summary
> SSL was the first encryption layer for the web and is now obsolete. TLS replaced it: it encrypts traffic in transit and proves the server's identity with certificates, and 1.3 is the version to use. HTTPS is simply HTTP running over TLS.

## Flashcards
#flashcards/http/tls

SSL vs TLS?::TLS is the modern, secure successor of SSL. SSL is outdated and vulnerable.

What two things does TLS provide?::Encryption of data in transit (confidentiality and integrity) and server authentication via certificates.

What is HTTPS?::HTTP running over a TLS-encrypted connection.

Which TLS version is recommended today?::TLS 1.3 (1.2 is still widely accepted).

---
[[00 Understanding HTTP - Index|Index]] · prev: [[Large Requests and Responses|11 Large Requests and Responses]]
