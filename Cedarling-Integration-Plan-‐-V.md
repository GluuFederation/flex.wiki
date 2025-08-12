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