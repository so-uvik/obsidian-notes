Modern authentication didn't appear out of nowhere. Each technique you'll use as a backend engineer (hashed passwords, tokens, MFA, OAuth) was invented to fix a weakness in the one before it, and the same three ideas keep coming back: trust someone who vouches for you, show something you **have**, or prove something you **know**.


![[Authentication Through History.sketch|700]]


# Before computers

## Trust and handshakes

In small pre-industrial communities, identity *was* recognition. A respected person, such as a village elder, could vouch for you, and deals were sealed with a handshake. This is **implicit authentication**: it relies on human trust.

It doesn't scale. The elder is trusted in one village, not across a country or a continent, so people needed proof of identity that worked without knowing each other personally. That's **explicit authentication**.

## Wax seals

By the medieval period, letters and agreements carried **wax seals** pressed with a unique pattern. A seal worked like a signature and was one of the first widely used authentication tokens, based on *something you have*: if you hold the seal, you're the sender.

Seals could be forged, which makes forgery one of the earliest recorded **bypass attacks** (getting past authentication without the real credential). That pushed people towards watermarks and coded markings, the beginnings of cryptographic thinking.

## Pass phrases

The telegraph made fast, long-distance messages possible, and operators needed to know a message was genuine. They agreed on **pass phrases** in advance: static, shared secrets. Authentication shifted from *something you have* to *something you know*, the idea behind every password today.

# The digital era

## Passwords on mainframes

In 1961, researchers at MIT working on the **Compatible Time-Sharing System (CTSS)** introduced passwords so several people could share one computer without seeing each other's files. The passwords were stored in **plain text**. In 1962 a researcher simply asked the system to print the password file, and a few years later a software mix-up showed the entire file to every user at login in place of the message of the day.

Incidents like these are why passwords are no longer stored as written. Instead servers store a **hash**:

- `One-way`: you can't turn the hash back into the password.
- `Fixed length`: a 3-character and a 100-character password produce hashes of the same length.
- `Deterministic`: the same input always gives the same hash, so the server can hash what you type at login and compare.

>[!tip]
>For passwords, use a slow algorithm built for them (bcrypt, scrypt or Argon2) with a random **salt** per user. Fast general-purpose hashes like SHA-256 let attackers try billions of guesses per second.

## Public-key cryptography and tickets

In 1976 Whitfield Diffie and Martin Hellman published the **Diffie-Hellman key exchange**, which lets two parties agree on a shared secret over an untrusted network. It opened the door to **asymmetric (public-key) cryptography** and the **public key infrastructure (PKI)** that HTTPS still relies on (see [[SSL TLS and HTTPS]]).

In the 1980s MIT's **Kerberos** introduced **ticket-based authentication**: a trusted third party checks who you are once and hands out tickets that services accept. That is the ancestor of today's token-based systems.

## MFA and biometrics

As the internet grew in the 1990s, usernames and passwords alone fell to brute-force and dictionary attacks. **Multi-factor authentication** combined what you know, what you have and what you are (see [[Authentication and Authorization]]), and **biometric** systems started recognising people from physical traits.

# Modern times and what's next

Cloud computing, mobile devices and API-based architectures needed new approaches:

- `OAuth 2.0`: letting one app access another's data without sharing passwords. See [[OAuth]].
- `JWT`: signed, self-contained tokens. See [[JSON Web Tokens]].
- `Zero trust`: never trust a request because of where it comes from; verify every one.
- `Passwordless`: WebAuthn and passkeys replace passwords with a private key kept in your device's hardware.

Still emerging:

- `Decentralized identity`: identities you control yourself, often built on blockchain ideas. Promising, but early.
- `Behavioral biometrics`: recognising you by how you type, swipe or move.
- `Post-quantum cryptography`: a large enough quantum computer would break RSA and today's other public-key algorithms. In August 2024 NIST published its first post-quantum standards (FIPS 203, 204 and 205), and systems are starting to move to them.
