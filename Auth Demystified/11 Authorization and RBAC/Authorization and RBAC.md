Authentication tells the server **who** you are. **Authorization** decides **what** you can do: which actions and resources are open to you. Not every logged-in user should have the same powers.

# Why authorization is needed

Picture a note-taking app. Logged-in users can create, edit and delete their notes. Deleting a note doesn't remove it right away: it moves to a trash bin, and after 30 days it moves to a hidden "dead zone" where users can't see it, though it's still in the database.

Now you, the creator of the app, want an admin screen where you can inspect and manage the dead-zone notes. That ability must **not** be available to ordinary users.

A naive first attempt is a secret "god mode" string: the admin screen sends it with each request, and the server unlocks special powers when it sees it. This breaks down quickly:

- `It's a single point of failure`: anyone who intercepts the string can wipe the database or read everyone's data.
- `It doesn't scale to more people`: giving teammates or moderators the same power means sharing the string or inventing more strings, and the server code gets messier with each one.
- `It's all or nothing`: there's no way to say "this person can read but not delete".

What you actually need is to give **specific permissions to specific users**. That's authorization. It matters even more in multi-tenant products, where an organisation's admin decides that some members can read and write while others can only read.

# Role-based access control (RBAC)

The most common approach is **RBAC**: users are given **roles**, and roles are given **permissions**.


![[Roles and Permissions.sketch|700]]


- `Role`: a named group such as `user`, `moderator` or `admin`. You can create custom roles too.
- `Permission`: one allowed action on one kind of resource, such as "read notes" or "see the dead zone".
- `Assignment`: each user gets a role when they sign up (`user` by default), which an admin can change later.

Because permissions belong to roles rather than to individual people, changing what moderators can do is one change, and adding a new moderator is just assigning the role. You can go as granular as you need: read, write and delete on notes; dead-zone access for admins only.

# How a request is checked


![[Authorization Check.sketch|700]]


1. The request arrives with its credential: a session cookie (stateful) or a JWT (stateless).
2. An **authentication middleware** near the start of the request pipeline works out who the user is. It reads the role from the JWT or looks it up in the database, and attaches the user and role to the request.
3. Later code, often another middleware, checks whether that role has the permission the route needs.
4. If yes, the handler runs. If not, the server responds with **`403 Forbidden`**: we know who you are, and the answer is no. (No valid credential at all is a `401`; see [[HTTP Status Codes]].)

```js
// Express-style: allow the route only for the listed roles
function requireRole(...roles) {
  return (req, res, next) => {
    if (!req.user) return res.status(401).json({ error: "Not authenticated" });
    if (!roles.includes(req.user.role)) return res.status(403).json({ error: "Forbidden" });
    next();
  };
}

app.get("/admin/dead-zone/notes", authenticate, requireRole("admin"), listDeadZoneNotes);
```

>[!Caution]
>Check permissions on the server, on every request. Hiding the admin button in the UI is not authorization: anyone can send the request with curl.

RBAC isn't the only model. When rules depend on details of the resource ("editors can edit only their own team's documents"), you'll see **attribute-based access control (ABAC)** or relationship-based models. But RBAC is where almost every app starts.
