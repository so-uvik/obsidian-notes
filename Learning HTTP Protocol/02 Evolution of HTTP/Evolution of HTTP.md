HTTP has gone through several versions. The core idea (requests and responses) never changed. What changed is **how the client and server use connections** to send those messages.


![[HTTP Version Timeline.excalidraw|700]]


# Version by Version

## HTTP/1.0 (1996)

Every request opened a **brand-new TCP connection**, and the connection was closed as soon as the response came back. Ten images on a page meant ten handshakes, which made it slow and wasteful.

## HTTP/1.1 (1997)

Introduced **persistent connections**: one TCP connection stays open and is reused for many requests and responses. It also added **chunked transfer encoding** (sending a body in pieces) and **better caching**. See [[Persistent Connections and Keep-Alive]].

HTTP/1.1 is still the universal baseline. Every client and server speaks it, and it's the format tools like Burp Suite, curl and DevTools show you.

## HTTP/2 (2015)

Introduced **multiplexing**: many requests and responses can travel over a single connection *at the same time*. To make that possible, messages are split into **binary frames** instead of plain text. It also added **header compression (HPACK)** and **server push**, where the server sends resources before they're asked for.

Server push never really caught on. Chrome turned it off in 2022, so you can treat it as history.

## HTTP/3 (2022)

Built on **QUIC**, which runs over **UDP** instead of TCP. Connections are set up faster, latency is lower, packet loss is handled better, and multiplexing works without head-of-line blocking.

You'll often see HTTP/3 dated to 2019. That's when the drafts were around; the standard itself was published in 2022.


![[HTTP Versions and Connections.excalidraw|700]]


# Head-of-line Blocking

This is the problem each version kept trying to fix. Something slow at the front of a queue holds up everything behind it.

- `HTTP/1.1`: a connection handles one request at a time, so one slow response blocks the requests queued behind it.
- `HTTP/2`: all requests share one TCP connection as separate streams. But TCP delivers bytes strictly in order, so if a single packet is lost, **every** stream has to wait for it to be re-sent.
- `HTTP/3`: QUIC tracks each stream separately, so a lost packet only holds up its own stream.

>[!tip]
>You don't need to memorise all of this for backend work. The part that matters is that the client and server establish some kind of connection, and messages are sent and received over it.
