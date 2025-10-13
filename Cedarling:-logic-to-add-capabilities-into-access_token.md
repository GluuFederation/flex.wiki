We will maintain following resource:scopes mapping in `adminui_resource_scopes_mapping` table in database.

#### adminui_resource_scopes_mapping

| resource| access_type| scope|
|--------|------------|-----------|
|user_claims|READ|https://jans.io/oauth/config/attributes.readonly|
|user_claims|WRITE|https://jans.io/oauth/config/attributes.write|
|user_claims|DELETE|https://jans.io/oauth/config/attributes.delete|
|scopes|READ|https://jans.io/oauth/config/scopes.readonly|
|scopes|WRITE|https://jans.io/oauth/config/scopes.write|
|scopes|DELETE|https://jans.io/oauth/config/scopes.delete|
|scripts|READ|https://jans.io/oauth/config/scripts.readonly|
|scripts|WRITE|https://jans.io/oauth/config/scripts.write|
|scripts|DELETE|https://jans.io/oauth/config/scripts.delete|
|smtp|READ|https://jans.io/oauth/config/smtp.readonly|
|smtp|WRITE|https://jans.io/oauth/config/smtp.write|
|clients|READ|https://jans.io/oauth/config/openid/clients.readonly|
|clients|WRITE|https://jans.io/oauth/config/openid/clients.write|
|clients|DELETE|https://jans.io/oauth/config/openid/clients.delete|
|dashboard|READ|https://jans.io/oauth/config/openid/dashboard.readonly|
|dashboard|WRITE|https://jans.io/oauth/config/openid/dashboard.write|
|dashboard|DELETE|https://jans.io/oauth/config/openid/dashboard.delete|


Now, suppose we have following below policies in policy-store, we will write logic in Update_token script of admin-ui : 

1. Get all the policies by role (e.g. `auditor`) 
2. Get the actions and resources other those policies. Here in the below example the actions of first policy are READ, WRITE, DELETE and resource is `dashboard`. 
3. The update_token script will refer `adminui_resource_scopes_mapping` table and pull the scopes matching with READ, WRITE, DELETE actions and `dashboard` resource and add those in access_token.
4. In this way the script will add all the scopes into the access_token, matching with actions and resource of each and every policy in policy-store.

<details>

 <summary>Policies</summary>

```
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read", Gluu::Action::"Write", Gluu::Action::"Delete"],
  resource is Gluu::Flex::AdminUI::dashboard
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read", Gluu::Action::"Write", Gluu::Action::"Delete"],
  resource is Gluu::Flex::AdminUI::health
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::license
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::mau
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::settings
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::webhooks
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::assets
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::auditlogs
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
capabilities TEXT[] NOT NULL
);

-- Create an index on resource and access_type for faster lookups
CREATE INDEX idx_adminui_resource_access_type
ON adminui_resource_scopes_mapping (resource, access_type);

-- Insert the records
INSERT INTO adminui_resource_scopes_mapping (resource, access_type, capability) VALUES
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
('audit_logs', 'READ', ARRAY[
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
('authentication_server_configuration', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/config/acrs.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authentication_server_configuration', 'WRITE', ARRAY[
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
('config_api_configuration', 'READ', ARRAY[
'https://jans.io/oauth/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('config_api_configuration', 'WRITE', ARRAY[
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