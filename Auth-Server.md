# Overview

The Auth Server menu covers the following important features to configure and manage Auth server.
- Sessions
- Server configuration
- Keys
- Logging
- Clients
- Scopes
- Enabled Acrs
- Agama deployment

## Sessions

The Janssen Server OP stores user session data in persistence. This screen lists the active session details and the administrator can revoke the sessions of the selected user.

![image](https://github.com/GluuFederation/flex/assets/32794267/fb483b40-7f87-4568-bb84-2af9661bb6cd)

## Keys

The JWKS is a set of keys containing the public keys that should be used to verify any JSON Web Token (JWT) issued by the authorization server.

![image](https://github.com/GluuFederation/flex/assets/32794267/c7215e6c-eeda-45dc-a8b8-813f021308dd)

## Auth Server Configuration Properties

The auth server [configuration properties](https://docs.jans.io/head/admin/reference/json/properties/janssenauthserver-properties/) can be updated using GUI. 

![image](https://github.com/GluuFederation/flex/assets/32794267/f852846e-4ce7-48ef-8f3b-0ccadfed60f0)

## Logging

Following AS configuration properties can be used to customize AS logging:

- **Log level:** Specify the [log levels](https://docs.jans.io/head/admin/auth-server/logging/log-levels/) of loggers
- **Log layout:** Logging layout used for Jans Authorization Server loggers
- **Enable HTTP Logging:** Enable/disable the request/response logging filter. Disabled by default.
- **Disable JDK Logger?:** Choose whether to disable JDK loggers
- **Enable Oauth Audit Logging?:** enable OAuth Audit Logging

## Clients

The logged-in user with appropriate permissions can view, register, edit and delete OIDC clients on auth server using Admin UI.

![image](https://github.com/GluuFederation/flex/assets/32794267/68f08e78-f0e3-428e-a370-0e021f60f598)

The Client Metadata are as follows:

|Client fields|Description|Required|
|-------------|-----------|--------|
|Client name|Name of the Client to be presented to the End-User.|false|
|Client secret|Client Secret. The same Client Secret value MUST NOT be assigned to multiple Clients.|false|
|Description|Description of the client.|false|
|Authn method token endpoint|Requested Client Authentication method for the Token Endpoint. The options are client_secret_post, client_secret_basic, client_secret_jwt, private_key_jwt, and none.|false|
|Subject type|Subject type requested for responses to this Client. The subject_types_supported Discovery parameter contains a list of the supported subject_type values for this server. Valid types include pairwise and public.|false|
|Sector Identifier URI|URL using the https scheme to be used in calculating Pseudonymous Identifiers by the OP. The URL references a file with a single JSON array of redirect_uri values.|false|
|Grants|List of the OAuth 2.0 Grant Types that the Client is declaring that it will restrict itself to using.|false|














