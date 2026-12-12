To see CORS with real traffic, the requests between a small frontend and an API are intercepted with **Burp Suite**. Burp is an ethical-hacking tool that sits between the browser and the server and shows every HTTP message in raw form.

The setup:

- The frontend runs on `localhost:5173`.
- The API runs on `localhost:3001`, built with Express (you can tell from the `X-Powered-By: Express` response header).

Same host, different port, so every request from the frontend to the API is **cross-origin**. For the theory, see [[CORS and the OPTIONS Method]].

# Simple Request

The frontend fetches a product with a plain `GET`. The browser adds an `Origin` header pointing to the frontend, and the API responds with `Access-Control-Allow-Origin` set to that same origin. The browser is happy, and the product shows up on the page.


![[burp-simple-cors-response.jpg|700]]


Now the server is changed to **stop sending** `Access-Control-Allow-Origin`, with caching disabled in DevTools so the browser can't reuse the old response. The exact same request now fails with a CORS error, and the browser refuses to hand the response to the page, even though the server sent it.

# Preflighted Request

Next, the frontend updates a resource with a `PUT`. This request hits all three preflight triggers at once:

- the method is `PUT`
- it has an `Authorization` header
- the body is JSON (`Content-Type: application/json`)

Any single one of them would have been enough.

In the Network tab you now see **two** requests: first an `OPTIONS` (the preflight), then the real `PUT`.

The preflight's response is a `204 No Content` with:

- `Access-Control-Allow-Origin`: the frontend's origin
- `Access-Control-Allow-Methods: GET,POST,PUT,DELETE`
- `Access-Control-Allow-Headers: Content-Type,Authorization`
- `Access-Control-Max-Age: 0`


![[burp-preflight-options-204.jpg|700]]


All the checks pass, so the browser sends the real `PUT` with its JSON body and gets the response back.

`Max-Age` is set to `0` here only for testing, so that a preflight fires on every request and you can watch it happen. In a real app you'd cache it for a while.
