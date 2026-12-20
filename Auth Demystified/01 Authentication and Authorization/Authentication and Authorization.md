Every login screen, every "you don't have access to this page" message and every API key you've ever pasted comes down to two questions a system asks about whoever is talking to it: **who are you?** and **what are you allowed to do?** The first is **authentication**, the second is **authorization**.

Both questions are always asked *in a context*: a platform, an operating system, your phone, a single API. The same person can be an admin in one app and a read-only guest in another.


![[Who Are You vs What Can You Do.sketch|700]]


# Authentication: who are you?

Authentication assigns an identity to whoever is making the request. In more formal terms, it attaches an identity to a *subject* (a person, a device or another program) after the subject proves it is who it claims to be.

- `What it answers`: "is this really user 42?"
- `How it's proven`: a password, a token from an earlier login, a one-time code, a fingerprint, a key.
- `What happens if it fails`: the request is rejected before anything else happens.

# Authorization: what can you do?

Once the system knows who you are, authorization decides which actions you may take and which resources you may touch: your capabilities, or permissions, in that context.

- `What it answers`: "may user 42 delete this note?"
- `How it's decided`: usually from a role (user, editor, admin) and the permissions attached to that role. See [[Authorization and RBAC]].
- `What happens if it fails`: you're known, but the action is refused.

Authentication always comes first. You can't decide what someone may do before you know who they are.

>[!tip]
>HTTP's status codes mix up the names. `401 Unauthorized` really means "not authenticated" (we don't know who you are), while `403 Forbidden` means "authenticated, but not allowed". More in [[HTTP Status Codes]].

# Authentication factors

There are three kinds of evidence someone can give to prove who they are:


![[Authentication Factors.sketch|700]]


- `Something you know`: a password, a PIN, the answer to a security question.
- `Something you have`: a phone that generates one-time codes (OTP), a smart card, a hardware security key.
- `Something you are`: biometrics such as a fingerprint, your face, a retina scan.

**Multi-factor authentication (MFA)** combines two or more of these. A leaked password alone is no longer enough, because the attacker would also need your phone or your fingerprint.

Biometrics are convenient but not a complete answer on their own. They produce false positives and false negatives, and a stolen biometric template is a permanent problem: you can change a password, but not your fingerprint.

How we got from village handshakes to passkeys is in [[History of Authentication]]. The concrete ways a backend remembers who you are start with [[Sessions]].
