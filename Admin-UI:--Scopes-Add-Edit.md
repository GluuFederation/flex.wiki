### Overview

Please read the following docs to get more information about different scopes.

- https://gluu.org/docs/gluu-server/4.4/admin-guide/openid-connect/#scopes
- https://gluu.org/docs/gluu-server/4.4/admin-guide/uma/#scopes
- https://github.com/JanssenProject/jans/wiki/CLI_V2

### Spontaneous scope

Spontaneous Scopes are READ ONLY. They should show up in search results; admins can view a spontaneous scope. But admins cannot create a spontaneous scope. Creation only happens when an authorized client presents a spontaneous scope at the token endpoint.

In Admin UI
- Spontaneous Scopes can not be created by admin.
- Admin can only view the created spontaneous scopes.
- To make an OIDC client capable of creating spontaneous scope set `allowSpontaneousScopes` to `true` and add regular expressions matching with scope in the `spontaneousScopes` field in the database.
![image](https://user-images.githubusercontent.com/32794267/194238779-60199e70-20ed-4121-a497-89b56f005040.png)




![image](https://user-images.githubusercontent.com/32794267/194235585-f1d6d981-221c-4783-8f93-6b4a986a715b.png)


