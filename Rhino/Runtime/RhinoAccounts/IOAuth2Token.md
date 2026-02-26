# IOAuth2Token

IOAuth2Token
IOAuth2Token interface
Represents an OAuth2 Token that can be used for authorization purposes.

### Derived Classes:

Namespace: Rhino.Runtime.RhinoAccounts

## Properties (4)

Exp
The expiration of the token. Expired tokens will be considered invalid by the Rhino Accounts server.
IsExpired
True if the token is expired; False otherwise.
RawToken
The raw token that can be passed to various servers for authorization.
Scope
The scope of the token.
