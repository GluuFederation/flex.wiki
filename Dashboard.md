# Dashboard

After successful authentication, the administrator is taken to the Dashboard.

![image](https://github.com/GluuFederation/flex/assets/32794267/76926665-84a2-4182-a021-46e5ed6ff65f)

## Dashboard fields descriptions

- **OIDC Clients Count:** The count of clients OIDC clients created on auth server.
- **Active Users Count:** The count of users on auth server with `active` status.
- **Token Issued Count:** This figure is the sum of access-tokens with grant-type `client credentials` and `authorization code` and id-token.
- **OAuth server status:** This field shows the health status of the auth server. For e.g. `Running` or `Down`.
- **Database status:** This field shows the health status of the persistence (e.g. LDAP, MySQL, Google spanner etc).

#### License Details

- **Product Name:** The name of the product created on [LicenseSpring](https://licensespring.com/) platform. The license issued for Admin UI activation is created under this product. Check LicenseSpring [docs](https://docs.licensespring.com/docs/getting-started#configureyourproductwithinthelicensespringplatform) for more details.
- **License Type:** The type of license issued. For e.g. Perpetual, Time Limited, Subscription and Consumption.
- **Customer Email:** To issue a license, we need to enter customer details like first name, last name, company, email and phone number in the LicenseSpring platform. This field displays the email of the customer of the license.
- **Company Name:** The company name of license.
- **License Status:** This status of the license (e.g. active or inactive). 

