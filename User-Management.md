## Search/View All Users 
- Admin should be able to see all existing users in Auth Server.
- Admin role should have the following Permission (scope) to Search/View user  - https://jans.io/oauth/config/user.readonly
![image](https://user-images.githubusercontent.com/32794267/199405351-7344bc03-c5d5-4fec-81fd-3a8f4e4ab7b0.png)

## Create New User
- Admin should be able to create a new user and assign the attributes to the new User.
- Permission (Scope) required - https://jans.io/oauth/config/user.write
![image](https://user-images.githubusercontent.com/32794267/199409763-b41d8c98-d3c4-4626-a3d3-05a9b1f4b2da.png)

## Change the Password of a User
- Admin should be able to change password of a user
- Permission Required - https://jans.io/oauth/config/user.write
![image](https://user-images.githubusercontent.com/32794267/199410267-b2aed15a-dcf2-4a80-a9d5-2414835e1850.png)
## Modify any user
- Permission Required - https://jans.io/oauth/config/user.write

## Delete any User
- Permission Required - https://jans.io/oauth/config/user.delete

## OpenApi Specs
- https://raw.githubusercontent.com/JanssenProject/jans/main/jans-config-api/plugins/docs/user-mgt-plugin-swagger.yaml
