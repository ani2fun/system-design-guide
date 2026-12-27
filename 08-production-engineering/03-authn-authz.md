---
title: "Authentication & Authorization"
summary: "Two questions kept apart: who you are (authN) and what you may do (authZ) — sessions vs JWTs, OAuth/OIDC delegated login, RBAC vs ABAC, and where the access check belongs."
essential: true
---

# 🔐 Authentication & Authorization

> **Prerequisites:** [API Design](/synapse/system-design-from-first-principles/foundations/api-design), [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) | **You'll be able to:** keep authentication and authorization as two separate design decisions; choose between server-side sessions and JWTs and defend the revocation trade-off; and reason about where an access check belongs — gateway, service, or between services.

---

## 🤷 Why Bother?

HTTP has no memory. Each request reaches your server as a stranger. Nothing in a raw `GET /account` says *whose* account this is, or whether the caller may see it. If you do nothing, every endpoint is open to the entire internet.

The simple fix is to send a username and password with every request. That *"works"* for one afternoon, and then three problems arrive:

1. **The password leaks.** Sending it on every call copies it into logs, proxies, and crash reports a hundred times a day. One leak, and the account is gone. You can quietly replace a session, but you can't replace someone's password behind their back.
2. **You've mixed up two questions:** *who is this?* and *what may they do?* A valid login doesn't mean that the caller may delete another user's post.
3. **You can't offer "Log in with Google"** unless your server handles people's Google passwords, and nobody should ever do that.

So the real problem splits in two, and keeping the two apart is the whole discipline of this lesson:

- **Authentication (authN)** means *proving who you are.* The system checks some proof, and decides that this request belongs to user 12345.
- **Authorization (authZ)** means *deciding what you may do.* You're user 12345, so may you read this document, delete this order, or open this admin page?

AuthN happens first, and once. AuthZ happens on every protected action. Confusing them causes a large share of real breaches. A system that checks identity perfectly and permissions carelessly will happily let a logged-in attacker read everyone else's data.

---

## 💡 Intuition first

Picture a members' club with a coat check.

**Authentication is the front door.** You show your ID once. The doorman doesn't want to check your passport every time you cross a room, so he gives you a numbered ticket, and writes your name next to that number in a book behind the desk. From then on, you just show the ticket. That's a **session**. The proof stays with the *club* (in the book), and you carry only a number that means nothing by itself.

**There's a second kind of ticket.** Instead of a number, the doorman gives you a **sealed card** that says *"Bearer: Alice, Member, expires 9 PM,"* stamped with a seal that only the club owns. Any staff member can read it and check the seal, *without walking back to the book*. That's a **token**, such as a JWT (JSON Web Token). The proof travels with you, and the club keeps no record per guest.

The trade is clear at once. With the book, the club can cross out your name the moment it throws you out, but every check costs a walk to the desk. With the card, there's no walk.

But once it's handed out, it's valid until it expires, and there's nothing to cross out. That tension, **easy to check anywhere vs. easy to cancel at once**, runs through everything below.

**Authorization is separate from all of this.** The ticket says only *who* you are. Whether you may enter the VIP lounge is another rule, which the club applies *after* it reads your ticket. That decision belongs to the club, never to the guest. A guest who can give themselves VIP access by editing their own card is exactly the bug that the second half of this lesson prevents.

Hold on to three sentences:

- AuthN proves identity.
- AuthZ grants access.
- A JWT is a signed *"you are X"* that anyone can check without a database, and the price is that you can't tear it up early.

---

## ⚙️ How it works

### 🔑 AuthN, part 1: passwords done right

Before any session or token exists, the user proves who they are once, usually with a password. One rule matters most: **you never store the password.** You store a value made from it, so that a stolen database doesn't hand the attacker every account.

Store a **salted hash**:

- **Hashing** turns the password into a fixed fingerprint that nobody can turn back.
- **The salt** is a random value, different for each user, that you mix in first. Two people with the same password then get different fingerprints, and tables of precomputed hashes become useless.
- **The function must be slow, and built for passwords:** bcrypt, scrypt, or Argon2, *not* a fast general hash like SHA-256. The slowness is deliberate, because it makes guessing at scale expensive `[web: OWASP Password Storage Cheat Sheet]`. Argon2id is the current first choice, and bcrypt is widely used and still acceptable `[web: OWASP Password Storage Cheat Sheet]`.

To check a login, you hash the submitted password with the stored salt, and compare. You never save the password itself anywhere.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definition — hash, salt, and pepper.** The *hash* is the one-way fingerprint. The *salt* is a random value, unique per user and not secret, stored next to each hash. A *pepper* is an optional secret added to every hash, and kept outside the database.

The exact settings (how slow, how much memory) affect security and change over time. Follow OWASP's current guidance, not this lesson `[web: OWASP Password Storage Cheat Sheet]`.

</div>

Once the user has proved who they are, we don't want to check the password on every request. That's what sessions and tokens are for.

### 🎫 AuthN, part 2: sessions vs. tokens

**Server-side sessions.** After a successful login, the server creates a long random **session ID**. It saves a record for it (user ID, expiry, perhaps roles), often in Redis or a database, and sends the ID back in a cookie. Every later request carries that cookie. The server looks up the ID and knows who you are. The ID itself means nothing. All the truth lives on the server.

**Tokens (JWT).** A JSON Web Token carries its own proof. It has three parts, separated by dots: a header, a **payload of claims** (such as `sub: 12345`, `role: member`, `exp: <time>`), and a **signature** `[web: RFC 7519]`. The server signs the first two parts with a shared secret (HMAC) or a private key (RSA or ECDSA). When a request arrives with a token, the server **checks the signature**. If it's valid, the server trusts the claims, with *no lookup at all*.

Be careful: the claims are encoded, not encrypted, so anyone can read a JWT. The signature protects them from being *changed*, not from being *seen* `[web: RFC 7519]`.

Here's how one request gets checked in each model. This difference drives every design decision:

```mermaid
flowchart TD
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data   fill:#ffedd5,stroke:#ea580c,color:#7c2d12;

    R["Request arrives<br/>with credential"]:::client

    subgraph S["Session model"]
        direction TB
        S1["Read session ID<br/>from cookie"]:::svc
        S2[("Look up ID<br/>in session store")]:::data
        S3{"Found &amp;<br/>not expired?"}:::svc
        S1 --> S2 --> S3
    end

    subgraph J["JWT model"]
        direction TB
        J1["Read token<br/>from header"]:::svc
        J2["Recompute signature<br/>with server key"]:::svc
        J3{"Signature valid<br/>&amp; exp in future?"}:::svc
        J1 --> J2 --> J3
    end

    R --> S1
    R --> J1
    S3 -->|yes| OK["Identity established"]:::svc
    J3 -->|yes| OK

    class R client
```

The session path reads a datastore on every request (the orange cylinder). The JWT path is a local calculation. That's the whole scaling argument for JWTs. Read it the other way, and it's the whole argument *against* them: there's no record to delete.

**The fix: short-lived access tokens plus refresh tokens.** You can't recall a signed JWT before it expires. So make **access tokens short-lived** (minutes), and pair each with a **refresh token** that lasts longer `[web: OAuth 2.0 — RFC 6749]`:

1. The access token does the work on each request, with no lookup.
2. When it expires, the client quietly trades the refresh token for a new one.
3. The server *does* check the refresh token against its records. So when a user logs out, changes a password, or reports a theft, you cancel the refresh token, and no new access tokens appear.

The damage then shrinks to the few minutes left on the last access token. It's a practical middle ground: almost no lookups most of the time, and a way to cancel where it counts.

### 🤝 Delegated auth: OAuth 2.0 and OIDC ("Log in with Google")

You want people to sign in with Google, and your server should never see their Google password. The standard for that is **OAuth 2.0** `[web: OAuth 2.0 — RFC 6749]`. It works like a hotel key card. The front desk checks your ID, and gives you a card that opens one room until checkout. The door never sees your ID, and the card doesn't open anything else.

OAuth was designed to hand over limited *access*, which is authorization. **OpenID Connect (OIDC)** is a thin layer on top that adds a signed **ID token**, so you also learn *who* the user is. That turns OAuth into a way to log in `[web: OpenID Connect Core]`.

There are four roles:

- the **resource owner**: the user;
- the **client**: your app;
- the **authorization server**: Google's login and consent page;
- the **resource server**: the API that holds the user's data.

The recommended flow for web and mobile apps is the **authorization code flow**. Your app never touches the password. It gets a short-lived *code*, and trades that for tokens in a direct call `[web: OAuth 2.0 — RFC 6749]`.

```mermaid
sequenceDiagram
    autonumber
    actor U as User (resource owner)
    participant A as Your app (client)
    participant AS as Auth server (Google)
    participant RS as Resource server (API)

    U->>A: Click "Log in with Google"
    A->>U: Redirect to auth server<br/>(client id, scopes, redirect URI, state)
    U->>AS: Authenticate + consent
    AS->>U: Redirect back with one-time<br/>authorization code
    U->>A: Deliver code (+ state) to redirect URI
    A->>AS: Exchange code + client secret<br/>(back channel)
    AS->>A: Access token (+ refresh token,<br/>+ ID token for OIDC)
    A->>RS: Call API with access token
    RS->>RS: Verify token, check scopes
    RS->>A: Protected resource
```

Three details carry the security:

- **The code works once, and expires quickly.** Your server trades it for tokens in a direct call, where it also proves its own identity. So stealing the code from the browser's redirect isn't enough `[web: OAuth 2.0 — RFC 6749]`.
- **The `state` parameter** is a random value that your app creates, and checks when the user comes back. It stops an attacker from slipping their own response into the user's session (cross-site request forgery) `[web: OAuth 2.0 — RFC 6749]`.
- **PKCE** ties the code to the app that asked for it, through a proof that only that app holds `[web: RFC 7636]`. Apps that can't keep a secret, such as mobile and single-page apps, must use it. Current guidance recommends it for every other app too `[web: RFC 9700]`.

The scopes that your app asks for (such as `email` or `calendar.read`) set the limits of its access, and the resource server enforces them on every call.

### 🚪 AuthZ: who may do what

Authentication told you *who*. Authorization decides *what's allowed*, and two models dominate.

**RBAC (role-based access control).** Users get **roles** (`viewer`, `editor`, `admin`), and roles carry **permissions** (`document:read`, `document:write`). The check is *"does this user's role include the permission that this action needs?"* It's simple, easy to audit, and it matches how organizations think (*"give the new hire the editor role"*). It struggles when permissions depend on *context*: *"editors may edit, but only documents in their own department, and only during business hours."* You end up creating a separate role for every combination.

**ABAC (attribute-based access control).** The decision is a **policy** that looks at **attributes** of the user, the resource, and the situation: *allow if `user.department == resource.department` and `user.clearance >= resource.classification`*. It handles detailed rules without extra roles. In return, policies are more complex to evaluate, and *"what can Alice do?"* is harder to answer. Real systems often mix the two: roles for the broad structure, and attributes for the fine print.

**Where does the check live?** This is the architectural decision:

- **Broad checks belong at the edge,** in the **API gateway** ([Load Balancing & Gateways](/synapse/system-design-from-first-principles/building-blocks/load-balancing-and-gateways)). Is this caller authenticated? Was this token issued for this API? These checks are cheap, and they stop unauthenticated traffic before it reaches your services.
- **Detailed checks belong in the service that owns the data.** *May Alice edit **this** document?* depends on who owns it and which department it's in. The gateway can't know that Alice doesn't own document 88. The document service can.

So the common pattern is that the gateway authenticates and does the broad checks, and each service does its own detailed ones. A shared library or policy component keeps the rules consistent.

### 🛡️ Service-to-service auth

Inside your network, service A calls service B. B still has to ask *"who is calling, and may they?"* They're the same two questions, one layer down. There are two common answers, and a [service mesh](/synapse/system-design-from-first-principles/production-engineering/service-discovery-and-mesh) helps with both:

- **mTLS (mutual TLS).** Both sides show certificates, and each checks the other's. The mesh can issue, replace, and enforce these certificates automatically. Every service gets a strong identity, and your code never touches a key.
- **Signed service tokens.** The caller shows a short-lived signed token, often a JWT that names the *service* instead of a user. It's the same idea, applied to machines instead of people.

(A service token is really just [encoded data](/synapse/system-design-from-first-principles/data-foundations/encoding-and-evolution) that crosses a boundary. So the same questions about compatibility apply when you change its claims.)

---

## ⚖️ Trade-offs

The central choice for user logins is session vs. JWT. Neither one is *"modern"* or *"legacy."* They trade different things.

| Dimension | Server-side session | JWT (access token) |
| --- | --- | --- |
| **State** | Stateful — server keeps a per-session record | Stateless — nothing stored; claims live in the token |
| **Revocation** | Instant — delete the record and it's dead | Hard — valid until `exp`; needs a denylist or short TTL + refresh to approximate |
| **Scale / verification cost** | A store lookup per request (network hop; shared store can bottleneck) | Local signature check; no lookup, easy to scale horizontally |
| **Size on the wire** | Tiny opaque ID | Larger — carries claims on every request |
| **Cross-domain / mobile / SPA** | Cookie-bound; extra work across domains | Portable — send in an `Authorization` header anywhere |
| **Use when** | You need immediate logout/ban, sensitive actions, simpler mental model, single trust domain | Many services must verify independently, you want stateless scaling, or you're already doing OAuth/OIDC |

In practice:

- **Default to sessions** for a classic web app that is one system, where canceling a login at once matters.
- **Choose JWTs** when many independent services must each check identity, without a shared session store. Then *always* pair short-lived access tokens with refresh tokens that you can cancel, so you don't lose that ability entirely.

---

## 🔢 Numbers that matter

These figures orient you, and they aren't law. Adjust them to the threats you face, and follow OWASP's current guidance `[web: OWASP Authentication Cheat Sheet]`.

- **Randomness of session IDs and tokens:** enough that guessing is hopeless. OWASP asks for at least 64 bits in a session ID `[web: OWASP Session Management Cheat Sheet]`, and 128 bits is a common, comfortable choice. *Rule of thumb, not from source:* never build a session ID from something predictable, like a user ID or a timestamp.
- **Access token lifetime:** short, commonly minutes to an hour, so a leaked token soon stops working. *Rule of thumb, not from source:* 15 minutes is a common starting point.
- **Refresh token lifetime:** long, from days to weeks. Make sure that you can cancel it. Ideally, replace it on every use, so you notice when a stolen one appears.
- **Password hashing cost:** tune it so that one check takes a noticeable fraction of a second on your hardware. That's fast enough for a login, and slow enough to make mass guessing expensive `[web: OWASP Password Storage Cheat Sheet]`.
- **Session store size:** N users at once means ~N small records, and one read per request. Size it like any busy cache ([Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers), [Caching](/synapse/system-design-from-first-principles/building-blocks/caching)).

---

## 🏭 In production

**Real systems rarely pick one model and stop.** The common shape at scale is a **hybrid**:

1. Users log in through an identity provider such as Okta, Auth0, Google, or Microsoft Entra ID (formerly Azure AD), often with OIDC.
2. They get a short-lived access token and a refresh token.
3. The edge and the services check the access token without a lookup. The server checks the refresh token against its records at each renewal.

Logging out, changing a password, and *"sign out everywhere"* all work by canceling refresh tokens. If you must cut someone off instantly, you also check a small **denylist** of canceled tokens. That brings back a little state, exactly where you need it.

**Access rules are moving out of application code** and into **policy engines**. With Open Policy Agent, for example, teams write their rules as versioned, testable policies, instead of scattering `if user.role == ...` across services `[web: Open Policy Agent documentation]`. Google's *"BeyondCorp"* model goes further. It decides on every request, instead of trusting anyone who is already inside the network `[web: Google BeyondCorp]`.

**Between services, mTLS through a mesh** is a common way to give every service its own identity, renewed automatically. The infrastructure then answers *"which service is calling?"*, not a secret that someone pasted into a config file. When it breaks, [observability](/synapse/system-design-from-first-principles/production-engineering/observability) shows a spike in failed logins between services. So treat expiring certificates and tokens as real operational events, and plan them with your [deployments](/synapse/system-design-from-first-principles/production-engineering/deployment-strategies).

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Three mistakes sink candidates:**

1. **"Just use JWTs everywhere."** The interviewer asks "how do you log someone out immediately?", and you have no answer, because you can't recall a signed token before `exp`. Have your short-lifetime-plus-refresh story ready, or a denylist.
2. **Checking permissions only in the client.** Hiding an admin button isn't authorization. Anyone can call your API directly, so the server must check every action again.
3. **Storing tokens carelessly.** Any script on the page can read browser `localStorage`, including one that an attacker injected (XSS). Keep credentials in `HttpOnly`, `Secure` cookies `[web: OWASP Session Management Cheat Sheet]`. Never put tokens in URLs, because URLs end up in logs and referrer headers.

</div>

A few more points separate a senior answer from a junior one:

- **Mixing up authN and authZ.** *"The user is logged in"* doesn't mean *"the user may do this."* Always keep them as two sentences in your design. When a logged-in user reads someone else's record, authorization failed, not authentication.
- **Trusting a JWT's claims blindly.** Check the signature first, with an algorithm that *you* choose. In past attacks, servers accepted tokens that declared their own algorithm as *"none"*, or that switched from RSA to HMAC `[web: RFC 8725]`.
- **Forgetting to check the scope.** A valid signature isn't enough. The token's scope and audience must allow this call. A token issued for another purpose isn't a blank check.
- **Detailed checks at the gateway.** The gateway can't know that Alice doesn't own document 88. Put that check in the service that holds the document.
- **Refresh tokens that live long and never change.** They become the real crown jewels. Replace them on every use, and treat a second use of an old one as a sign of theft.

---

## ✅ Check yourself

```quiz
{"prompt": "A user clicks \"Log out\" and expects to be signed out instantly on all devices. Your system authenticates every request with a stateless, signed JWT access token (30-minute expiry) and nothing else. What actually happens?", "options": ["The user is signed out immediately everywhere, because logout deletes the token on the server", "Existing access tokens keep working until they expire (up to 30 minutes), because a signed JWT can't be recalled before exp", "The user can never be signed out, since JWTs never expire", "Logout fails with an error, because JWTs don't support logout at all"], "answer": "Existing access tokens keep working until they expire (up to 30 minutes), because a signed JWT can't be recalled before exp"}
```

```quiz
{"prompt": "Which statement correctly separates authentication from authorization?", "options": ["Authentication decides what you may do; authorization proves who you are", "Authentication proves who you are; authorization decides what you may do", "They are the same check performed twice for safety", "Authorization happens once at login; authentication happens on every request"], "answer": "Authentication proves who you are; authorization decides what you may do"}
```

```quiz
{"prompt": "You need many independent services to each verify a user's identity without sharing a central session store, but you must still support near-immediate logout. Which design best fits?", "options": ["Long-lived JWTs only, so every service verifies locally forever", "Server-side sessions in a single shared store that every service queries on every request", "Short-lived JWT access tokens for stateless per-service verification, paired with revocable refresh tokens for logout", "Send the username and password on every request so each service can re-check the password"], "answer": "Short-lived JWT access tokens for stateless per-service verification, paired with revocable refresh tokens for logout"}
```

```quiz
{"prompt": "In the OAuth 2.0 authorization-code flow for \"Log in with Google,\" why does your app receive a one-time authorization code in the browser redirect rather than the access token directly?", "options": ["Because the code is exchanged for tokens over a back channel where the client authenticates, so intercepting the redirect alone can't steal tokens", "Because access tokens are too large to fit in a URL", "Because Google's servers cannot issue tokens directly", "Because the code is the access token, just renamed"], "answer": "Because the code is exchanged for tokens over a back channel where the client authenticates, so intercepting the redirect alone can't steal tokens"}
```

<details>
<summary>Where should a coarse "is this request authenticated?" check live versus a fine-grained "may Alice edit *this* document?" check, and why?</summary>

**The broad check belongs at the API gateway.** It needs only the token: is the signature valid, is it meant for this API, and has it expired? It's cheap, and it keeps unauthenticated traffic away from your services.

**The detailed check belongs in the service that owns the document.** Whether Alice may edit document 88 depends on its owner, its department, and its state. The gateway has no way to know those things, and the document service does.

So the standard split is to authenticate and do the broad checks at the edge, and to decide about each resource in its own service.

</details>

<details>
<summary>Your team stores JWTs in browser `localStorage` "so they're easy to attach to API calls." What's the risk, and what's the safer default?</summary>

Any JavaScript on the page can read `localStorage`. A single injected script (XSS) can steal the token and act as the user.

The safer default is a cookie with three settings:

- `HttpOnly` hides it from scripts.
- `Secure` sends it only over HTTPS.
- `SameSite` limits when other sites can trigger it.

And never put tokens in URLs, because they leak into server logs, browser history, and `Referer` headers. Easy access is exactly the property that an attacker exploits `[web: OWASP Session Management Cheat Sheet]`.

</details>

<details>
<summary>Why is a fast hash like SHA-256 the wrong choice for storing passwords, and what do you use instead?</summary>

Attackers break password hashes by *guessing*. They steal the database, hash billions of likely passwords, and compare. A fast hash lets them try enormous numbers every second.

Functions built for passwords are deliberately *slow*: Argon2id (preferred), scrypt, or bcrypt. Argon2 and scrypt also need a lot of memory. Every guess then costs real time and money. Add a salt per user, so nobody can use precomputed tables.

The exact settings affect security and change over time, so follow OWASP's current guidance rather than copying numbers `[web: OWASP Password Storage Cheat Sheet]`.

</details>

---

## 🔬 PoC — Proof of concepts

The standards and the server behind *"who are you, and what may you do"*:

- [OAuth 2.0](https://oauth.net/2/) — the authorization framework (RFC 6749/6750) and OIDC on top of
  it; the primary source for the flows this lesson names.
- [Keycloak](https://github.com/keycloak/keycloak) — a full open-source identity provider (it is the
  one Synapse itself uses): realms, clients, tokens and the authorization-code + PKCE flow, runnable.
- [JWT.io](https://jwt.io/) — decode and inspect a JSON Web Token live; the fastest way to see
  exactly what a bearer token carries and how its signature is checked. (Don't paste real production tokens into it.)

---

## 📚 Sources

- `[web: OAuth 2.0 — RFC 6749]` — the OAuth 2.0 Authorization Framework: roles, the authorization-code flow, `state`, and refresh tokens.
- `[web: RFC 7636]` — <a href="https://www.rfc-editor.org/rfc/rfc7636.html" target="_blank" rel="noopener noreferrer">PKCE</a>, which ties an authorization code to the app that asked for it. `[web: RFC 9700]` — <a href="https://www.rfc-editor.org/rfc/rfc9700.html" target="_blank" rel="noopener noreferrer">Best Current Practice for OAuth 2.0 Security</a> (January 2025): required for public clients, recommended for the rest.
- `[web: RFC 7519]` — JSON Web Token (JWT): structure (header/claims/signature), and signed claims. `[web: RFC 8725]` — <a href="https://www.rfc-editor.org/rfc/rfc8725.html" target="_blank" rel="noopener noreferrer">JWT Best Current Practices</a>: verify the algorithm, and reject *"none"*.
- `[web: OpenID Connect Core]` — OIDC identity layer on OAuth 2.0; the ID token that turns delegated authorization into authentication (*"Log in with Google"*).
- `[web: OWASP Authentication Cheat Sheet]` · `[web: OWASP Session Management Cheat Sheet]` · `[web: OWASP Password Storage Cheat Sheet]` · `[web: OWASP Authorization Cheat Sheet]` — defensive practice: session entropy, token storage, salted slow password hashing (Argon2id/bcrypt), and where authorization checks belong.
- `[web: Open Policy Agent documentation]` — <a href="https://www.openpolicyagent.org/docs/" target="_blank" rel="noopener noreferrer">policy as versioned, testable code</a>.
- `[web: Google BeyondCorp]` — per-request authorization instead of perimeter trust, as a production example of pushing authZ to a policy decision point.
- DDIA2 ch. 5 (encoding & evolution) — a signed service token is encoded data crossing a boundary; the same compatibility concerns apply to its claims (used only as a conceptual link, not for security specifics).
