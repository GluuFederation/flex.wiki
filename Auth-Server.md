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

The auth server configuration properties can be updated using GUI. Here is the [link](https://docs.jans.io/head/admin/reference/json/properties/janssenauthserver-properties/) providing details of each configuration property.

![image](https://github.com/GluuFederation/flex/assets/32794267/f852846e-4ce7-48ef-8f3b-0ccadfed60f0)

## Logging

Following AS configuration properties can be used to customize AS logging:

- **Log level:** Specify the [log levels](https://docs.jans.io/head/admin/auth-server/logging/log-levels/) of loggers
- **Log layout:** Logging layout used for Jans Authorization Server loggers
- **Enable HTTP Logging:** Enable/disable the request/response logging filter. Disabled by default.
- **Disable JDK Logger?:** Choose whether to disable JDK loggers
- **Enable Oauth Audit Logging?:** enable OAuth Audit Logging












