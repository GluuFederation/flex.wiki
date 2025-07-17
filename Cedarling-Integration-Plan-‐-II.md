# Storing Cedarling Policy store in Admin UI Configuration (in persistence)

1. During Admin UI installation, the installer will store a policy-store.json file containing policies based on the default role-capabilities mapping in the Admin UI configuration (persisted storage).

2. The Admin UI retrieves the policy store from the Config API, which reads the policy-store.json from the Admin UI configuration (persisted storage).

3. When the role-capabilities mapping is modified in the Admin UI, it invokes an API to update the policy store in the Admin UI configuration (persisted storage).

<img width="1075" height="918" alt="image" src="https://github.com/user-attachments/assets/67c52386-e78a-4cda-828a-fbabfd41b50c" />
