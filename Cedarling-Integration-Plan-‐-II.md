## Managing Policy-Store for Admin UI

1. During Flex installation, a default policy-store will be saved in Admin UI configuration (in persistence). Admin UI by default will use this policy-store for its access-control. 

<img width="854" height="330" alt="image" src="https://github.com/user-attachments/assets/f743cc14-a839-456b-b7a9-c109ae9a4f1d" />

2. The administrator (with required permissions) is allowed to use any remote policy store for access control in the Admin UI. To do this, the admin can configure the remote policy store URL in the Admin UI.

<img width="979" height="330" alt="Screenshot 2025-08-04 at 5 26 14 PM" src="https://github.com/user-attachments/assets/c18c381f-09f0-4664-974f-91bdaf54e946" />


3. The user can compare the default policy store in the Admin UI configuration (persistence) with a remote policy store available at a specified URL. The user can also pull the remote policy store into Admin Ui configuration (in persistence).

<img width="1231" height="670" alt="Screenshot 2025-08-04 at 5 42 59 PM" src="https://github.com/user-attachments/assets/36aba9e2-a87b-4113-8aeb-b23041ee62c9" />

4. Admin UI will allow the administrator (with required permissions) to edit and save policy store in persistence.

4. **Editing Remote Policy-Store:** To edit policies, the user must open the remote policy store URI in Agama Lab. Any modifications made in the policy store will be reflected in the Admin UI's access control.


## Other changes in Admin UI

The existing role-to-capabilities mapping will only provide users with access to the config-api endpoints. The UI access control in the Admin UI will be managed by Cedarling policies.

<img width="495" height="152" alt="Screenshot 2025-08-04 at 6 26 35 PM" src="https://github.com/user-attachments/assets/6be7c2de-9277-4313-a09c-49eb07db8e6b" />

## Default cedar schema

```
namespace Jans {
	type Context = {
		"current_time"?: Long,
		"device_health"?: Set<String>,
		"fraud_indicators"?: Set<String>,
		"geolocation"?: Set<String>,
		"network"?: String,
		"network_type"?: String,
		"operating_system"?: String,
		"user_agent"?: String
	};

	type Url = {
		"host": String,
		"path": String,
		"protocol": String
	};

	type email_address = {
		"domain": String,
		"uid": String
	};

	entity Access_token = {
		"aud": String,
		"exp": Long,
		"iat": Long,
		"iss": TrustedIssuer,
		"jti"?: String,
		"nbf"?: Long,
		"scope"?: Set<String>
	};
	entity AdminUIFeatures in [RoleBasedFeatures];
	entity Role;
	entity RoleBasedFeatures;
	entity TrustedIssuer = { "issuer_entity_id": Url };
	entity User in [Role] = {
		"email" ?: email_address,
			"id_token" ?: id_token,
			"phone_number" ?: String,
			"sub": String,
				"userinfo_token" ?: Userinfo_token,
				"username" ?: String
	};
	entity Userinfo_token = {
		"aud": String,
		"birthdate"?: String,
		"email"?: email_address,
		"exp"?: Long,
		"iat"?: Long,
		"iss": TrustedIssuer,
		"jansAdminUIRole": Set<String>,
		"jti"?: String,
		"name"?: String,
		"phone_number"?: String,
		"sub": String
	};
	entity Workload = {
		"access_token"?: Access_token,
		"client_id": String,
		"iss": TrustedIssuer,
		"name"?: String,
		"rp_id"?: String,
		"spiffe_id"?: String
	};
	entity id_token = {
		"acr"?: String,
		"amr"?: Set<String>,
		"aud": String,
		"azp"?: String,
		"birthdate"?: String,
		"email"?: email_address,
		"exp": Long,
		"iat": Long,
		"iss": TrustedIssuer,
		"jti"?: String,
		"name"?: String,
		"phone_number"?: String,
		"role"?: Set<String>,
		"sub": String
	};
	action "AdminActions" appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "AttributesDeleteAction" in [Jans::Action::"AdminActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "AttributesEditAction" in [Jans::Action::"AdminActions", Jans::Action::"EditorActions", Jans::Action::"ManagerActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "AttributesViewAction" in [Jans::Action::"AdminActions", Jans::Action::"EditorActions", Jans::Action::"ManagerActions", Jans::Action::"ViewerActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "EditorActions" appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "ManagerActions" appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "OIDCClientsDeleteAction" in [Jans::Action::"AdminActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "OIDCClientsEditAction" in [Jans::Action::"AdminActions", Jans::Action::"EditorActions", Jans::Action::"ManagerActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "OIDCClientsViewAction" in [Jans::Action::"AdminActions", Jans::Action::"EditorActions", Jans::Action::"ManagerActions", Jans::Action::"ViewerActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "ScopesDeleteAction" in [Jans::Action::"AdminActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "ScopesEditAction" in [Jans::Action::"AdminActions", Jans::Action::"EditorActions", Jans::Action::"ManagerActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "ScopesViewAction" in [Jans::Action::"AdminActions", Jans::Action::"EditorActions", Jans::Action::"ManagerActions", Jans::Action::"ViewerActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "UsersDeleteAction" in [Jans::Action::"AdminActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "UsersEditAction" in [Jans::Action::"AdminActions", Jans::Action::"EditorActions", Jans::Action::"ManagerActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "UsersViewAction" in [Jans::Action::"AdminActions", Jans::Action::"EditorActions", Jans::Action::"ManagerActions", Jans::Action::"ViewerActions"] appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
	action "ViewerActions" appliesTo {
		principal: [User],
		resource: [RoleBasedFeatures, AdminUIFeatures],
		context: { }
	};
}

```

### Default Policies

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

### Default Policy-Store

```
```