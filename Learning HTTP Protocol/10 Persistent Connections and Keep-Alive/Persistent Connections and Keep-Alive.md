Every HTTP exchange travels over a TCP connection, and opening and closing a TCP connection isn't free. **Persistent connections** let the client and server reuse one connection for many requests.

# The Problem

In HTTP/1.0, every request/response cycle needed its **own** connection: open it with a handshake, send the request, get the response, close it. Then do it all again for the next request. Setting up and tearing down connections is slow and resource-intensive.

# The Fix

HTTP/1.1 made connections **persistent by default**. Once a connection is open, it stays open and is reused for further requests and responses, until either the client or the server decides to close it.

This mechanism is called **keep-alive**.


![[Keep-Alive Timeline.excalidraw|700]]


Fewer connections means lower latency and less work for both sides.

# The Headers

You don't need to do anything to get persistent connections in HTTP/1.1. But there are a couple of headers that control it:

```http
Connection: keep-alive
Keep-Alive: timeout=5, max=100
```

- `Connection: keep-alive`: explicitly asks to keep the connection open.
- `timeout`: how many seconds an idle connection stays open before it's closed.
- `max`: how many requests the connection can serve before it's closed.

And to turn it off:

```http
Connection: close
```

This closes the connection right after the response. It was the default behaviour in HTTP/1.0, and you can still force it in HTTP/1.1.

In practice the defaults are fine, and you'll rarely touch any of this. Express responses, for example, already carry `Connection: keep-alive` and `Keep-Alive: timeout=5`, which is Node's default 5-second idle timeout.

>[!Caution]
>There's one classic production gotcha. If your Node app sits behind a load balancer (AWS ALB, nginx...) whose idle timeout is **longer** than Node's `keepAliveTimeout`, the balancer may try to reuse a connection that Node has already closed. The result is random `502` errors.
>
>The fix is to make your app's timeout longer than the balancer's:
>```js
>const server = app.listen(3000);
>server.keepAliveTimeout = 65_000; // longer than the ALB default of 60 s
>server.headersTimeout = 66_000;   // a bit higher than keepAliveTimeout
>```

In HTTP/2 and HTTP/3, the `Connection` and `Keep-Alive` headers aren't allowed at all. Those versions always reuse a single connection by design. See [[Evolution of HTTP]].
