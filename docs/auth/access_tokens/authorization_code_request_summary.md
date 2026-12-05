# Authorization Code Request (OAuth 2.0)

**Source:** [Authorization Code Request - OAuth.com](https://www.oauth.com/oauth2-servers/access-tokens/authorization-code-request/)

## Overview
* **Purpose:** Used when an application exchanges an authorization code for an access token.
* **Mechanism:** After the user returns via the redirect URL, the application extracts the authorization code from the URL and sends a request to the authorization server's **token endpoint**.

---

## Request Parameters

The access token request includes the following parameters:

* **`grant_type`** *(required)*
  * Must be set to `"authorization_code"`.
* **`code`** *(required)*
  * The authorization code previously received by the client from the authorization server.
* **`redirect_uri`** *(possibly required)*
  * If included in the initial authorization request, the service must require it in the token request as well.
  * Must be an **exact match** of the redirect URI used when generating the authorization code; otherwise, the service must reject the request.
* **`code_verifier`** *(required for PKCE support)*
  * Required if the client included a `code_challenge` parameter in the initial authorization request.
  * The plaintext string used to calculate the hash previously sent in `code_challenge`.
* **`client_id`** *(required if no other client authentication is present)*
  * Not required if authenticating via HTTP Basic Auth or another method; otherwise required.
* **Client Authentication (for clients issued a `client_secret`)**
  * The server must authenticate the client.
  * **Common methods:** Accepting a `client_secret` parameter in the request body, or using HTTP Basic Auth.
  * **Advanced methods:** The spec permits any form of client authentication (such as a public/private key pair, or a signed JWT per RFC 7523).

---

## Verifying the Authorization Code Grant

The authorization server must perform the following verification steps in order:

1. **Parameter & Client Check:** Check for all required parameters and authenticate the client (if issued credentials).
2. **Code Validity:** Check that the authorization code is valid and has not expired.
3. **Client Ownership:** Verify that the provided authorization code was issued to the identified client.
4. **Redirect URI Match:** Ensure the `redirect_uri` parameter matches the `redirect_uri` used to request the authorization code.
5. **PKCE Verification:** Calculate the SHA256 hash of the `code_verifier` presented in the token request and compare it with the `code_challenge` from the initial authorization request. A match confirms the same client is making both requests.
6. **Token Issuance:** If all checks pass, generate an access token and respond.

---

## Example Request (Confidential Client)

```http
POST /oauth/token HTTP/1.1
Host: authorization-server.com

grant_type=authorization_code
&code=xxxxxxxxxxx
&redirect_uri=https://example-app.com/redirect
&code_verifier=Th7UHJdLswIYQxwSg29DbK1a_d9o41uNMTRmuH0PM8zyoMAQ
&client_id=xxxxxxxxxx
&client_secret=xxxxxxxxxx
```

---

## Security Considerations

### Preventing Replay Attacks
* **Single-Use Enforcement:** If an authorization code is used more than once, the authorization server must deny subsequent requests.
  * *Database-backed codes:* Easily handled by marking the stored code as used.
  * *Self-encoded codes:* Track used codes in a cache for the lifetime of the code. Once expired, the code drops out of the cache and will be rejected based on its expiration date anyway.
* **Attack Mitigation:** Reusing an authorization code should be treated as an attack. If possible, the service should **revoke the previous access tokens** issued from that authorization code.