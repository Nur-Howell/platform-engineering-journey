# Understanding OAuth 2.0 PKCE (Proof Key for Code Exchange)

**PKCE** (**Proof Key for Code Exchange**, pronounced *"pixie"*) is a security extension to the **OAuth 2.0 Authorization Code flow**, formally defined in **RFC 7636**.

In simple terms, PKCE **proves that the exact same application instance that started a login request is the one finishing it**. Even if an attacker intercepts the short-lived **authorization code**, they cannot exchange it for an **access token** without the matching one-time secret.

---

## Why PKCE Exists

In a standard OAuth 2.0 Authorization Code flow, the authorization server redirects the user back to your application with a temporary **authorization code**, and your application exchanges that code for an **access token**.

* **Without PKCE:**
  * On mobile devices or in browsers, a malicious app or script could intercept the redirect URL containing the authorization code and exchange it for an access token.
  * Attackers could also perform **authorization code injection** (similar to CSRF) by injecting a stolen authorization code into a victim's active session.
* **With PKCE:**
  * Every login attempt generates a fresh, single-use cryptographic pairing (`code_verifier` and `code_challenge`).
  * Even if an attacker captures the authorization code in transit, they do not possess the original `code_verifier` required to redeem it.

---

## How PKCE Works (Step by Step)

```text
+---------------+                               +-----------------------+
|               |                               |                       |
|  Client App   |                               | Authorization Server  |
|               |                               |                       |
+-------+-------+                               +-----------+-----------+
        |                                                   |
        | 1. Generate random `code_verifier`                |
        | 2. Hash into `code_challenge` (S256)              |
        |                                                   |
        | 3. Authorization Request + `code_challenge`       |
        |-------------------------------------------------->|
        |                                                   |
        | 4. User authenticates & consents                  |
        |                                                   |
        | 5. Redirect back with `authorization_code`        |
        |<--------------------------------------------------|
        |                                                   |
        | 6. Token Request (`authorization_code`            |
        |    + original `code_verifier`)                    |
        |-------------------------------------------------->|
        |                                                   |
        |    7. Server hashes `code_verifier` and verifies  |
        |       it matches `code_challenge`                 |
        |                                                   |
        | 8. Access Token (and optional Refresh Token)      |
        |<--------------------------------------------------|
        |                                                   |
```

### Detailed Breakdown

1. **Create a Secret (`code_verifier`):**
   Right before initiating login, the client generates a cryptographically random, high-entropy string (43–128 characters) called the **`code_verifier`**.
2. **Derive a Public Lock (`code_challenge`):**
   The client transforms the `code_verifier`—ideally using SHA-256 and Base64URL encoding (`code_challenge_method=S256`)—to produce the **`code_challenge`**. The client sends this `code_challenge` alongside the initial authorization request.
3. **User Logs In & Code is Returned:**
   The authorization server stores the `code_challenge`, authenticates the user, and redirects back to the client with a temporary **`authorization_code`**.
4. **Prove Ownership (`code_verifier`):**
   The client sends a `POST` request to the token endpoint containing both the **`authorization_code`** and the original, unhashed **`code_verifier`**.
5. **Server Verifies & Issues Token:**
   The authorization server hashes the received `code_verifier` using `S256` and compares the result to the `code_challenge` saved in Step 3. If they match, the server issues the **access token**.

---

## Key Best Practices

* **Use PKCE on every Authorization Code flow:**
  Although PKCE was originally created for public clients (mobile/native apps and Single-Page Applications) that cannot safely store a static secret, current OAuth 2.0 security best practices (`oauth.net` and `oauth.com`) recommend using PKCE for **all** OAuth clients—including confidential server-side web applications.
* **PKCE is not a replacement for `client_secret`:**
  PKCE protects against authorization code interception and injection, whereas a `client_secret` authenticates the client application itself. If your application is a confidential client with a `client_secret`, use **both** PKCE and client authentication.
* **Generate a fresh pair per request:**
  Always create a brand-new `code_verifier` and `code_challenge` for every login attempt—never reuse static values.
* **Prefer `S256` over `plain`:**
  Always use SHA-256 (`code_challenge_method=S256`) unless a constrained environment strictly prevents hashing.

---

## References

* [OAuth.net — PKCE (Proof Key for Code Exchange)](https://oauth.net/2/pkce/)
* [OAuth.com — PKCE](https://www.oauth.com/oauth2-servers/pkce/)
* [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://datatracker.ietf.org/doc/html/rfc7636)