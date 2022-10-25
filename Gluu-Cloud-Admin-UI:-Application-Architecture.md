## Overview
Gluu Admin-UI is a graphical user interface for the administrators to manage configuration and other properties of [Jans Auth Server](https://github.com/JanssenProject/jans/tree/main/jans-auth-server). This GUI interacts with [Jans Auth Server](https://github.com/JanssenProject/jans/tree/main/jans-auth-server) via the rest APIs layer called [Jans Config Api](https://github.com/JanssenProject/jans/tree/main/jans-config-api). It follows a flexible plugin architecture in which the new features can be added to Admin-UI using extensions called plugins without altering the application itself. 

![](https://github.com/GluuFederation/gluu-admin-ui/blob/main/docs/Admin-UI.png?raw=true)


Admin UI comprises the following components:

1. [Gluu Admin-UI Frontend](https://github.com/GluuFederation/gluu-admin-ui)
1. [Jans Config Api](https://github.com/JanssenProject/jans/tree/main/jans-config-api)
1. [Jans Authorization Server](https://github.com/JanssenProject/jans/tree/main/jans-auth-server)



### Gluu Admin-UI
This is a user-facing GUI developed using React and Redux. 

### Jans Config Api
`Jans Config Api` enables access and updates to the configuration properties of `Jans Authorization Server`. This is a java based rest API using JAX-RS and [WELD](https://docs.jboss.org/weld/reference/latest/en-US/html_single/). 

[Swagger Specification](https://gluu.org/swagger-ui/?url=https://github.com/JanssenProject/jans/blob/main/jans-config-api/docs/jans-config-api-swagger-auto.yaml#/)

[Swagger Source](https://github.com/JanssenProject/jans/blob/main/jans-config-api/docs/jans-config-api-swagger-auto.yaml)


### Jans Authorization Server
`Jans Authorization Server` is an open-source OpenID Connect Provider (OP) and UMA Authorization Server (AS). The project also includes OpenID Connect Client code which can be used by websites to validate tokens. The server currently implements all required aspects of the OpenID Connect stack, including an OAuth 2.0 authorization server, Simple Web Discovery, Dynamic Client Registration, JSON Web Tokens, JSON Web Keys, and User Info Endpoint.

[Swagger Specification](https://gluu.org/swagger-ui/?url=https://raw.githubusercontent.com/GluuFederation/oxAuth/master/docs/oxAuthSwagger.yaml#/)

[Swagger Source](https://raw.githubusercontent.com/GluuFederation/oxAuth/master/docs/oxAuthSwagger.yaml)

## Accessing Gluu Admin UI

1. When trying to access `Gluu Admin UI` (frontend) on a web browser, it will follow Authorization code flow and will redirect to the authorization Server (`jans-auth-server-1`) login page for user authentication. 
2. The authorization server (`jans-auth-server-1`) authenticates the End-User and obtains End-User Consent/Authorization.
3. If the authentication is successful then the authorization code and state will be sent from the `jans-auth-server-1` to the frontend. The state is verified at the `frontend`.
4. The `frontend` requests for user-info jwt (`UJWT`) response using the authorization code to Admin UI Backend (`backend`). Please note that `Admin UI Backend` is a **plugin** of **jans-config-api**.
5. Using authorization code the backend first fetches access_token (`AT1`) from the token endpoint of the authorization server. Then it fetches `UJWT` (from authorization server ) using `AT1` and forwards it to the frontend.
6. The frontend stores `UJWT` / Claims from `UJWT` in the redux store.

![](https://github.com/duttarnab/test/blob/master/admin-ui1.png?raw=true)

## Generating `api-protection` token (AT2) and enabling/disabling features at frontend

7. The `UJWT` contains User `Role` (`jansAdminUIRole`) and other claims.
8. To generate an api-protection token (`AT2`) `frontend` requests Token-server (`jans-auth-server-2`) via. `backend`.
9. At `jans-auth-server-2` an introspection script is enabled which validates `UJWT` and also contains [role-scope](https://github.com/GluuFederation/gluu-admin-ui/wiki/ConfigApiRoleMapping) mapping.
10. The [introspection script](https://raw.githubusercontent.com/JanssenProject/jans/main/docs/script-catalog/introspection/introspection-role-based-scope/introspection_role_based_scope.py) will validate `UJWT` and include the scopes in `AT2` as per the role of the user.
11. This `AT2`/Scopes is sent back to `frontend` via `backend`.
12. The features at `frontend` are enabled/disabled as per scopes from AT2.

![](https://github.com/duttarnab/test/blob/master/admin-ui2.png?raw=true)

## Accessing Janssen Config Api endpoints

13. To access `config-api` endpoints `frontend` first request for `AT2` from `jans-auth-server-2` via. `backend`.
14. Then `frontend` sends the request to the `config-api` endpoint using `AT2` at authorization header and other request parameters.
15. At `config-api` AT2 is validated and scopes are verified (checked if required scope for the endpoint is present).
16. If the above step is successful the result is fetched from `jans-auth-server-1` and forward to `frontend.`
 
![](https://github.com/duttarnab/test/blob/master/admin-ui3.png?raw=true)

## Complete sequence diagram 
([Source](https://raw.githubusercontent.com/duttarnab/test/master/seq_dia_source.txt))

![](https://github.com/duttarnab/test/blob/master/admin-ui5.png?raw=true)

**References**:
1. [Introspection script](https://raw.githubusercontent.com/JanssenProject/jans/main/docs/script-catalog/introspection/introspection-role-based-scope/introspection_role_based_scope.py)
2. [Role-Scope mapping](https://github.com/GluuFederation/gluu-admin-ui/wiki/Jans-Config-Api-Role-Mapping)