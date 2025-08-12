## Admin UI Default Cedar Schema

```
namespace Gluu {
entity Resources;
action "Delete" appliesTo {
    principal: [Jans:: User],
    resource: [Resources],
    context: { }
  };
action "Read" appliesTo {
    principal: [Jans:: User],
    resource: [Resources],
    context: { }
  };
action "Write" appliesTo {
    principal: [Jans:: User],
    resource: [Resources],
    context: { }
  };
}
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
entity Role;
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
}
```

## Sample Default Policies for oidc, scopes resources. 

```
permit(
  principal in Jans::Role::"admin", 
  action in [Gluu::Action::"Read", Gluu::Action::"Write", Gluu::Action::"Delete"],
  resource in Gluu::Resources::"oidc"
) ;

permit(
  principal in Jans::Role::"admin", 
  action in [Gluu::Action::"Read", Gluu::Action::"Write", Gluu::Action::"Delete"],
  resource in Gluu::Resources::"scopes"
) ;

permit(
  principal in Jans::Role::"manager", 
  action in [Gluu::Action::"Read", Gluu::Action::"Write"],
  resource in Gluu::Resources::"oidc"
) ;

permit(
  principal in Jans::Role::"manager", 
  action in [Gluu::Action::"Read", Gluu::Action::"Write"],
  resource in Gluu::Resources::"scopes"
) ;

permit(
  principal in Jans::Role::"viewer", 
  action == Gluu::Action::"Read",
  resource in Gluu::Resources::"oidc"
) ;

permit(
  principal in Jans::Role::"viewer", 
  action == Gluu::Action::"Read",
  resource in Gluu::Resources::"scopes"
) ;
```

## Managing Policy-Store for Admin UI

1. During Flex installation, a default policy-store will be saved in Admin UI configuration (in persistence). Admin UI by default will use this policy-store for its access-control. 

<img width="854" height="330" alt="image" src="https://github.com/user-attachments/assets/f743cc14-a839-456b-b7a9-c109ae9a4f1d" />

2. The administrator (with required permissions) is allowed to use any remote policy store for access control in the Admin UI. To do this, the admin can configure the remote policy store URL in the Admin UI.

<img width="979" height="330" alt="image" src="https://github.com/user-attachments/assets/bea4f3fe-7b97-4282-b95c-9252d0fbb601" />

3. **Editing policy-store**: On changing role-to-capabilities mapping from Admin UI, the Admin UI backend will generate a policy-store and save it in persistence. 

<img width="1437" height="755" alt="image" src="https://github.com/user-attachments/assets/d0f620f7-7980-437f-ac94-ff6a71c7e18c" />


3. The user can compare the default policy store in the Admin UI configuration (persistence) with a remote policy store available at a specified URL. The user can also pull the remote policy store into Admin Ui configuration (in persistence).

<img width="1231" height="670" alt="Screenshot 2025-08-04 at 5 42 59 PM" src="https://github.com/user-attachments/assets/36aba9e2-a87b-4113-8aeb-b23041ee62c9" />


4. To edit policies, the user must open the remote policy store URI in Agama Lab. Any modifications made in the policy store will be reflected in the Admin UI's access control.