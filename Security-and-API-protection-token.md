## Roles

A User with a valid `Role` can only access Admin UI. The roles can be created/Modified/deleted from the `Admin Ui Roles` screen. A Role whose `Deletable` attribute is set to `No` cannot be deleted by admin.

![image](https://user-images.githubusercontent.com/32794267/197778910-15a66869-2e25-4890-9b54-6169f0d35849.png)

## Permissions (Scopes)

Most of the **Jans Config API** endpoints are protected. To access these endpoints there should be an Authorization token with appropriate **scopes** in the request header. The config-api permissions (required for Admin UI) can be added to the Admin UI configuration using the Permission screen.

![image](https://user-images.githubusercontent.com/32794267/197784708-d84578cf-314a-4806-afef-3cb93f0e608c.png)

## Role - Permissions Mapping

The Permissions can be mapped to Admin UI Roles using Role/Permissions mapping screen.

![image](https://user-images.githubusercontent.com/32794267/197785455-cc6e9cae-8d87-425a-8cc7-01e06e7ae855.png)

## Backend 

The added Roles, Permissions and mappings (using Admin UI screens) are stored in `admin-ui` configuration in the database. Please check [link](https://github.com/GluuFederation/flex/wiki/Gluu-Cloud-Admin-UI:-Application-Architecture#accessing-gluu-admin-ui) to understand how roles/permissions added in token to access config-api endpoints.

![image](https://user-images.githubusercontent.com/32794267/197786684-93dd429c-3007-436f-bf73-c6c3d4139c73.png)

