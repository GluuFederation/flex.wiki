## Resource Grouping

The Admin UI will generate a client credentials token containing a role-to-feature mapping. This mapping will be derived from the existing role-to-permission mapping in the Admin UI configuration. The role-to-feature mapping informs developers about which features are accessible to which roles.


|Role|Features|
|----|--------|
|api-admin|oidc_clients, attributes, user_management, scopes, persistence, statistics, logging, configuration|
|api-editor| oidc_clients, attributes, user_management, scopes, persistence, statistics, logging|
|api-manager|oidc_clients, attributes, user_management, scopes, persistence, statistics, logging|
|api-viewer|oidc_clients, user_management, statistics, logging|