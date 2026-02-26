# RhinoAccountsManager

RhinoAccountsManager
RhinoAccountsManager class
Performs various Rhino Accounts-related tasks.

### Derived Classes:

Namespace: Rhino.Runtime.RhinoAccounts

## Constructors (1)

RhinoAccountsManager()
Initializes a new instance of the RhinoAccountsManager class

## Methods (8)

ExecuteProtectedCode(Action<SecretKey> protectedCode)
Any synchronous method in the <b>IRhinoAccountsManager</b> class must be executed within the function passed to this method, or an <b>InvalidOperationException</b> will be thrown.
ExecuteProtectedCodeAsync(Func<SecretKey, Task> protectedCode)
Any asynchronous method in the <b>IRhinoAccountsManager</b> class must be executed within the function passed to this method, or an <b>InvalidOperationException</b> will be thrown.
GetAuthTokensAsync(String clientId,String clientSecret, IEnumerable<string> scope,String prompt,Int32? maxAge,Boolean showUI, IProgress<RhinoAccoountsProgressInfo> progress, SecretKey secretKey,CancellationToken cancellationToken)
Asynchronously retrieves auth tokens with the given criteria from the Rhino Accounts server.
GetAuthTokensAsync(String clientId,String clientSecret, SecretKey secretKey,CancellationToken cancellationToken)
Asynchronously retrieves auth tokens with the given criteria from the Rhino Accounts server.
RevokeAuthTokenAsync(IOAuth2Token oauth2Token, SecretKey secretKey,CancellationToken cancellationToken)
Invalidates/revokes an <b>IOAuth2Token</b> object from the Rhino Accounts server.
TryGetAuthTokens(String clientId, IEnumerable<string> scope, SecretKey secretKey)
Attempts to return cached auth tokens that match the given criteria if any have been stored in cache.
TryGetAuthTokens(String clientId, SecretKey secretKey)
Attempts to return cached auth tokens that match the given criteria if any have been stored in cache.
UpdateOpenIDConnectTokenAsync(IOpenIDConnectToken currentToken, IOAuth2Token oauth2Token, SecretKey secretKey,CancellationToken cancellationToken)
Updates an OpenID Connect token so that it contains the latest user information by contacting the Rhino Account's server userinfo endpoint using a compatible O
