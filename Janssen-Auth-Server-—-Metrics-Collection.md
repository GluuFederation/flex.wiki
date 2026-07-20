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






Claude is AI and can make mistakes. Please double-check responses.


Requested metrics status · MD
# Requested Metrics — Status Against jans-auth-server
 
| # | Metric You Want | Status | Details |
|---|---|---|---|
| 1 | How many users are enrolled in MFA per system? | Not available | The auth server doesn't track this as a metric. MFA enrollment (fingerprint, OTP app, security key, etc.) is stored on each user's record and in the FIDO2 module, not in a counter. To get this number, you'd run a report that counts users with an enrolled MFA method, per system. |
| 2 | How many active users within a population? | Partially available | The server already estimates "active users this month" (a privacy-friendly approximate count, not exact) and makes it available through a statistics endpoint. What's missing is the "population" part — the total number of registered users — so you can't yet get a percentage. You'd need to separately count total users and divide. |
| 3 | How many users authenticate per second? | Available now | The server already measures how fast logins are happening and reports it as an average rate plus 1-minute, 5-minute, and 15-minute trends. This is ready to use — you just need to start collecting and combining it across all servers if you run more than one. |
| 4 | What percentage of authentication failures exist per IDP/flow? | Partially available | The server counts total successful and total failed logins, but as one combined number for the whole system — it doesn't currently separate failures by which identity provider or login method was used. Someone would need to add that breakdown to the code. |
| 5 | How many relying parties / dependent systems per IDP? | Not available | This is really "how many applications are connected to this login provider," which is a configuration count, not something the metrics system tracks. You'd get this by counting registered applications through the admin/configuration tools, grouped by identity provider. |
| 6 | What percentage of account lockouts per 1000 authentication events? | Not available | Checked directly: the server does slow down repeated failed login attempts (a short delay after too many tries), but it never counts or records these events anywhere. Someone would need to add a counter at the exact point this slow-down happens. |
| 7 | What is the average authentication completion time per modal? | Partially available | The server already times how long logins take, but only as one overall number for every login method combined (password, OTP, biometric, etc. all mixed together). To break it down "per modal" (per login method), someone would need to add separate timers for each method. |
| 8 | What is the percentage of access control failures per 1000 requests? | Not available | Checked directly: the endpoint that checks whether a token is valid (used for access control decisions) has no counters at all today — successes and failures aren't recorded anywhere. This would need to be added from scratch. |
| 9 | What is the uptime of key IAM components? | Different tool needed | Uptime isn't something the metrics system measures — it's a job for standard server monitoring tools (like a health-check monitor that pings the server every minute). The server does have a health-check page that such tools can use; it just isn't part of this metrics feature. |
| 10 | How many authorization enforcement requests per system/second? | Not available | Same gap as #8 — the endpoints that make access/authorization decisions don't currently count how many requests they handle per second. This would need new counters added to those endpoints. |
| 11 | What percentage of authorization requests are failures? | Not available | Same as above — no success/failure counts exist yet for authorization decision requests. |
| 12 | What is the role-to-account ratio per system? | Different data source | This is an identity-governance question (how many roles exist compared to how many accounts) rather than something the login/token server tracks. It would come from querying the user/identity directory directly, or from a provisioning tool if one is in use. |
| 13 | What percentage of orphan accounts exist per system? | Different data source | "Orphan accounts" (accounts with no owner or no matching identity) is a directory clean-up question, not something the login server measures. This needs a query against the user directory, not the metrics system. |
| 14 | What percentage of shared accounts exist per system? | Different data source | Same as above — detecting accounts used by more than one person requires inspecting the user directory or usage patterns directly; it isn't tracked as a metric. |
| 15 | What percentage of accounts are dormant per system? | Data already exists — just needs a report | Good news here: the server already records each user's last successful login date (if that setting is turned on). Dormant accounts (e.g., not used in 90+ days) can be found today by simply querying that existing field — no new tracking needs to be built, just a report. |
 