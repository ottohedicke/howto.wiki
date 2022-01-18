This is how this is supposed to work.
First a client_credentials request to the token endpoint needs to be issued. That would generate an access token (say access-token-1) and a refresh token (say refresh-token-1).
Once the access token is near expiry, a new access token and refresh token can be obtained by issuing a refresh_token request with refresh-token-1. This would generate a new access token (access-token-2) AND a new refresh token (refresh-token-2).
While access-token-2 is near expiry, another set of access and refresh tokens can be obtained by issuing a refresh_token request with refresh-token-2 and NOT refresh-token-1. If refresh-token-1 is used, it wont work. Also at this point if an attempt is made to refresh the token using refresh-token-1, then a subsequent refresh_token request with the correct token (refresh-token-2) will also fail.

Basically, a refresh token can be used only once. For the next request, the newly obtained refresh token has to be used. Also, this will work until 13 hours have elapsed since the first client_credentials request. After that, refresh_token requests wont work, and a fresh set of tokens need to be obtained using a client_credentials request. With the fresh refresh token, once again refresh_token requests can be issued, and so on.

- refresh tokens can only be used once
- refresh tokens can only be used to fetch a new access token
- the api credentials have to be used every 13 hours to fetch a new access token
- trying to fetch a new access token with the wrong refresh token will lead to ...