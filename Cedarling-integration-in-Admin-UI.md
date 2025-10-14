## Cedarling: logic to add scopes into access_token

We will maintain following resource:scopes mapping in `adminui_resource_scopes_mapping` table in database.
<details>
<summary>TABLE: adminui_resource_scopes_mapping</summary>

| Resource | Access Type | Scopes |
|-----------|--------------|--------|
| dashboard | READ | https://jans.io/oauth/config/stats.readonly,<br>jans_stat,<br>https://jans.io/oauth/config/data.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| license | READ | https://jans.io/oauth/jans-auth-server/config/adminui/license.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| license | WRITE | https://jans.io/oauth/jans-auth-server/config/adminui/license.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| mau | READ | https://jans.io/oauth/config/stats.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| settings | READ | https://jans.io/oauth/config/scripts.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/properties.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| settings | WRITE | https://jans.io/oauth/jans-auth-server/config/adminui/properties.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| webhooks | READ | https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| webhooks | WRITE | https://jans.io/oauth/jans-auth-server/config/adminui/webhook.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| webhooks | DELETE | https://jans.io/oauth/jans-auth-server/config/adminui/webhook.delete,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| assets | READ | https://jans.io/oauth/config/jans_asset-read,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| assets | WRITE | https://jans.io/oauth/config/jans_asset-write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| assets | DELETE | https://jans.io/oauth/config/jans_asset-delete,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| auditLogs | READ | https://jans.io/oauth/config/logging.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| clients | READ | https://jans.io/oauth/config/openid/clients.readonly,<br>https://jans.io/oauth/config/scopes.readonly,<br>https://jans.io/oauth/config/scripts.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| clients | WRITE | https://jans.io/oauth/config/openid/clients.write,<br>https://jans.io/oauth/config/scopes.readonly,<br>https://jans.io/oauth/config/scripts.readonly,<br>https://jans.io/oauth/jans-auth-server/config/properties.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| clients | DELETE | https://jans.io/oauth/config/openid/clients.delete,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| scopes | READ | https://jans.io/oauth/config/scopes.readonly,<br>https://jans.io/oauth/config/attributes.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| scopes | WRITE | https://jans.io/oauth/config/scopes.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| scopes | DELETE | https://jans.io/oauth/config/scopes.delete,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| keys | READ | https://jans.io/oauth/config/jwks.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| authenticationServerConfiguration | READ | https://jans.io/oauth/jans-auth-server/config/properties.readonly,<br>https://jans.io/oauth/config/acrs.readonly,<br>https://jans.io/oauth/config/scripts.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| authenticationServerConfiguration | WRITE | https://jans.io/oauth/jans-auth-server/config/properties.write,<br>https://jans.io/oauth/config/acrs.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| logging | READ | https://jans.io/oauth/config/logging.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| logging | WRITE | https://jans.io/oauth/config/logging.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| authentication | READ | https://jans.io/oauth/config/database/ldap.readonly,<br>https://jans.io/oauth/config/scripts.readonly,<br>https://jans.io/oauth/config/acrs.readonly,<br>https://jans.io/oauth/jans-auth-server/config/properties.readonly,<br>https://jans.io/oauth/config/agama.readonly,<br>https://jans.io/oauth/config/agama-repo.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| authentication | WRITE | https://jans.io/oauth/config/database/ldap.write,<br>https://jans.io/oauth/jans-auth-server/config/properties.write,<br>https://jans.io/oauth/config/agama.write,<br>https://jans.io/oauth/config/agama-repo.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| configApiConfiguration | READ | https://jans.io/oauth/config/properties.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| configApiConfiguration | WRITE | https://jans.io/oauth/config/properties.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| session | READ | https://jans.io/oauth/jans-auth-server/session.readonly,<br>revoke_session,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| session | DELETE | https://jans.io/oauth/jans-auth-server/session.delete,<br>revoke_session,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| users | READ | https://jans.io/oauth/config/user.readonly,<br>https://jans.io/oauth/config/attributes.readonly,<br>https://jans.io/oauth/jans-auth-server/config/properties.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| users | WRITE | https://jans.io/oauth/config/user.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| users | DELETE | https://jans.io/oauth/config/user.delete,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| scripts | READ | https://jans.io/oauth/config/scripts.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| scripts | WRITE | https://jans.io/oauth/config/scripts.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| scripts | DELETE | https://jans.io/oauth/config/scripts.delete,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| attributes | READ | https://jans.io/oauth/config/attributes.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| attributes | WRITE | https://jans.io/oauth/config/attributes.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| attributes | DELETE | https://jans.io/oauth/config/attributes.delete,<br>https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| cache | READ | https://jans.io/oauth/config/cache.readonly |
| cache | WRITE | https://jans.io/oauth/config/cache.write |
| persistence | READ | https://jans.io/oauth/jans-auth-server/config/properties.readonly |
| smtp | READ | https://jans.io/oauth/config/smtp.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| smtp | WRITE | https://jans.io/oauth/config/smtp.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| scim | READ | https://jans.io/scim/config.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| scim | WRITE | https://jans.io/scim/config.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| fido | READ | https://jans.io/oauth/config/fido2.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| fido | WRITE | https://jans.io/oauth/config/fido2.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| saml | READ | https://jans.io/oauth/config/saml-config.readonly,<br>https://jans.io/oauth/config/saml.readonly,<br>https://jans.io/idp/saml.readonly,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| saml | WRITE | https://jans.io/oauth/config/saml-config.write,<br>https://jans.io/idp/saml.write,<br>https://jans.io/oauth/config/saml.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| saml | DELETE | https://jans.io/idp/saml.delete,<br>https://jans.io/oauth/config/saml.write,<br>https://jans.io/oauth/jans-auth-server/config/adminui/logging.write |
| lock | READ | https://jans.io/oauth/lock-config.readonly,<br>https://jans.io/oauth/lock/read-all,<br>jans_stat,<br>https://jans.io/oauth/lock/telemetry.readonly |
| lock | WRITE | https://jans.io/oauth/lock-config.write,<br>https://jans.io/oauth/lock/telemetry.write,<br>https://jans.io/oauth/lock/log.write,<br>https://jans.io/oauth/lock/health.write |
</details>


Now, suppose we have following below policies in policy-store, we will write logic in Update_token script of admin-ui : 

1. Get all the policies by role (e.g. `auditor`) 
2. Get the actions and resources other those policies. Here in the below example the actions of a policy are READ, WRITE, DELETE and resource is `dashboard`. 
3. On updating the policy-store, the backend will refer `adminui_resource_scopes_mapping` table and pull and aggregate the scopes matching with READ, WRITE, DELETE actions and `dashboard` resource.
4. In this way the script will aggregate all the scopes for each role, matching with actions and resource of each and every policy in policy-store. This role-to-scopes mapping will be saved in Admin UI configuration (persistence).
5. The update token script will refer this role-to-scopes mapping to add the required scopes into the access_token based on the role of the logged-in user.

<details>

 <summary>Sample Policies</summary>

```
@id("AdminCanManageAuthServerConfiguration")
permit (
  principal in Gluu::Flex::AdminUI::Role::"admin",
  action in [Gluu::Flex::AdminUI::Action::"read",
  Gluu::Flex::AdminUI::Action::"write",
  Gluu::Flex::AdminUI::Action::"delete"],
  resource is Gluu::Flex::AdminUI::Resources::AuthServerAndConfiguration
);

@id("AdminCanManageUserIdentityAndAccess")
permit (
  principal in Gluu::Flex::AdminUI::Role::"admin",
  action in [Gluu::Flex::AdminUI::Action::"read",
  Gluu::Flex::AdminUI::Action::"write",
  Gluu::Flex::AdminUI::Action::"delete"],
  resource is Gluu::Flex::AdminUI::Resources::IdentityAndAccess
);

@id("AdminCanManageSystemMonitoring")
permit (
  principal in Gluu::Flex::AdminUI::Role::"admin",
  action in [Gluu::Flex::AdminUI::Action::"read",
  Gluu::Flex::AdminUI::Action::"write",
  Gluu::Flex::AdminUI::Action::"delete"],
  resource is Gluu::Flex::AdminUI::Resources::SystemAndMonitoring
);

@id("AdminCanManageService")
permit (
  principal in Gluu::Flex::AdminUI::Role::"admin",
  action in [Gluu::Flex::AdminUI::Action::"read",
  Gluu::Flex::AdminUI::Action::"write",
  Gluu::Flex::AdminUI::Action::"delete"],
  resource is Gluu::Flex::AdminUI::Resources::Service
);

// few sample policies without resource grouping

@id("AuditorCanManageDashboard")
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read", Gluu::Flex::AdminUI::Action::"Write", Gluu::Flex::AdminUI::Action::"Delete"],
  resource is Gluu::Flex::AdminUI::Resources::dashboard
);

@id("AuditorCanManageHealth")
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read", Gluu::Flex::AdminUI::Action::"Write", Gluu::Flex::AdminUI::Action::"Delete"],
  resource is Gluu::Flex::AdminUI::Resources::health
);

@id("AuditorCanReadLicense")
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::license
);

@id("AuditorCanReadMAU")
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::mau
);


@id("AuditorCanReadSettings")
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::settings
);

@id("AuditorCanReadWebhooks")
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::webhooks
);

@id("AuditorCanReadAssets")
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::assets
);

@id("AuditorCanReadAuditLogs")
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::auditlogs
);
```
</details>

<details>

 <summary>DB scripts of **adminui_resource_scopes_mapping** table</summary>

```
-- Create the table
CREATE TABLE adminui_resource_scopes_mapping (
id SERIAL PRIMARY KEY,
resource VARCHAR(100) NOT NULL,
access_type VARCHAR(20) NOT NULL,
scopes TEXT[] NOT NULL
);

-- Create an index on resource and access_type for faster lookups
CREATE INDEX idx_adminui_resource_access_type
ON adminui_resource_scopes_mapping (resource, access_type);

-- Insert the records
INSERT INTO adminui_resource_scopes_mapping (resource, access_type, scopes) VALUES
('dashboard', 'READ', ARRAY[
'https://jans.io/oauth/config/stats.readonly',
'jans_stat',
'https://jans.io/oauth/config/data.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('license', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/license.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('license', 'WRITE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/license.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('mau', 'READ', ARRAY[
'https://jans.io/oauth/config/stats.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('settings', 'READ', ARRAY[
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('settings', 'WRITE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/properties.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('webhooks', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('webhooks', 'WRITE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('webhooks', 'DELETE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('assets', 'READ', ARRAY[
'https://jans.io/oauth/config/jans_asset-read',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('assets', 'WRITE', ARRAY[
'https://jans.io/oauth/config/jans_asset-write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('assets', 'DELETE', ARRAY[
'https://jans.io/oauth/config/jans_asset-delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('auditLogs', 'READ', ARRAY[
'https://jans.io/oauth/config/logging.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('clients', 'READ', ARRAY[
'https://jans.io/oauth/config/openid/clients.readonly',
'https://jans.io/oauth/config/scopes.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('clients', 'READ', ARRAY[
'https://jans.io/oauth/config/openid/clients.readonly',
'https://jans.io/oauth/config/scopes.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('clients', 'WRITE', ARRAY[
'https://jans.io/oauth/config/openid/clients.write',
'https://jans.io/oauth/config/scopes.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('clients', 'DELETE', ARRAY[
'https://jans.io/oauth/config/openid/clients.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scopes', 'READ', ARRAY[
'https://jans.io/oauth/config/scopes.readonly',
'https://jans.io/oauth/config/attributes.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scopes', 'WRITE', ARRAY[
'https://jans.io/oauth/config/scopes.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scopes', 'DELETE', ARRAY[
'https://jans.io/oauth/config/scopes.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('keys', 'READ', ARRAY[
'https://jans.io/oauth/config/jwks.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authenticationServerConfiguration', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/config/acrs.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authenticationServerConfiguration', 'WRITE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/properties.write',
'https://jans.io/oauth/config/acrs.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('logging', 'READ', ARRAY[
'https://jans.io/oauth/config/logging.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('logging', 'WRITE', ARRAY[
'https://jans.io/oauth/config/logging.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authentication', 'READ', ARRAY[
'https://jans.io/oauth/config/database/ldap.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/config/acrs.readonly',
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/config/agama.readonly',
'https://jans.io/oauth/config/agama-repo.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authentication', 'WRITE', ARRAY[
'https://jans.io/oauth/config/database/ldap.write',
'https://jans.io/oauth/jans-auth-server/config/properties.write',
'https://jans.io/oauth/config/agama.write',
'https://jans.io/oauth/config/agama-repo.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('configApiConfiguration', 'READ', ARRAY[
'https://jans.io/oauth/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('configApiConfiguration', 'WRITE', ARRAY[
'https://jans.io/oauth/config/properties.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('session', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/session.readonly',
'revoke_session',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('session', 'DELETE', ARRAY[
'https://jans.io/oauth/jans-auth-server/session.delete',
'revoke_session',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('users', 'READ', ARRAY[
'ttps://jans.io/oauth/config/user.readonly',
'https://jans.io/oauth/config/attributes.readonly',
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('users', 'WRITE', ARRAY[
'ttps://jans.io/oauth/config/user.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('users', 'DELETE', ARRAY[
'ttps://jans.io/oauth/config/user.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scripts', 'READ', ARRAY[
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scripts', 'WRITE', ARRAY[
'https://jans.io/oauth/config/scripts.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scripts', 'DELETE', ARRAY[
'https://jans.io/oauth/config/scripts.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('attributes', 'READ', ARRAY[
'https://jans.io/oauth/config/attributes.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('attributes', 'WRITE', ARRAY[
'https://jans.io/oauth/config/attributes.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('attributes', 'DELETE', ARRAY[
'https://jans.io/oauth/config/attributes.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('cache', 'READ', ARRAY[
'https://jans.io/oauth/config/cache.readonly'
]
),
('cache', 'WRITE', ARRAY[
'https://jans.io/oauth/config/cache.write'
]
),
('persistence', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/properties.readonly'
]
),
('smtp', 'READ', ARRAY[
'https://jans.io/oauth/config/smtp.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('smtp', 'WRITE', ARRAY[
'https://jans.io/oauth/config/smtp.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scim', 'READ', ARRAY[
'https://jans.io/scim/config.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scim', 'WRITE', ARRAY[
'https://jans.io/scim/config.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('fido', 'READ', ARRAY[
'https://jans.io/oauth/config/fido2.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('fido', 'WRITE', ARRAY[
'https://jans.io/oauth/config/fido2.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('saml', 'READ', ARRAY[
'https://jans.io/oauth/config/saml-config.readonly',
'https://jans.io/oauth/config/saml.readonly',
'https://jans.io/idp/saml.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('saml', 'WRITE', ARRAY[
'https://jans.io/oauth/config/saml-config.write',
'https://jans.io/idp/saml.write',
'https://jans.io/oauth/config/saml.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('saml', 'jans_asset-delete', ARRAY[
'https://jans.io/idp/saml.delete',
'https://jans.io/oauth/config/saml.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('lock', 'READ', ARRAY[
'https://jans.io/oauth/lock-config.readonly',
'https://jans.io/oauth/lock/read-all',
'jans_stat',
'https://jans.io/oauth/lock/telemetry.readonly'
]
),
('lock', 'WRITE', ARRAY[
'https://jans.io/oauth/lock-config.write',
'https://jans.io/oauth/lock/telemetry.write',
'https://jans.io/oauth/lock/log.write',
'https://jans.io/oauth/lock/health.write'
]
);

```
</details>

<details>
<summary>Policy Store</summary>
https://raw.githubusercontent.com/duttarnab/cedarling_store/refs/heads/agama-lab-policy-designer/3cf98caf8e7fdb289c922ba9514118dcba716ce426ae.json
</details>

<details>
<summary>Code to create role-to-scopes mapping from policy-store</summary>

```


package org.example;


import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ArrayNode;

import java.io.IOException;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.Base64;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

/**
 * Maps principals found inside policy-store policies to scopes (scopes) derived from SQL JSON.
 *
 * Key functionalities:
 * - Decodes base64 policy_content for each policy
 * - Extracts principals matching pattern Gluu::Flex::AdminUI::Role::...
 * - Maps resources in policy to scopes using resourcesJson
 * - Falls back to schema decoding when resources are not directly found
 *
 * Returns: Map<principal, Set<scopes>>
 */
public final class PolicyToScopeMapper {

    // Constants
    private static final ObjectMapper MAPPER = new ObjectMapper();
    private static final Locale DEFAULT_LOCALE = Locale.ROOT;

    // Regex patterns for parsing Cedar DSL
    private static final Pattern PRINCIPAL_PATTERN =
            Pattern.compile("Gluu::Flex::AdminUI::Role::\"([A-Za-z0-9_\\-\\.]+)");
    private static final Pattern RESOURCE_ASSIGNMENT_PATTERN =
            Pattern.compile("resource\\s*(?:==|in|is)\\s*([^;\\n]+)");
    private static final Pattern SINGLE_ACTION_PATTERN =
            Pattern.compile("action\\s*==\\s*([^;\\n]+)");
    private static final Pattern MULTI_ACTION_PATTERN =
            Pattern.compile("action\\s*in\\s*\\[([^\\]]+)\\]");

    private PolicyToScopeMapper() {
        // Utility class - prevent instantiation
    }

    /**
     * Main entry point for mapping principals to scopes.
     *
     * @param policyStoreJson Root JSON containing policy_stores array
     * @param resourcesJson JSON array from SQL with resource and scopes arrays
     * @return Map of principal (sanitized lowercase) to set of scopes
     */
    public static Map<String, Set<String>> mapPrincipalsToScopes(JsonNode policyStoreJson, JsonNode resourcesJson) {
        Map<String, Set<String>> resourceToCaps = buildResourceToScopes(resourcesJson);
        Set<String> allResourceKeys = resourceToCaps.keySet();
        Map<String, Set<String>> principalToScopes = new HashMap<>();

        ArrayNode policyStores = getPolicyStoresArray(policyStoreJson);

        for (JsonNode policyStore : policyStores) {
            ArrayNode policies = getArrayNode(policyStore, "policies");
            if (policies == null) continue;

            for (JsonNode policy : policies) {
                processPolicy(policy, policyStore, resourceToCaps, allResourceKeys, principalToScopes);
            }
        }

        return principalToScopes;
    }

    /**
     * Processes a single policy to extract principals and map them to scopes.
     */
    private static void processPolicy(JsonNode policy, JsonNode policyStore,
                                      Map<String, Set<String>> resourceToCaps,
                                      Set<String> allResourceKeys,
                                      Map<String, Set<String>> principalToScopes) {
        String cedarDsl = decodeBase64ToString(policy, "policy_content");
        if (cedarDsl == null) return;

        Set<String> principals = extractPrincipalsFromCedarDsl(cedarDsl);
        if (principals.isEmpty()) return;

        JsonNode schemaNode = decodeBase64ToJson(policyStore, "schema");
        Set<String> policyResources = extractResourceActionPairs(cedarDsl, schemaNode);
        Set<String> aggregatedScopes = aggregateScopes(policyResources, resourceToCaps, allResourceKeys);

        // Attach scopes to principals
        for (String principal : principals) {
            principalToScopes.computeIfAbsent(principal, k -> new HashSet<>()).addAll(aggregatedScopes);
        }
    }

    /**
     * Aggregates scopes from policy resources using direct matching and schema fallback.
     */
    private static Set<String> aggregateScopes(Set<String> policyResources,
                                               Map<String, Set<String>> resourceToCaps,
                                               Set<String> allResourceKeys) {
        Set<String> aggregatedScopes = new HashSet<>();

        for (String rawResource : policyResources) {
            if (rawResource == null || rawResource.isEmpty()) continue;

            String resourceKey = rawResource.toLowerCase(DEFAULT_LOCALE);
            findAndAddScopes(resourceKey, resourceToCaps, allResourceKeys, aggregatedScopes);
        }

        return aggregatedScopes;
    }

    /**
     * Finds scopes for a resource key and adds them to the aggregated set.
     */
    private static void findAndAddScopes(String resourceKey,
                                         Map<String, Set<String>> resourceToCaps,
                                         Set<String> allResourceKeys,
                                         Set<String> aggregatedScopes) {
        // Direct match
        if (resourceToCaps.containsKey(resourceKey)) {
            aggregatedScopes.addAll(resourceToCaps.get(resourceKey));
            return;
        }

        // Case-insensitive match
        allResourceKeys.stream()
                .filter(key -> key.equalsIgnoreCase(resourceKey))
                .findFirst()
                .ifPresent(matchedKey -> aggregatedScopes.addAll(resourceToCaps.get(matchedKey)));
    }

    // ==================== HELPER METHODS ====================

    /**
     * Gets policy stores array from JSON, handling both array and single object formats.
     */
    private static ArrayNode getPolicyStoresArray(JsonNode policyStoreJson) {
        ArrayNode policyStores = getArrayNode(policyStoreJson, "policy_stores");
        if (policyStores == null) {
            policyStores = MAPPER.createArrayNode().add(policyStoreJson);
        }
        return policyStores;
    }

    /**
     * Extracts array node from parent JSON, converting objects to arrays if needed.
     */
    private static ArrayNode getArrayNode(JsonNode parent, String field) {
        if (parent == null) return null;

        ArrayNode arrayNode = MAPPER.createArrayNode();
        JsonNode node = parent.path(field);

        if (node != null && node.isObject()) {
            // Convert object to array of values
            node.fields().forEachRemaining(entry -> arrayNode.add(entry.getValue()));
        } else if (node != null && node.isArray()) {
            return (ArrayNode) node;
        }

        return arrayNode;
    }

    /**
     * Extracts principals from Cedar DSL policy content.
     */
    private static Set<String> extractPrincipalsFromCedarDsl(String cedarDsl) {
        Set<String> principals = new HashSet<>();
        Matcher matcher = PRINCIPAL_PATTERN.matcher(cedarDsl);

        while (matcher.find()) {
            principals.add(matcher.group(1).toLowerCase(DEFAULT_LOCALE));
        }

        return principals;
    }

    /**
     * Extracts resource-action pairs from Cedar DSL policy.
     */
    private static Set<String> extractResourceActionPairs(String policy, JsonNode schemaNode) {
        Set<String> resources = extractResourcesFromPolicy(policy);
        Set<String> actions = extractActionsFromPolicy(policy);

        return buildResourceActionPairs(resources, actions, schemaNode);
    }

    /**
     * Extracts resources from policy text.
     */
    private static Set<String> extractResourcesFromPolicy(String policy) {
        Set<String> resources = new HashSet<>();
        Matcher matcher = RESOURCE_ASSIGNMENT_PATTERN.matcher(policy);

        while (matcher.find()) {
            String resourceValue = cleanValue(matcher.group(1));
            extractResourcesFromValue(resourceValue, resources);
        }

        return resources;
    }

    /**
     * Extracts resources from a resource value (single or array).
     */
    private static void extractResourcesFromValue(String resourceValue, Set<String> resources) {
        if (resourceValue.startsWith("[") && resourceValue.endsWith("]")) {
            // Array form: [Resource1, Resource2]
            String arrayContent = resourceValue.substring(1, resourceValue.length() - 1);
            Arrays.stream(arrayContent.split(","))
                    .map(PolicyToScopeMapper::cleanValue)
                    .map(PolicyToScopeMapper::normalizeResource)
                    .filter(cleaned -> !cleaned.isEmpty())
                    .forEach(resources::add);
        } else if (!resourceValue.isEmpty()) {
            // Single resource
            resources.add(normalizeResource(resourceValue));
        }
    }

    /**
     * Extracts actions from policy text.
     */
    private static Set<String> extractActionsFromPolicy(String policy) {
        Set<String> actions = new HashSet<>();

        // Single action
        Matcher singleMatcher = SINGLE_ACTION_PATTERN.matcher(policy);
        if (singleMatcher.find()) {
            actions.add(normalizeAction(cleanValue(singleMatcher.group(1))));
        }

        // Multiple actions
        Matcher multiMatcher = MULTI_ACTION_PATTERN.matcher(policy);
        if (multiMatcher.find()) {
            String actionsString = multiMatcher.group(1);
            Arrays.stream(actionsString.split(","))
                    .map(PolicyToScopeMapper::cleanValue)
                    .map(PolicyToScopeMapper::normalizeAction)
                    .filter(cleaned -> !cleaned.isEmpty())
                    .forEach(actions::add);
        }

        return actions;
    }

    /**
     * Builds resource-action pairs combining resources and actions.
     */
    private static Set<String> buildResourceActionPairs(Set<String> resources, Set<String> actions, JsonNode schemaNode) {
        Set<String> pairs = new HashSet<>();

        for (String resource : resources) {
            Map<String, Set<String>> entityTypeToMembers = schemaNode == null ?
                    Collections.emptyMap() : buildEntityTypeIndex(schemaNode, resource);

            Set<String> resourceSet = entityTypeToMembers.keySet();
            for (String entity : resourceSet) {
                for (String action : actions) {
                    String pair = (entity + "~" + action).toLowerCase(DEFAULT_LOCALE).replace("\"", "");
                    pairs.add(pair);
                }
            }
        }

        return pairs;
    }

    /**
     * Normalizes resource by removing namespace prefix.
     */
    private static String normalizeResource(String value) {
        return value.replace("Gluu::Flex::AdminUI::Resources::", "").trim();
    }

    /**
     * Normalizes action by removing namespace prefix.
     */
    private static String normalizeAction(String value) {
        return value.replace("Gluu::Flex::AdminUI::Action::", "").trim();
    }

    /**
     * Cleans string value by removing quotes and trimming.
     */
    private static String cleanValue(String value) {
        if (value == null) return null;
        return value.trim()
                .replaceAll("^\"|\"$", "")
                .replaceAll("^'|'$", "")
                .trim();
    }

    /**
     * Builds resource to Scopes mapping from SQL-derived JSON.
     */
    private static Map<String, Set<String>> buildResourceToScopes(JsonNode resourcesJson) {
        Map<String, Set<String>> map = new HashMap<>();
        if (resourcesJson == null) return map;

        Iterable<JsonNode> items = extractResourcesArray(resourcesJson);

        for (JsonNode item : items) {
            String resource = firstNonEmptyText(item, "resource", "name");
            String accessType = firstNonEmptyText(item, "access_type", "accessType", "type");

            if (resource == null || accessType == null) continue;

            String key = (resource + "~" + accessType).toLowerCase(DEFAULT_LOCALE);
            Set<String> scopes = extractScopes(item);

            map.merge(key, scopes, (oldSet, newSet) -> {
                oldSet.addAll(newSet);
                return oldSet;
            });
        }

        return map;
    }

    /**
     * Extracts resources array from JSON structure.
     */
    private static Iterable<JsonNode> extractResourcesArray(JsonNode resourcesJson) {
        if (resourcesJson.isArray()) {
            return resourcesJson;
        } else {
            JsonNode arr = resourcesJson.path("resources");
            return arr.isArray() ? arr : Collections.emptyList();
        }
    }

    /**
     * Extracts scopes from JSON item.
     */
    private static Set<String> extractScopes(JsonNode item) {
        Set<String> scopes = new HashSet<>();
        JsonNode capsNode = item.has("scopes") ? item.get("scopes") : item.get("capability");

        if (capsNode != null && capsNode.isArray()) {
            for (JsonNode capability : capsNode) {
                if (capability.isTextual()) {
                    scopes.add(capability.asText());
                }
            }
        }

        return scopes;
    }

    /**
     * Decodes base64 field to string.
     */
    private static String decodeBase64ToString(JsonNode parent, String field) {
        String base64String = getFieldAsText(parent, field);
        if (base64String == null) return null;

        try {
            byte[] raw = Base64.getDecoder().decode(base64String);
            return new String(raw, StandardCharsets.UTF_8);
        } catch (IllegalArgumentException ex) {
            return null;
        }
    }

    /**
     * Decodes base64 field to JSON.
     */
    private static JsonNode decodeBase64ToJson(JsonNode parent, String field) {
        String base64String = getFieldAsText(parent, field);
        if (base64String == null) return null;

        try {
            byte[] raw = Base64.getDecoder().decode(base64String);
            return MAPPER.readTree(new String(raw, StandardCharsets.UTF_8));
        } catch (IllegalArgumentException | IOException ex) {
            return null;
        }
    }

    /**
     * Gets field value as text, returns null if missing or empty.
     */
    private static String getFieldAsText(JsonNode parent, String field) {
        if (parent == null) return null;
        JsonNode node = parent.path(field);
        if (node.isMissingNode() || node.isNull()) return null;

        String value = node.asText("");
        return value.isEmpty() ? null : value;
    }

    /**
     * Builds entity type index from schema JSON.
     */
    private static Map<String, Set<String>> buildEntityTypeIndex(JsonNode schemaJson, String resource) {
        Map<String, Set<String>> index = new HashMap<>();
        if (schemaJson == null || resource == null) return index;

        String resourceLower = resource.toLowerCase(DEFAULT_LOCALE);
        JsonNode entityTypesNode = findEntityTypesNode(schemaJson);

        if (entityTypesNode != null && !entityTypesNode.isMissingNode()) {
            if (entityTypesNode.isObject()) {
                processEntityTypesObject(entityTypesNode, resourceLower, index);
            } else if (entityTypesNode.isArray()) {
                processEntityTypesArray(entityTypesNode, resourceLower, index);
            }
        }

        return index;
    }

    /**
     * Finds entityTypes node in schema JSON.
     */
    private static JsonNode findEntityTypesNode(JsonNode schemaJson) {
        // Try direct path first
        JsonNode resourcesNode = schemaJson.path("Gluu::Flex::AdminUI::Resources");
        JsonNode entityTypesNode = resourcesNode.has("entityTypes") ?
                resourcesNode.get("entityTypes") : null;

        // Fallback: search for any "entityTypes" field
        return entityTypesNode != null ? entityTypesNode : findNodeByFieldName(schemaJson, "entityTypes");
    }

    /**
     * Processes entity types from object structure.
     */
    private static void processEntityTypesObject(JsonNode entityTypesNode, String resourceLower,
                                                 Map<String, Set<String>> index) {
        entityTypesNode.fields().forEachRemaining(entry -> {
            String entityTypeName = entry.getKey();
            JsonNode entityTypeNode = entry.getValue();

            if (shouldIncludeEntityType(entityTypeName, entityTypeNode, resourceLower)) {
                Set<String> members = extractMemberOfTypes(entityTypeNode);
                index.put(entityTypeName.toLowerCase(DEFAULT_LOCALE), members);
            }
        });
    }

    /**
     * Processes entity types from array structure.
     */
    private static void processEntityTypesArray(JsonNode entityTypesNode, String resourceLower,
                                                Map<String, Set<String>> index) {
        for (JsonNode entityTypeNode : entityTypesNode) {
            String entityTypeName = firstNonEmptyText(entityTypeNode, "name", "entityType", "id");
            if (entityTypeName == null) continue;

            if (shouldIncludeEntityType(entityTypeName, entityTypeNode, resourceLower)) {
                Set<String> members = extractMemberOfTypes(entityTypeNode);
                index.put(entityTypeName.toLowerCase(DEFAULT_LOCALE), members);
            }
        }
    }

    /**
     * Determines if entity type should be included based on resource matching.
     */
    private static boolean shouldIncludeEntityType(String entityTypeName, JsonNode entityTypeNode, String resourceLower) {
        // Direct name match
        if (entityTypeName.equalsIgnoreCase(resourceLower)) {
            return true;
        }

        // MemberOf types match
        JsonNode memberOf = entityTypeNode.path("memberOfTypes");
        if (memberOf.isArray()) {
            for (JsonNode member : memberOf) {
                if (member.isTextual() && member.asText().equalsIgnoreCase(resourceLower)) {
                    return true;
                }
            }
        }

        return false;
    }

    /**
     * Extracts memberOf types from entity type node.
     */
    private static Set<String> extractMemberOfTypes(JsonNode entityTypeNode) {
        Set<String> members = new HashSet<>();
        JsonNode memberOf = entityTypeNode.path("memberOfTypes");

        if (memberOf.isArray()) {
            for (JsonNode member : memberOf) {
                if (member.isTextual()) {
                    members.add(member.asText().toLowerCase(DEFAULT_LOCALE));
                }
            }
        }

        return members;
    }

    /**
     * Finds node by field name using DFS.
     */
    private static JsonNode findNodeByFieldName(JsonNode root, String fieldName) {
        if (root == null) return null;

        Deque<JsonNode> stack = new ArrayDeque<>();
        stack.push(root);

        while (!stack.isEmpty()) {
            JsonNode node = stack.pop();
            if (node.has(fieldName)) return node.get(fieldName);
            if (node.isContainerNode()) {
                node.elements().forEachRemaining(stack::push);
            }
        }

        return null;
    }

    /**
     * Gets first non-empty text value from multiple possible field names.
     */
    private static String firstNonEmptyText(JsonNode node, String... fieldNames) {
        if (node == null) return null;

        for (String field : fieldNames) {
            if (node.has(field) && node.get(field).isTextual()) {
                String value = node.get(field).asText().trim();
                if (!value.isEmpty()) return value;
            }
        }

        return null;
    }

    // ==================== MAIN & UTILITY METHODS ====================

    /**
     * Main method for testing with policy store URL.
     */
    public static Map<String, Set<String>> mapPrincipalsToScopesFromPolicyStoreUrl(String policyStoreUrl,
                                                                                   JsonNode resourcesJson)
            throws IOException {
        JsonNode root = MAPPER.readTree(new URL(policyStoreUrl));
        return mapPrincipalsToScopes(root, resourcesJson);
    }

    /**
     * Demo main method with sample data.
     */
    public static void main(String[] args) {
        try {
            String policyStoreUrl = "https://raw.githubusercontent.com/duttarnab/cedarling_store/refs/heads/agama-lab-policy-designer/3cf98caf8e7fdb289c922ba9514118dcba716ce426ae.json";
            String sqlJson = getSampleSqlJson();

            ObjectMapper mapper = new ObjectMapper();
            JsonNode resourcesJson = mapper.readTree(sqlJson);

            Map<String, Set<String>> principalToScopes =
                    PolicyToScopeMapper.mapPrincipalsToScopesFromPolicyStoreUrl(policyStoreUrl, resourcesJson);

            System.out.println("===== PRINCIPAL → SCOPES MAPPING =====");
            principalToScopes.forEach((principal, scopes) ->
                    System.out.println(principal + " => " + scopes));

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Returns sample SQL JSON for testing.
     */
    private static String getSampleSqlJson() {
        return """
                [
                       {
                         "resource": "dashboard",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/stats.readonly",
                           "jans_stat",
                           "https://jans.io/oauth/config/data.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "license",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/license.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "license",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/license.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "mau",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/stats.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "settings",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/properties.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "settings",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/properties.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "webhooks",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "webhooks",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "webhooks",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "assets",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/jans_asset-read",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "assets",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/jans_asset-write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "assets",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/oauth/config/jans_asset-delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "auditLogs",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/logging.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "clients",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/openid/clients.readonly",
                           "https://jans.io/oauth/config/scopes.readonly",
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "clients",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/openid/clients.write",
                           "https://jans.io/oauth/config/scopes.readonly",
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "clients",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/oauth/config/openid/clients.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scopes",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/scopes.readonly",
                           "https://jans.io/oauth/config/attributes.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scopes",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/scopes.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scopes",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/oauth/config/scopes.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "keys",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/jwks.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "authenticationServerConfiguration",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
                           "https://jans.io/oauth/config/acrs.readonly",
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "authenticationServerConfiguration",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/properties.write",
                           "https://jans.io/oauth/config/acrs.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "logging",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/logging.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "logging",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/logging.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "authentication",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/database/ldap.readonly",
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/config/acrs.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
                           "https://jans.io/oauth/config/agama.readonly",
                           "https://jans.io/oauth/config/agama-repo.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "authentication",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/database/ldap.write",
                           "https://jans.io/oauth/jans-auth-server/config/properties.write",
                           "https://jans.io/oauth/config/agama.write",
                           "https://jans.io/oauth/config/agama-repo.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "configApiConfiguration",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/properties.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "configApiConfiguration",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/properties.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "session",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/session.readonly",
                           "revoke_session",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "session",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/session.delete",
                           "revoke_session",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "users",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/user.readonly",
                           "https://jans.io/oauth/config/attributes.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "users",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/user.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "users",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/oauth/config/user.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scripts",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scripts",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/scripts.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scripts",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/oauth/config/scripts.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "attributes",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/attributes.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "attributes",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/attributes.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "attributes",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/oauth/config/attributes.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "cache",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/cache.readonly"
                         ]
                       },
                       {
                         "resource": "cache",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/cache.write"
                         ]
                       },
                       {
                         "resource": "persistence",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly"
                         ]
                       },
                       {
                         "resource": "smtp",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/smtp.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "smtp",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/smtp.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scim",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/scim/config.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scim",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/scim/config.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "fido",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/fido2.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "fido",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/fido2.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "saml",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/config/saml-config.readonly",
                           "https://jans.io/oauth/config/saml.readonly",
                           "https://jans.io/idp/saml.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "saml",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/config/saml-config.write",
                           "https://jans.io/idp/saml.write",
                           "https://jans.io/oauth/config/saml.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "saml",
                         "access_type": "DELETE",
                         "scopes": [
                           "https://jans.io/idp/saml.delete",
                           "https://jans.io/oauth/config/saml.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "lock",
                         "access_type": "READ",
                         "scopes": [
                           "https://jans.io/oauth/lock-config.readonly",
                           "https://jans.io/oauth/lock/read-all",
                           "jans_stat",
                           "https://jans.io/oauth/lock/telemetry.readonly"
                         ]
                       },
                       {
                         "resource": "lock",
                         "access_type": "WRITE",
                         "scopes": [
                           "https://jans.io/oauth/lock-config.write",
                           "https://jans.io/oauth/lock/telemetry.write",
                           "https://jans.io/oauth/lock/log.write",
                           "https://jans.io/oauth/lock/health.write"
                         ]
                       }
                     ]
                """;
    }
}


```
</details>

## Steps followed for Cedarling integration in Admin UI

1. After Admin UI installation the following **roles**, **permissions** and **role-to-scopes** mapping will be available in Admin UI configuration in persistence (`jansConfDyn` column of `jansAppConf` table).

<details>
<summary>Default roles, permissions, role-to-scopes mapping in configuration</summary>

```
{
  "roles": [
    {
      "role": "admin",
      "description": "",
      "deletable": null
    }
  ],
  "permissions": [
    {
      "tag": "attributes",
      "permission": "https://jans.io/oauth/config/attributes.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "attributes",
      "permission": "https://jans.io/oauth/config/attributes.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "attributes",
      "permission": "https://jans.io/oauth/config/attributes.delete",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "acrs",
      "permission": "https://jans.io/oauth/config/acrs.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "acrs",
      "permission": "https://jans.io/oauth/config/acrs.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "acrs",
      "permission": "https://jans.io/oauth/config/acrs.delete",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scopes",
      "permission": "https://jans.io/oauth/config/scopes.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scopes",
      "permission": "https://jans.io/oauth/config/scopes.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scopes",
      "permission": "https://jans.io/oauth/config/scopes.delete",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scripts",
      "permission": "https://jans.io/oauth/config/scripts.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scripts",
      "permission": "https://jans.io/oauth/config/scripts.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scripts",
      "permission": "https://jans.io/oauth/config/scripts.delete",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "clients",
      "permission": "https://jans.io/oauth/config/openid/clients.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": true
    },
    {
      "tag": "clients",
      "permission": "https://jans.io/oauth/config/openid/clients.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "clients",
      "permission": "https://jans.io/oauth/config/openid/clients.delete",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "smtp",
      "permission": "https://jans.io/oauth/config/smtp.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "smtp",
      "permission": "https://jans.io/oauth/config/smtp.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "smtp",
      "permission": "https://jans.io/oauth/config/smtp.delete",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "logging",
      "permission": "https://jans.io/oauth/config/logging.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "logging",
      "permission": "https://jans.io/oauth/config/logging.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "resources",
      "permission": "https://jans.io/oauth/config/uma/resources.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "resources",
      "permission": "https://jans.io/oauth/config/uma/resources.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "resources",
      "permission": "https://jans.io/oauth/config/uma/resources.delete",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "ldap",
      "permission": "https://jans.io/oauth/config/database/ldap.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "ldap",
      "permission": "https://jans.io/oauth/config/database/ldap.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "ldap",
      "permission": "https://jans.io/oauth/config/database/ldap.delete",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "jwks",
      "permission": "https://jans.io/oauth/config/jwks.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "jwks",
      "permission": "https://jans.io/oauth/config/jwks.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "fido2",
      "permission": "https://jans.io/oauth/config/fido2.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "fido2",
      "permission": "https://jans.io/oauth/config/fido2.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "message",
      "permission": "https://jans.io/oauth/config/message.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "message",
      "permission": "https://jans.io/oauth/config/message.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "cache",
      "permission": "https://jans.io/oauth/config/cache.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "cache",
      "permission": "https://jans.io/oauth/config/cache.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "sql",
      "permission": "https://jans.io/oauth/config/database/sql.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "sql",
      "permission": "https://jans.io/oauth/config/database/sql.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "properties",
      "permission": "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "properties",
      "permission": "https://jans.io/oauth/jans-auth-server/config/properties.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "stats",
      "permission": "https://jans.io/oauth/config/stats.readonly",
      "description": null,
      "defaultPermissionInToken": true,
      "essentialPermissionInAdminUI": true
    },
    {
      "tag": "stats",
      "permission": "jans_stat",
      "description": null,
      "defaultPermissionInToken": true,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "adminui_role",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/role.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "adminui_role",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/role.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "adminui_permission",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": true
    },
    {
      "tag": "adminui_permission",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "adminui_rolePermissionMapping",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.readonly",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": true
    },
    {
      "tag": "adminui_rolePermissionMapping",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.write",
      "description": null,
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "adminui_license",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/license.readonly",
      "description": null,
      "defaultPermissionInToken": true,
      "essentialPermissionInAdminUI": true
    },
    {
      "tag": "adminui_license",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/license.write",
      "description": null,
      "defaultPermissionInToken": true,
      "essentialPermissionInAdminUI": true
    },
    {
      "tag": "openid",
      "permission": "openid",
      "description": null,
      "defaultPermissionInToken": true,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "ssa",
      "permission": "https://jans.io/oauth/config/ssa.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "ssa",
      "permission": "https://jans.io/auth/ssa.admin",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "ssa",
      "permission": "https://jans.io/auth/ssa.portal",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "ssa",
      "permission": "https://jans.io/auth/ssa.developer",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "organization",
      "permission": "https://jans.io/oauth/config/organization.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "organization",
      "permission": "https://jans.io/oauth/config/organization.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "user",
      "permission": "https://jans.io/oauth/config/user.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "user",
      "permission": "https://jans.io/oauth/config/user.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "user",
      "permission": "https://jans.io/oauth/config/user.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "agama",
      "permission": "https://jans.io/oauth/config/agama.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "agama",
      "permission": "https://jans.io/oauth/config/agama.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "agama",
      "permission": "https://jans.io/oauth/config/agama.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "session",
      "permission": "https://jans.io/oauth/jans-auth-server/session.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "session",
      "permission": "https://jans.io/oauth/jans-auth-server/session.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "plugin",
      "permission": "https://jans.io/oauth/config/plugin.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "properties",
      "permission": "https://jans.io/oauth/config/properties.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "properties",
      "permission": "https://jans.io/oauth/config/properties.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "authorizations",
      "permission": "https://jans.io/oauth/client/authorizations.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "authorizations",
      "permission": "https://jans.io/oauth/client/authorizations.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "jans-link",
      "permission": "https://jans.io/oauth/config/jans-link.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "jans-link",
      "permission": "https://jans.io/oauth/config/jans-link.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "saml-config",
      "permission": "https://jans.io/oauth/config/saml-config.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "saml-config",
      "permission": "https://jans.io/oauth/config/saml-config.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "saml-scope",
      "permission": "https://jans.io/oauth/config/saml-scope.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "saml-scope",
      "permission": "https://jans.io/oauth/config/saml-scope.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "webhook",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "webhook",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "webhook",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "properties",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/properties.readonly",
      "description": "",
      "defaultPermissionInToken": true,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "properties",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/properties.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "logging",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": true
    },
    {
      "tag": "scim_bulk",
      "permission": "https://jans.io/scim/bulk",
      "description": "Send requests to the bulk endpoint",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_users",
      "permission": "https://jans.io/scim/users.write",
      "description": "Modify user resources",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_fido",
      "permission": "https://jans.io/scim/fido.read",
      "description": "Query fido resources",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim",
      "permission": "https://jans.io/scim/all-resources.search",
      "description": "Access the root .search endpoint",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_fido2",
      "permission": "https://jans.io/scim/fido2.read",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_groups",
      "permission": "https://jans.io/scim/groups.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_users",
      "permission": "https://jans.io/scim/users.read",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_groups",
      "permission": "https://jans.io/scim/groups.read",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_fido2",
      "permission": "https://jans.io/scim/fido2.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_fido",
      "permission": "https://jans.io/scim/fido.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "revoke_session",
      "permission": "revoke_session",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "data",
      "permission": "https://jans.io/oauth/config/data.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": true
    },
    {
      "tag": "fido2",
      "permission": "https://jans.io/oauth/config/fido2.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "jwks",
      "permission": "https://jans.io/oauth/config/jwks.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_config",
      "permission": "https://jans.io/scim/config.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "scim_config",
      "permission": "https://jans.io/scim/config.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "adminui_role",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/role.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "adminui_permission",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "adminui_rolePermissionMapping",
      "permission": "https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "saml",
      "permission": "https://jans.io/oauth/config/saml.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "saml",
      "permission": "https://jans.io/oauth/config/saml.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "idp_config",
      "permission": "https://jans.io/idp/config.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "idp_config",
      "permission": "https://jans.io/idp/config.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "idp_realm",
      "permission": "https://jans.io/idp/realm.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "idp_realm",
      "permission": "https://jans.io/idp/realm.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "idp_saml",
      "permission": "https://jans.io/idp/saml.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "idp_saml",
      "permission": "https://jans.io/idp/saml.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "idp_saml",
      "permission": "https://jans.io/idp/saml.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "app-version",
      "permission": "https://jans.io/oauth/config/app-version.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "kc-link-config",
      "permission": "https://jans.io/oauth/kc-link-config.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "kc-link-config",
      "permission": "https://jans.io/oauth/kc-link-config.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock-config",
      "permission": "https://jans.io/oauth/lock-config.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock-config",
      "permission": "https://jans.io/oauth/lock-config.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "jans_asset",
      "permission": "https://jans.io/oauth/config/jans_asset-read",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "jans_asset",
      "permission": "https://jans.io/oauth/config/jans_asset-write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "jans_asset",
      "permission": "https://jans.io/oauth/config/jans_asset-delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock_audit",
      "permission": "https://jans.io/oauth/lock/audit.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock_audit",
      "permission": "https://jans.io/oauth/lock/audit.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock_health",
      "permission": "https://jans.io/oauth/lock/health.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock_health",
      "permission": "https://jans.io/oauth/lock/health.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock_log",
      "permission": "https://jans.io/oauth/lock/log.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock_log",
      "permission": "https://jans.io/oauth/lock/log.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock_telemetry",
      "permission": "https://jans.io/oauth/lock/telemetry.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock_telemetry",
      "permission": "https://jans.io/oauth/lock/telemetry.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "token",
      "permission": "https://jans.io/oauth/config/token.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "token",
      "permission": "https://jans.io/oauth/config/token.write",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "token",
      "permission": "https://jans.io/oauth/config/token.delete",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "agama-repo",
      "permission": "https://jans.io/oauth/config/agama-repo.readonly",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    },
    {
      "tag": "lock",
      "permission": "https://jans.io/oauth/lock/read-all",
      "description": "",
      "defaultPermissionInToken": false,
      "essentialPermissionInAdminUI": false
    }
  ],
  "rolePermissionMapping": [
    {
      "role": "admin",
      "permissions": [
        "https://jans.io/oauth/config/attributes.readonly",
        "https://jans.io/oauth/config/attributes.write",
        "https://jans.io/oauth/config/attributes.delete",
        "https://jans.io/oauth/config/acrs.readonly",
        "https://jans.io/oauth/config/acrs.write",
        "https://jans.io/oauth/config/acrs.delete",
        "https://jans.io/oauth/config/scopes.readonly",
        "https://jans.io/oauth/config/scopes.write",
        "https://jans.io/oauth/config/scopes.delete",
        "https://jans.io/oauth/config/scripts.readonly",
        "https://jans.io/oauth/config/scripts.write",
        "https://jans.io/oauth/config/scripts.delete",
        "https://jans.io/oauth/config/openid/clients.readonly",
        "https://jans.io/oauth/config/openid/clients.write",
        "https://jans.io/oauth/config/openid/clients.delete",
        "https://jans.io/oauth/config/smtp.readonly",
        "https://jans.io/oauth/config/smtp.write",
        "https://jans.io/oauth/config/smtp.delete",
        "https://jans.io/oauth/config/logging.readonly",
        "https://jans.io/oauth/config/logging.write",
        "https://jans.io/oauth/config/uma/resources.readonly",
        "https://jans.io/oauth/config/uma/resources.write",
        "https://jans.io/oauth/config/uma/resources.delete",
        "https://jans.io/oauth/config/database/ldap.readonly",
        "https://jans.io/oauth/config/database/ldap.write",
        "https://jans.io/oauth/config/database/ldap.delete",
        "https://jans.io/oauth/config/jwks.readonly",
        "https://jans.io/oauth/config/jwks.write",
        "https://jans.io/oauth/config/fido2.readonly",
        "https://jans.io/oauth/config/fido2.write",
        "https://jans.io/oauth/config/message.readonly",
        "https://jans.io/oauth/config/message.write",
        "https://jans.io/oauth/config/cache.readonly",
        "https://jans.io/oauth/config/cache.write",
        "https://jans.io/oauth/config/database/sql.readonly",
        "https://jans.io/oauth/config/database/sql.write",
        "readonly",
        "https://jans.io/oauth/config/stats.readonly",
        "jans_stat",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/role.readonly",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/role.write",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.readonly",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.write",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.readonly",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.write",
        "https://jans.io/oauth/jans-auth-server/config/adminui/license.readonly",
        "https://jans.io/oauth/jans-auth-server/config/adminui/license.write",
        "https://jans.io/scim/bulk",
        "https://jans.io/scim/users.write",
        "https://jans.io/scim/fido.read",
        "https://jans.io/scim/all-resources.search",
        "https://jans.io/scim/fido2.read",
        "https://jans.io/scim/groups.write",
        "https://jans.io/scim/users.read",
        "https://jans.io/scim/groups.read",
        "https://jans.io/scim/fido2.write",
        "https://jans.io/scim/fido.write",
        "https://jans.io/oauth/jans-auth-server/config/properties.write",
        "https://jans.io/auth/ssa.admin",
        "https://jans.io/auth/ssa.portal",
        "https://jans.io/auth/ssa.developer",
        "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
        "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.write",
        "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.delete",
        "https://jans.io/oauth/jans-auth-server/config/adminui/properties.readonly",
        "https://jans.io/oauth/jans-auth-server/config/adminui/properties.write",
        "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write",
        "https://jans.io/oauth/jans-auth-server/session.delete",
        "revoke_session",
        "https://jans.io/oauth/config/data.readonly",
        "https://jans.io/oauth/config/ssa.delete",
        "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
        "https://jans.io/oauth/config/fido2.delete",
        "https://jans.io/oauth/config/jwks.delete",
        "https://jans.io/scim/config.readonly",
        "https://jans.io/scim/config.write",
        "https://jans.io/oauth/config/organization.readonly",
        "https://jans.io/oauth/config/organization.write",
        "https://jans.io/oauth/config/user.readonly",
        "https://jans.io/oauth/config/user.write",
        "https://jans.io/oauth/config/user.delete",
        "https://jans.io/oauth/config/agama.readonly",
        "https://jans.io/oauth/config/agama.write",
        "https://jans.io/oauth/config/agama.delete",
        "https://jans.io/oauth/jans-auth-server/session.readonly",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/role.delete",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/permission.delete",
        "https://jans.io/oauth/jans-auth-server/config/adminui/user/rolePermissionMapping.delete",
        "https://jans.io/oauth/config/plugin.readonly",
        "https://jans.io/oauth/config/properties.readonly",
        "https://jans.io/oauth/config/properties.write",
        "https://jans.io/oauth/client/authorizations.readonly",
        "https://jans.io/oauth/client/authorizations.delete",
        "https://jans.io/oauth/config/jans-link.readonly",
        "https://jans.io/oauth/config/jans-link.write",
        "https://jans.io/oauth/config/saml.readonly",
        "https://jans.io/oauth/config/saml.write",
        "https://jans.io/oauth/config/saml-config.readonly",
        "https://jans.io/oauth/config/saml-config.write",
        "https://jans.io/oauth/config/saml-scope.readonly",
        "https://jans.io/oauth/config/saml-scope.write",
        "https://jans.io/idp/config.readonly",
        "https://jans.io/idp/config.write",
        "https://jans.io/idp/realm.readonly",
        "https://jans.io/idp/realm.write",
        "https://jans.io/idp/saml.readonly",
        "https://jans.io/idp/saml.write",
        "https://jans.io/idp/saml.delete",
        "https://jans.io/oauth/config/app-version.readonly",
        "https://jans.io/oauth/kc-link-config.readonly",
        "https://jans.io/oauth/kc-link-config.write",
        "https://jans.io/oauth/lock-config.readonly",
        "https://jans.io/oauth/lock-config.write",
        "https://jans.io/oauth/config/jans_asset-read",
        "https://jans.io/oauth/config/jans_asset-write",
        "https://jans.io/oauth/config/jans_asset-delete",
        "https://jans.io/oauth/lock/audit.readonly",
        "https://jans.io/oauth/lock/audit.write",
        "https://jans.io/oauth/lock/health.readonly",
        "https://jans.io/oauth/lock/health.write",
        "https://jans.io/oauth/lock/log.readonly",
        "https://jans.io/oauth/lock/log.write",
        "https://jans.io/oauth/lock/telemetry.readonly",
        "https://jans.io/oauth/lock/telemetry.write",
        "https://jans.io/oauth/config/token.readonly",
        "https://jans.io/oauth/config/token.write",
        "https://jans.io/oauth/config/token.delete",
        "https://jans.io/oauth/config/agama-repo.readonly",
        "https://jans.io/oauth/lock/read-all",
        "https://jans.io/oauth/config/database.readonly",
        "https://jans.io/oauth/config/ssa.readonly",
        "https://jans.io/oauth/config/ssa.write"
      ]
    }
  ]
}
```
</details>

2. By default, the Admin UI will use the default configuration mapping for GUI access control and for accessing Config API endpoints.

3. After logging into the Admin UI for the first time after installation, the administrator can navigate to the `Home → Security` menu and configure the `Admin UI Policy Store URL` and `Config API Policy Store URL`. Upon updating, the backend will call an endpoint to add the policy store URLs to the configuration, parse the policy stores, and update the role-to-scopes mapping in the Admin UI configuration.

<img width="1379" height="793" alt="image" src="https://github.com/user-attachments/assets/f1f7a2fa-7d04-4b0e-b8e0-34fcfefd554c" />

4. The Admin UI will parse the policy stores and update the role-to-scopes mapping in its configuration every time the policy store URL is updated.

5. The embedded Cedarling in the Admin UI will use the configured policy store URL for GUI access control. The role-to-scopes mapping in the Admin UI configuration will be used to include only the mapped scopes in the token used for accessing Config API endpoints.