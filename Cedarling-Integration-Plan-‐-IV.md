## Cedarling 

## Generation of Role-to-Cabilities mapping from policy-store

We will have following Top level Features in Admin UI:

- Statistics
- AuthServer
- UserMgmt
- UserClaims
- Storage
- SMTP
- FIDO
- SAML
- AdminUIMgmt

So the Cedar Schema having 

**Statistics**
    
| Permissions | Description |
| ---------- | ------------ |
| https://jans.io/oauth/config/stats.readonly | MAU, Token Issued Count, Access Tokens Graph |
| jans_stat| - |
| https://jans.io/oauth/config/data.readonly | /jans-config-api/api/v1/health/service-status |
    
**Auth_server**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/config/openid/clients.readonly|| 
|https://jans.io/oauth/config/openid/clients.write||
|https://jans.io/oauth/config/openid/clients.delete||
|https://jans.io/oauth/config/scopes.write||
|https://jans.io/oauth/config/scopes.delete||
|https://jans.io/oauth/config/scopes.readonly||
|https://jans.io/oauth/config/jwks.readonly||
|https://jans.io/oauth/config/jwks.write||
|https://jans.io/oauth/config/jwks.delete||
|https://jans.io/oauth/jans-auth-server/config/properties.readonly||
|https://jans.io/oauth/jans-auth-server/config/properties.write||
|https://jans.io/oauth/config/logging.readonly||
|https://jans.io/oauth/config/logging.write||
|https://jans.io/auth/ssa.admin||
|https://jans.io/auth/ssa.portal||
|https://jans.io/auth/ssa.developer||
|https://jans.io/oauth/config/acrs.readonly||
|https://jans.io/oauth/config/acrs.write||
|https://jans.io/oauth/config/acrs.delete||
|https://jans.io/oauth/config/scripts.readonly||
|https://jans.io/oauth/config/scripts.write||
|https://jans.io/oauth/config/scripts.delete||
|https://jans.io/oauth/config/database/ldap.readonly||
|https://jans.io/oauth/config/database/ldap.write||
|https://jans.io/oauth/config/database/ldap.delete||
|https://jans.io/oauth/jans-auth-server/session.readonly||
|https://jans.io/oauth/jans-auth-server/session.delete||
|revoke_session||
|https://jans.io/oauth/config/properties.readonly||
|https://jans.io/oauth/config/properties.write||
|https://jans.io/oauth/config/jans_asset-read||
|https://jans.io/oauth/config/jans_asset-write||
|https://jans.io/oauth/config/jans_asset-delete||

**User_mgmt**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/config/user.readonly||
|https://jans.io/oauth/config/user.write||
|https://jans.io/oauth/config/user.delete||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/role.readonly||
|https://jans.io/oauth/config/attributes.readonly||

**User_claims**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/config/attributes.readonly||
|https://jans.io/oauth/config/attributes.write||
|https://jans.io/oauth/config/attributes.delete||

**Storage**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/config/cache.readonly||
|https://jans.io/oauth/config/cache.write||
|https://jans.io/oauth/jans-auth-server/config/properties.readonly||
|https://jans.io/oauth/jans-auth-server/config/properties.write||

**SMTP**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/config/smtp.readonly||
|https://jans.io/oauth/config/smtp.write||

**SCIM**

|Permissions|Description|
|----------|------------|
|https://jans.io/scim/config.readonly||
|https://jans.io/scim/config.write||

**FIDO**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/config/fido2.readonly||
|https://jans.io/oauth/config/fido2.write||

**SAML**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/config/saml-config.readonly||
|https://jans.io/oauth/config/saml-config.write||

**Admin UI mgmt**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/jans-auth-server/config/adminui/license.readonly||
|https://jans.io/oauth/jans-auth-server/config/adminui/license.write||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/role.readonly||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/role.write||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/role.delete||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.readonly||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.write||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.delete||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.readonly||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.write||
|https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.delete||
|https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly||
|https://jans.io/oauth/jans-auth-server/config/adminui/webhook.write||
|https://jans.io/oauth/jans-auth-server/config/adminui/webhook.delete||

**Jans Lock**

|Permissions|Description|
|----------|------------|
|https://jans.io/oauth/lock-config.readonly||
|https://jans.io/oauth/lock-config.write||


