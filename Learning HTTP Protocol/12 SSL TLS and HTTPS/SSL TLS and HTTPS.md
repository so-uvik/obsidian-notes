Plain HTTP sends everything as readable text. Anyone sitting on the network between you and the server, like on public Wi-Fi, could read your passwords or change the data in transit. SSL, TLS and HTTPS are about fixing that.

# SSL

**SSL (Secure Sockets Layer)** was the original protocol for encrypting data between a client (like your browser) and a server, so sensitive data like passwords and card numbers couldn't be intercepted.

It's now **outdated** because of security vulnerabilities, and it's been replaced by TLS.

# TLS

**TLS (Transport Layer Security)** is the modern, more secure successor to SSL. It does two things:

- `Encryption`: data is encrypted while it travels, so it can't be read or tampered with along the way.
- `Authentication`: the server proves its identity with a **certificate**, so you know you're really talking to `example.com` and not an impostor.

TLS keeps getting updated. **TLS 1.3** is the version to use today; TLS 1.2 is still widely accepted. Everything older, including all versions of SSL, is deprecated.

People still say "SSL certificate", but today they're all TLS certificates. You can get them for free from **Let's Encrypt**.

# HTTPS

**HTTPS is simply HTTP running over TLS.** The methods, headers, status codes and bodies are exactly the same as in plain HTTP. The only difference is that everything between the browser and the server is encrypted.

![[HTTPS and TLS.excalidraw|700]]

## What happens when the connection starts

Before the first HTTP request is sent (and after the TCP handshake), the browser and server run a **TLS handshake** to agree on encryption keys. Here's a simplified version for TLS 1.3:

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

>[!tip]
>- As a backend developer you rarely deal with TLS directly at the application level. Knowing what it is and why it exists is usually enough.
>- In many setups, TLS is **terminated** at a load balancer or reverse proxy (nginx, Cloudflare, a cloud load balancer). Your app then receives plain HTTP on the private network.
>- Pair HTTPS with the `Strict-Transport-Security` header so browsers never fall back to plain HTTP. See [[HTTP Headers]].

# Wrapping Up

That's the full picture of HTTP. Once you understand all of these pieces and can visualise how a request flows through them, you know enough about HTTP to build backend systems and debug most of the problems you'll run into.
