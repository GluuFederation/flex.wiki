## Resource Grouping - steps

The Admin UI will generate a client credentials token containing a role-to-feature mapping. This mapping will be derived from the existing role-to-permission mapping in the Admin UI configuration. The role-to-feature mapping informs developers about which features are accessible to which roles.

**Sample role-to-feature mapping (for explanation)**

|Role|Features|
|----|--------|
|api-admin|oidc_clients, attributes, user_management, scopes, persistence, configuration|
|api-editor| oidc_clients, attributes, user_management, scopes|
|api-viewer|oidc_clients, attributes|


Following Resource entities will be present in cedar schema:

```
entity AUIFeatures in [RoleBasedFeatures]{  
};  

entity RoleBasedFeatures {
};
```

So the role-to-feature mapping from token will instantiate entities as below:

Note: role-names from mapping will be converted to `RoleBasedFeatures` ids and features will be converted to AUIFeatures ids.

```
[
   
    {
        "uid": { "type": "AUIFeatures", "id": "oidc_clients"},
        "attrs": {},
        "parents": [{ "type": “RoleBasedFeatures”, "id": “admin_features” },
        { "type": "RoleBasedFeatures", "id": “editor_features” },
        { "type": "RoleBasedFeatures", "id": “viewer_features” }]
    },
    {
        "uid": { "type": "AUIFeatures", "id": "attributes"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" },
        { "type": "RoleBasedFeatures", "id": "viewer_features" }]
    },
    {
        "uid": { "type": "AUIFeatures", "id": "user_management"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" }]
    },
    {
        "uid": { "type": "AUIFeatures", "id": "scopes"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" }]
    },
    {
        "uid": { "type": "AUIFeatures", "id": "persistence"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" }]
    },
     {
        "uid": { "type": "AUIFeatures", "id": "configuration"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" }]
    },

]
```

Now let's see the authz request and their response for following policies:

```
permit (
  principal in Role::"api-admin",
  action == Action::"AdminActions",
  resource in RoleBasedFeatures::"admin_features"
);

permit (
  principal in Role::"api-editor",
  action == Action::"EditorActions",
  resource in RoleBasedFeatures::"editor_features"
);

permit (
  principal in Role::"api-viewer",
  action == Action::"ViewerActions",
  resource in RoleBasedFeatures::"viewer_features"
);

```

Sample authz Requests: 

```
For Role: api-admin

Action: Action::"AdminActions"

Resource:
{
    "entity_type": "AUIFeatures",
    "id": "oidc_clients"
}

Decision: true
Resason: as RoleBasedFeatures::"admin_features" is parent of AUIFeatures::"oidc_clients"

========================================================================================

For Role: api-editor

Action: Action::"EditorActions"

Resource:
{
    "entity_type": "AUIFeatures",
    "id": "user_management"
}

Decision: true
Resason: as RoleBasedFeatures::"editor_features" is parent of AUIFeatures::"user_management"

========================================================================================

For Role: api-viewer

Action: Action::"ViewerActions"

Resource:
{
    "entity_type": "AUIFeatures",
    "id": "user_management"
}

Decision: false
Resason: as RoleBasedFeatures::"viewer_features" is not parent of AUIFeatures::"user_management"

========================================================================================
For Role: api-editor

Action: Action::"EditorActions"

Resource:
{
    "entity_type": "AUIFeatures",
    "id": "persistence"
}

Decision: false
Resason: as RoleBasedFeatures::"editor_features" is not parent of AUIFeatures::"persistence"
```


