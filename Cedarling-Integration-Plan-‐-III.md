## Managing Policy-Store for Admin UI

1. During Flex installation, a default policy-store will be saved in Admin UI configuration (in persistence). Admin UI by default will use this policy-store for its access-control. 

<img width="854" height="330" alt="image" src="https://github.com/user-attachments/assets/f743cc14-a839-456b-b7a9-c109ae9a4f1d" />

2. The administrator (with required permissions) is allowed to use any remote policy store for access control in the Admin UI. To do this, the admin can configure the remote policy store URL in the Admin UI.

<img width="979" height="330" alt="image" src="https://github.com/user-attachments/assets/bea4f3fe-7b97-4282-b95c-9252d0fbb601" />

3. The user can compare the default policy store in the Admin UI configuration (persistence) with a remote policy store available at a specified URL. The user can also pull the remote policy store into Admin Ui configuration (in persistence).

<img width="1231" height="670" alt="Screenshot 2025-08-04 at 5 42 59 PM" src="https://github.com/user-attachments/assets/36aba9e2-a87b-4113-8aeb-b23041ee62c9" />


4. TTo edit policies, the user must open the remote policy store URI in Agama Lab. Any modifications made in the policy store will be reflected in the Admin UI's access control.

## Resource Grouping - steps

The Admin UI will request a client credentials token which contains the role-to-feature mapping. This mapping will be derived from the existing role-to-permission mapping in the Admin UI configuration. The role-to-feature mapping informs developers about which features are accessible to which roles.

**Sample role-to-feature mapping (for explanation)**

|Role|Features|
|----|--------|
|api-admin|oidc_clients, attributes, user_management, scopes, persistence, configuration|
|api-editor| oidc_clients, attributes, user_management, scopes|
|api-viewer|oidc_clients, attributes|


Following Resource entities will be present in cedar schema:

```
entity AdminUIFeatures in [RoleBasedFeatures]{  
};  

entity RoleBasedFeatures {
};
```

So the role-to-feature mapping from token will instantiate entities as below:

Note: role-names from mapping will be converted to `RoleBasedFeatures` ids and features will be converted to AdminUIFeatures ids.

```
[
   
    {
        "uid": { "type": "AdminUIFeatures", "id": "oidc_clients"},
        "attrs": {},
        "parents": [{ "type": “RoleBasedFeatures”, "id": “admin_features” },
        { "type": "RoleBasedFeatures", "id": “editor_features” },
        { "type": "RoleBasedFeatures", "id": “viewer_features” }]
    },
    {
        "uid": { "type": "AdminUIFeatures", "id": "attributes"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" },
        { "type": "RoleBasedFeatures", "id": "viewer_features" }]
    },
    {
        "uid": { "type": "AdminUIFeatures", "id": "user_management"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" }]
    },
    {
        "uid": { "type": "AdminUIFeatures", "id": "scopes"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" }]
    },
    {
        "uid": { "type": "AdminUIFeatures", "id": "persistence"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" }]
    },
     {
        "uid": { "type": "AdminUIFeatures", "id": "configuration"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" }]
    },

]
```

Now let's see the authz request and their response for following policies:

```
permit (
  principal in Role::"api-admin",
  action in Action::"AdminActions",
  resource in RoleBasedFeatures::"admin_features"
);

permit (
  principal in Role::"api-editor",
  action in Action::"EditorActions",
  resource in RoleBasedFeatures::"editor_features"
);

permit (
  principal in Role::"api-viewer",
  action in Action::"ViewerActions",
  resource in RoleBasedFeatures::"viewer_features"
);

```

Sample authz Requests: 

```
For Role: api-admin

Action: Action::"AdminActions"

Resource:
{
    "entity_type": "AdminUIFeatures",
    "id": "oidc_clients"
}

Decision: true
Resason: as RoleBasedFeatures::"admin_features" is parent of AdminUIFeatures::"oidc_clients"

========================================================================================

For Role: api-editor

Action: Action::"EditorActions"

Resource:
{
    "entity_type": "AdminUIFeatures",
    "id": "user_management"
}

Decision: true
Resason: as RoleBasedFeatures::"editor_features" is parent of AdminUIFeatures::"user_management"

========================================================================================

For Role: api-viewer

Action: Action::"ViewerActions"

Resource:
{
    "entity_type": "AdminUIFeatures",
    "id": "user_management"
}

Decision: false
Resason: as RoleBasedFeatures::"viewer_features" is not parent of AdminUIFeatures::"user_management"

========================================================================================
For Role: api-editor

Action: Action::"EditorActions"

Resource:
{
    "entity_type": "AdminUIFeatures",
    "id": "persistence"
}

Decision: false
Resason: as RoleBasedFeatures::"editor_features" is not parent of AdminUIFeatures::"persistence"
```

## Action Grouping

```
    action oidc_client_view;
    action oidc_client_write;
    action oidc_client_delete;

    action attributes_view;
    action attributes_write;
    action attributes_delete;

    action user_management_view;
    action user_management_write;
    action user_management_delete;

    action scopes_view;
    action scopes_write;
    action scopes_delete;

// --- Action Groups ---
    action AdminActions in [
        oidc_client_delete,
        oidc_client_write,
        oidc_client_delete,
        attributes_view,
        attributes_write,
        attributes_delete,
        user_management_view,
        user_management_write,
        user_management_delete,
        scopes_view,
        scopes_write,
        scopes_delete
    ];

    action EditorActions in [
        oidc_client_delete,
        oidc_client_write,
        attributes_view,
        attributes_write,
        user_management_view,
        user_management_write,
        scopes_view,
        scopes_write
    ];

    action ViewerActions in [
        oidc_client_delete,
        attributes_view
    ];

    action read_all_features in [
        oidc_client_view,
        attributes_view,
        user_management_view,
        scopes_view
    ];

    action write_all_features in [
        oidc_client_write,
        attributes_write,
        user_management_write,
        scopes_write
    ];
    
    action delete_all_features in [
        oidc_client_delete,
        attributes_delete,
        user_management_delete,
        scopes_delete
    ];

```

## Testing

**We need to create below files:**

### policies.cedarschema

```
entity Role;
entity User in [Role] {
    sub: String,
    username: String
};

entity AdminUIFeatures in [RoleBasedFeatures]{  
};  

entity RoleBasedFeatures {
};

action AdminActions appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action EditorActions appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action ViewerActions appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action oidc_client_view in [AdminActions, EditorActions, ViewerActions] appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action oidc_client_write in [AdminActions, EditorActions] appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action oidc_client_delete in [AdminActions] appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action attributes_view in [AdminActions, EditorActions, ViewerActions] appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action attributes_write in [AdminActions, EditorActions] appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action attributes_delete in [AdminActions]  appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action user_management_view in [AdminActions, EditorActions, ViewerActions] appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action user_management_write in [AdminActions, EditorActions] appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
action user_management_delete in [AdminActions] appliesTo {
    principal: [User, Role],
    resource: [AdminUIFeatures, RoleBasedFeatures]
};
     
```

### policies.cedar

```
permit (
  principal in Role::"api-admin",
  action in Action::"AdminActions",
  resource in RoleBasedFeatures::"admin_features"
);

permit (
  principal in Role::"api-editor",
  action in Action::"EditorActions",
  resource in RoleBasedFeatures::"editor_features"
);

permit (
  principal in Role::"api-viewer",
  action in Action::"ViewerActions",
  resource in RoleBasedFeatures::"viewer_features"
);
```

### entities.json

```
[

    {
        "uid": { "type": "User", "id": "John" },
        "attrs": {
            "username": "John",
            "sub": "dsghsaAJ232345943572348643hadhasdklsa"
        },
        "parents": [{"type": "Role" ,"id": "api-viewer"}]
    },   
    {
        "uid": { "type": "AdminUIFeatures", "id": "oidc_clients"},
        "attrs": {},"parents": [{"type": "RoleBasedFeatures", "id": "admin_features" },{"type": "RoleBasedFeatures", "id": "editor_features"},{"type": "RoleBasedFeatures", "id": "viewer_features"}]
    },
    {
        "uid": { "type": "AdminUIFeatures", "id": "attributes"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" },
        { "type": "RoleBasedFeatures", "id": "viewer_features" }]
    },
    {
        "uid": { "type": "AdminUIFeatures", "id": "user_management"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" }]
    },
    {
        "uid": { "type": "AdminUIFeatures", "id": "scopes"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" },
        { "type": "RoleBasedFeatures", "id": "editor_features" }]
    },
    {
        "uid": { "type": "AdminUIFeatures", "id": "persistence"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" }]
    },
     {
        "uid": { "type": "AdminUIFeatures", "id": "configuration"},
        "attrs": {},
        "parents": [{ "type": "RoleBasedFeatures", "id": "admin_features" }]
    }

]


```

#### test_allow.json

```
{
    "principal":"Role::\"api-viewer\"",
    "action":"Action::\"ViewerActions\"",
    "resource":"AdminUIFeatures::\"oidc_clients\"",
    "context":{ }
}
```

#### test_allow_1.json

```
{
    "principal":"Role::\"api-viewer\"",
    "action":"Action::\"oidc_client_view\"",
    "resource":"AdminUIFeatures::\"oidc_clients\"",
    "context":{ }
}
```

#### test_deny.json

```
{
    "principal":"Role::\"api-viewer\"",
    "action":"Action::\"ViewerActions\"",
    "resource":"AdminUIFeatures::\"persistence\"",
    "context":{ }
}
```

#### test_deny_1.json

```
{
    "principal":"Role::\"api-viewer\"",
    "action":"Action::\"oidc_client_write\"",
    "resource":"AdminUIFeatures::\"oidc_clients\"",
    "context":{ }
}
```

**Execute below command to test authz inputs :**

- cedar authorize --policies policies.cedar -k linked --schema policies.cedarschema --schema-format cedar --entities entities.json --request-json test_allow.json

- cedar authorize --policies policies.cedar -k linked --schema policies.cedarschema --schema-format cedar --entities entities.json --request-json test_deny.json