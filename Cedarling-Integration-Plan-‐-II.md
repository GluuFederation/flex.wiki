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
