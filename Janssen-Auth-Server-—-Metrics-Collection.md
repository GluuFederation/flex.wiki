## Metrics Already Present

**Activity metrics** — counters and timing statistics recorded while the server handles requests, written periodically to the database under the `ou=metric` branch. These power monitoring of authentication and token activity.

| Metric | Type | What it tells you |
|---|---|---|
| `user_authentication_success` | Counter | Successful user authentications |
| `user_authentication_failure` | Counter | Failed user authentications |
| `user_authentication_rate` | Timer | Authentication throughput and latency (min/max/mean, percentiles, 1m/5m/15m rates) |
| `dynamic_client_registration_rate` | Timer | Dynamic client registration rate |
| `tkn_authorization_code_count` | Counter | Authorization codes issued |
| `tkn_access_token_count` | Counter | Access tokens issued |
| `tkn_id_token_count` | Counter | ID tokens issued |
| `tkn_refresh_token_count` | Counter | Refresh tokens issued |
| `tkn_long_lived_access_token_count` | Counter | Long-lived access tokens issued |
| `tkn_logout_status_jwt_count` | Counter | Logout status JWTs issued |
 
**Usage statistics (Stat service)** — monthly active users (MAU, estimated with a HyperLogLog sketch, so individual user identities are never stored) and token issuance counts broken down by grant type. Stored monthly per server node under `ou=stat` and served by the statistics endpoint.

## Possible graphs

### Auth success vs failure over time

- **metricType** : user_authentication_success, user_authentication_failure

<img width="477" height="250" alt="image" src="https://github.com/user-attachments/assets/ce7662c9-ddb1-47e7-a647-b207593d1f08" />

### Authentication success rate


