This folder has notes on authentication and authorization for backend engineers, based on a 1 hour 36 minute video by Sriniously (part 8 of his backend-from-first-principles series). Here is the link to the video for reference:
[https://www.youtube.com/watch?v=A95rliroC8Q]

Each chapter folder holds only its notes. Screenshots live in `assets` and drawings in `sketches`.


![[Auth at a Glance.sketch|700]]


# Chapters

1. [[Authentication and Authorization]]: who are you vs what can you do, and the three authentication factors
2. [[History of Authentication]]: from wax seals and pass phrases to passkeys and post-quantum crypto
3. [[Sessions]]: how a stateless protocol remembers who you are
4. [[JSON Web Tokens]]: signed, self-contained tokens, and why revoking them is hard
5. [[Cookies]]: how the browser carries your session automatically
6. [[Stateful vs Stateless Authentication]]: sessions vs JWTs, side by side
7. [[API Keys]]: authentication for programs instead of people
8. [[OAuth]]: delegated access without sharing your password
9. [[OpenID Connect]]: "Sign in with Google", step by step
10. [[Choosing an Auth Method]]: which method fits which caller
11. [[Authorization and RBAC]]: roles, permissions, and 401 vs 403
12. [[Auth Security Best Practices]]: generic error messages and timing attacks

These notes build on the HTTP notes in [[00 Understanding HTTP - Index|Learning HTTP Protocol]], especially statelessness, headers and status codes.

For a map of how the topics connect, see [[Auth Topic Map.canvas|Topic Map]].
