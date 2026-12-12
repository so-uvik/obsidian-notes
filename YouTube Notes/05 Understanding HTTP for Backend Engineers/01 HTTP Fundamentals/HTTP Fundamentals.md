HTTP (HyperText Transfer Protocol) is the protocol that browsers and other clients use to talk to servers. The client sends a **request**, the server sends back a **response**, and almost everything a backend does starts with one of these exchanges.

Two ideas sit at the heart of HTTP: it is **stateless**, and it follows the **client-server model**.

![[http-client-server-sketch.jpg|700]]

# Statelessness

HTTP has no memory. Once the server has responded to a request, it forgets about it completely, and the next request is treated as a brand-new, unrelated event.

That means every request has to carry everything the server needs to handle it: the URL, the method, the headers, and any authentication data like a token or a cookie.

Let's say you open your profile page, and a second later your orders page. It's the same user, but the browser still sends the auth token again with the second request, because the server has no idea the first one ever happened.

![[Stateless Client-Server Model.excalidraw|700]]

## Why design it this way?

- `Simplicity`: the server doesn't have to store session information for every client, which saves resources and complexity.
- `Scalability`: since no server remembers anything, any request can be handled by any server. You can put ten servers behind a load balancer and it just works.
- `Resilience`: if a server crashes, no "conversation" is lost, because there never was one.

>[!tip]
>So how do logins and shopping carts work if HTTP forgets everything? State is added *on top* of HTTP using cookies, sessions or tokens. The client sends a small piece of identifying data with every request, and the server uses it to look up who you are.

# The Client-Server Model

The **client** is usually a browser or an app. It always starts the conversation, and it has to give the server everything it needs: the URL, the headers, the body.

The **server** hosts resources (websites, APIs, files). It waits for requests, processes them, and responds with whatever was asked for: an HTML page, some JSON, a file, or an error message.

The communication is always initiated by the client. A plain HTTP server never reaches out on its own.

You'll often hear HTTP and HTTPS used interchangeably, and for most of these notes that's fine. HTTPS is simply HTTP with encryption added on top. More on that in [[SSL TLS and HTTPS]].

# What HTTP Runs On

Before a client and a server can exchange any messages, they need a connection between them. HTTP's actual requirement here is pretty modest: the transport underneath must be **reliable**, meaning messages shouldn't silently get lost.

There are two common transport protocols:

- `TCP`: reliable and connection-based. Lost data is re-sent and everything arrives in order.
- `UDP`: fast, but with no guarantees about delivery or order.

Because of the reliability requirement, HTTP has traditionally run on **TCP**. A TCP connection is opened with a 3-way handshake before the first HTTP byte is sent:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (let's talk)
    S->>C: SYN-ACK (ok, let's talk)
    C->>S: ACK (connection open)
    C->>S: HTTP request
    S->>C: HTTP response
```

HTTP/3 is the exception: it runs on QUIC, which sits on top of UDP and re-implements reliability itself. See [[Evolution of HTTP]].

## Where backend engineers work

Networking is usually explained with the OSI model, which splits communication into seven layers:

![[osi-7-layers.jpg|700]]

As a backend engineer you'll spend almost all of your time in the top layer, **Layer 7 (Application)**: methods, headers, status codes and bodies. Handshakes, encryption setup and packets live in the lower layers. They're good to know about, but you rarely deal with them directly.

![[HTTP in the Network Stack.excalidraw|700]]
