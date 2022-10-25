## Jans Config API scopes

Gluu Admin-UI is a graphical user interface for the administrators to manage configuration and other properties of [Jans Auth Server](https://github.com/JanssenProject/jans-auth-server). This GUI interacts with [Jans Auth Server](https://github.com/JanssenProject/jans-auth-server) via the rest APIs layer called [Jans Config API](https://github.com/JanssenProject/jans-config-api).

![](https://github.com/GluuFederation/gluu-admin-ui/blob/main/docs/Admin-UI.png?raw=true)

Most of the **Jans Config API** endpoints are protected. To access these endpoints there should be an Authorization token with appropriate **scopes** in the request header. Please refer to Jans Config API OpenAPI specs to find the scopes required to access the endpoints (check `security.oauth2` ).

- https://raw.githubusercontent.com/JanssenProject/jans/main/jans-config-api/docs/jans-config-api-swagger-auto.yaml
- https://raw.githubusercontent.com/JanssenProject/jans/main/jans-config-api/plugins/docs/jans-admin-ui-plugin-swagger.yaml
- https://github.com/JanssenProject/jans/blob/main/jans-config-api/plugins/docs/user-mgt-plugin-swagger.yaml

## 

