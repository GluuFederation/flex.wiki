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

The auth server configuration properties can be updated using GUI. The following tables include the name and description of each configurable property.

|Name|Description|
|----|-----------|
|Issuer|URL using the https scheme that OP asserts as Issuer identifier|
|Base Endpoint|The base URL for endpoints|
|Authorization Endpoint|The authorization endpoint URL|
|Token Endpoint|The token endpoint URL|