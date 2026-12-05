# Client Credentials Grant (OAuth 2.0)

**Source:** [Client Credentials - OAuth.com](https://www.oauth.com/oauth2-servers/access-tokens/client-credentials/)

## Overview
* **Purpose:** Used when applications request an access token to access **their own resources**, rather than on behalf of a user.

## Request Parameters

The access token request includes the following parameters:

* **`grant_type`** *(required)*
  * Must be set to `client_credentials`.

* **`scope`** *(optional)*
  * A service can support different scopes for the client credentials grant, though in practice, not many services actually support this.

* **Client Authentication** *(required)*
  * The client must authenticate itself for this request.
  * **Common methods:** The service typically accepts either `client_id` and `client_secret` as additional request parameters, or receives the client ID and secret via the HTTP Basic auth header.

## Example Request

```http
POST /token HTTP/1.1
Host: authorization-server.com

grant_type=client_credentials
&client_id=xxxxxxxxxx
&client_secret=xxxxxxxxxx
```

## Response
* Refer to the **Access Token Response** specification for details on the parameters to return when generating an access token or responding to errors.