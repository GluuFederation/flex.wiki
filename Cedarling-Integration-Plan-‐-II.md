# Storing Cedarling Policy store in Admin UI Configuration (in persistence)

1. During Admin UI installation, the installer will store a policy-store json containing policies based on the default role-capabilities mapping in the Admin UI configuration (persisted storage: mysql/postgres).

2. The Admin UI retrieves the policy store json using the Config API, which reads the policy-store json from the Admin UI configuration (persisted storage: mysql/postgres).

3. When the role-capabilities mapping is modified in the Admin UI, it invokes an API to update the policy store json in the Admin UI configuration (persisted storage: mysql/postgres).

<img width="1075" height="918" alt="image" src="https://github.com/user-attachments/assets/67c52386-e78a-4cda-828a-fbabfd41b50c" />


# Logout in Admin UI

1. Admin UI follows Front-Channel Logout (https://openid.net/specs/openid-connect-frontchannel-1_0.html#RPLogout).

2. Admin UI Web OIDC Client has `jansPostLogoutRedirectURI` and `jansLogoutURI` (frontChannelLogoutUri) set in persistence.

3. On click of logout link Admin UI calls end-Session-Endpoint of auth server passing `state` and `jansPostLogoutRedirectURI` as query parameters.

```
https://{admin-ui-hostname}/jans-auth/restv1/end_session?state=27578b8c-a299-43dd-8926-8f1284fe368f&post_logout_redirect_uri=https://{admin-ui-hostname}/admin
```

4. The Auth server (see https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/java/io/jans/as/server/session/ws/rs/EndSessionRestWebServiceImpl.java#L123)
- removes session from persistence and cookies
- renders iframe in a page with the registered logout URI (frontChannelLogoutUri). Upon receiving a request to render the logout URI in an iframe, the RP clears state associated with the logged-in session, including any cookies and HTML5 local storage.

At the end it is redirected to `jansPostLogoutRedirectURI`.