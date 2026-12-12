This folder has notes on HTTP for backend engineers, based on a 1 hour 18 minute video by Sriniously (part 5 of his backend-from-first-principles series). Here is the link to the video for reference:
[https://www.youtube.com/watch?v=a3C1DMswClQ]

Each chapter folder has its notes, the Excalidraw diagrams used in them, and an `assets` folder with screenshots.


![[Life of an HTTP Request.excalidraw|700]]


# Chapters

1. [[HTTP Fundamentals]]: statelessness, the client-server model, and what HTTP runs on
2. [[Evolution of HTTP]]: HTTP/1.0 to HTTP/3, and how each version uses connections
3. [[HTTP Messages]]: the structure of requests and responses
4. [[HTTP Headers]]: why headers exist, and the four kinds of headers
5. [[HTTP Methods and Idempotency]]: GET, POST, PUT, PATCH, DELETE, and what idempotent means
6. [[CORS and the OPTIONS Method]]: the same-origin policy, simple and preflighted requests
	- [[CORS Demo with Burp Suite]]
7. [[HTTP Status Codes]]: what each family means, and which code to return when
8. [[HTTP Caching]]: Cache-Control, ETags and 304 Not Modified
9. [[Content Negotiation and Compression]]: Accept headers and gzip
10. [[Persistent Connections and Keep-Alive]]: reusing TCP connections
11. [[Large Requests and Responses]]: multipart uploads and streaming
12. [[SSL TLS and HTTPS]]: encryption and certificates

For a map of how the topics connect, see [[Topic Map.canvas|Topic Map]].
