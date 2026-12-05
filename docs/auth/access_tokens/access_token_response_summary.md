# Access Token Response (OAuth 2.0)

**Source:** [Access Token Response - OAuth.com](https://www.oauth.com/oauth2-servers/access-tokens/access-token-response/)

## Successful Response

When an access token request is valid, the authorization server generates an access token (and optional refresh token) and returns them to the client along with additional authorization properties.

### Required HTTP Header
* **`Cache-Control: no-store`**: Must be included when responding with an access token to ensure clients do not cache the request.

### Response Properties
* **`access_token`** *(required)*
  * The access token string as issued by the authorization server.
* **`token_type`** *(required)*
  * The type of token issued, typically just the string `"Bearer"`.
* **`expires_in`** *(recommended)*
  * If the access token expires, the duration of time (in seconds) the access token is granted for.
* **`refresh_token`** *(optional)*
  * Returned if the access token will expire, allowing applications to obtain another access token.
  * *Exception:* Tokens issued with the **implicit grant** cannot be issued a refresh token.
* **`scope`** *(optional / conditionally required)*
  * **Optional** if the scope granted by the user is identical to the scope requested by the app.
  * **Required** if the granted scope differs from the requested scope (e.g., if the user modified the scope).

### Example Successful Response
```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token":"MTQ0NjJkZmQ5OTM2NDE1ZTZjNGZmZjI3",
  "token_type":"Bearer",
  "expires_in":3600,
  "refresh_token":"IwOGYzYTlmM2YxOTQ5MGE3YmNmMDFkNTVk",
  "scope":"create"
}
```

---

## Access Tokens (Bearer Format)
* **Specification:** Defined in **RFC 6750**.
* **Structure:** No required structure is defined by the spec; servers can generate strings and implement tokens however they want.
* **Valid Characters:** Alphanumeric characters plus the punctuation characters `-._~+/`.
* **Implementation Approaches:**
  * Generate a random string and store it in a database with associated user and scope info.
  * Use self-encoded tokens where the token string itself contains all necessary information.

---

## Unsuccessful (Error) Response

If the access token request is invalid, the server returns a JSON error response with an **HTTP 400** status code (unless specified otherwise).

### Required Parameter: `error`
Must be one of the following exact values:
* **`invalid_request`**: Request is missing a required parameter, includes an unsupported parameter, or repeats a parameter.
* **`invalid_client`**: Client authentication failed (e.g., invalid client ID or secret). **Must return an HTTP 401 response** in this case.
* **`invalid_grant`**: The authorization code (or user's password in the password grant) is invalid or expired, or the `redirect_uri` in the token request does not match the `redirect_uri` used in the authorization grant.
* **`invalid_scope`**: For requests that include a scope (e.g., `password` or `client_credentials` grants), indicates an invalid scope value.
* **`unauthorized_client`**: The client is not authorized to use the requested grant type (e.g., an app restricted from using the Implicit grant).
* **`unsupported_grant_type`**: The requested grant type is not recognized by the authorization server (use this instead of `invalid_request` for unknown grant types).

### Optional Error Parameters
*(Intended for developers, not end users—though because developers often pass them straight to end users, keeping them somewhat helpful to end users is recommended.)*
* **`error_description`**: Can only include **ASCII characters** and should be a sentence or two at most describing the circumstance of the error.
* **`error_uri`**: A link to API documentation providing information on how to correct the specific error encountered.

### Example Error Response
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
Cache-Control: no-store

{
  "error": "invalid_request",
  "error_description": "Request was missing the 'redirect_uri' parameter.",
  "error_uri": "See the full API docs at https://authorization-server.com/docs/access_token"
}
```