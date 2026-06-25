## 1. Auth Failure Spike Timeline

Line chart showing hourly authenticationFailures against a **rolling 7-day baseline**. Significant spikes may indicate brute-force attacks or credential-stuffing campaigns.

|API|Fields|
|---|------|
|GET /metrics/aggregations/HOURLY| authenticationFailures, authenticationAttempts, startTime / period|

<img width="741" height="299" alt="image" src="https://github.com/user-attachments/assets/607ec3af-6155-4ef8-826e-afddfe44e71d" />

**What is Rolling 7-day baseline?**: The typical number of authentication failures for that same hour, calculated using data from the preceding 7 days. For example, if you are looking at 10:00–11:00 AM today, the baseline could be:

|Day | Authentication Failures (10–11 AM)|
|-- | --|
|7 days ago | 12|
|6 days ago | 15|
|5 days ago | 11|
|4 days ago | 14|
|3 days ago | 13|
|2 days ago | 12|
|1 day ago | 16|

Rolling 7-day baseline = (12 + 15 + 11 + 14 + 13 + 12 + 16) / 7 = 13.3 failures/hour

If today's value is 65 failures during the same hour, the line chart would show a large spike above the baseline, suggesting unusual activity that could warrant investigation.

## 2. Failure burst by IP address

Bar chart of the top IP addresses ranked by authentication failure count within a sliding time window. A sharp concentration of failures from a single IP may indicate a bot-driven brute-force attack, while elevated failures distributed across many IPs may suggest a password-spraying or credential-stuffing campaign.

|API|Fields|
|---|------|
|GET /metrics/entries <br> GET /metrics/entries/operation/AUTHENTICATION|ipAddress , status = FAILURE, timestamp|

<img width="741" height="299" alt="image" src="https://github.com/user-attachments/assets/74b953c2-5d69-42fb-a290-d796c2fdd477" />

**What is Password Spraying?**

Instead of trying many passwords against one account (which would quickly trigger account lockouts), an attacker tries a small number of common passwords across many accounts.


|Username | Password Tried|
|-- | --|
|alice@example.com | Welcome123|
|bob@example.com | Welcome123|
|charlie@example.com | Welcome123|
|david@example.com | Welcome123|


|Username | Password Tried|
|-- | --|
|alice@example.com | Spring2026!|
|bob@example.com | Spring2026!|
|charlie@example.com | Spring2026!|
|david@example.com | Spring2026!|

**What is Credential Stuffing?**

An attacker uses real username/password pairs stolen from previous data breaches and tries them on another service.

|Username | Password|
|-- | --|
|alice@example.com | MyOldPassword1|
|bob@example.com | Secret123!|
|charlie@example.com | Password2024!|

The attacker obtained these credentials from a breached website and is betting that users reused the same password elsewhere.

**How They Look in Logs**

- Brute Force: One IP attacking one account:

```
192.0.2.10 -> admin -> FAIL
192.0.2.10 -> admin -> FAIL
192.0.2.10 -> admin -> FAIL
```

- Password Spraying: One password against many users:

```
192.0.2.10 -> alice -> FAIL
192.0.2.10 -> bob -> FAIL
192.0.2.10 -> charlie -> FAIL
192.0.2.10 -> david -> FAIL
```

- Credential Stuffing: Many username/password combinations:

```
192.0.2.10 -> alice -> FAIL
198.51.100.12 -> bob -> SUCCESS
203.0.113.7 -> charlie -> FAIL
198.51.100.15 -> david -> SUCCESS
```

**Why Your IP Failure Chart Helps**

A chart of top IPs by failure count can reveal:

1. One IP dominating failures → likely brute-force bot.
2. Many IPs with similar failure counts → possible distributed password-spraying or credential-stuffing attack.
3. Sudden increase in total failures compared to the baseline → suspicious authentication activity worth investigating.

## 3. Drop-off vs completion rate

Stacked area chart showing the proportion of authentication attempts that result in success, failure, or drop-off over time. An elevated drop-off rate—where authentication is initiated but never completed—may indicate automated bots probing endpoints, testing usernames, or validating workflows without attempting a full login.

|API|Fields|
|---|------|
|GET /jans-fido2/restv1/metrics/aggregations/{aggregationType}|authenticationSuccessRate, authenticationDropOffRate, startTime / period|

<img width="725" height="293" alt="image" src="https://github.com/user-attachments/assets/96b58bd3-eadc-4f99-a08d-cf74954eb826" />

## 4. Error Category Breakdown

Donut / stacked bar showing share of INVALID_CREDENTIAL vs USER_CANCELLED vs TIMEOUT over time. Shift from USER_CANCELLED toward INVALID_CREDENTIAL signals credential attack.

|API|Fields|
|---|------|
|GET GET /metrics/analytics/errors| errorCategories, errorCounts, topErrors|


<img width="725" height="293" alt="image" src="https://github.com/user-attachments/assets/44b2730e-247c-4ddb-8a39-57ae0fd267b0" />

## 5. Per-User Velocity Heatmap

User × hour heatmap of authentication attempts. Cells far above a user's normal rate flag account-targeting attacks or compromised sessions.

|API|Fields|
|---|------|
|GET /metrics/entries/user/{userId}|userId, timestamp, operationType, status|


<img width="725" height="293" alt="image" src="https://github.com/user-attachments/assets/8acc320b-dab4-4da2-ae87-352c8224f9cc" />

## 6. Authenticator / Device Shift (Appears not very important)

Stacked area of platform vs cross-platform authenticator usage over time. A sudden shift — especially paired with failure spikes — can indicate device-swap abuse or stolen security keys.

|API|Fields|
|---|------|
|GET /metrics/analytics/devices|authenticatorTypes, deviceTypes, browsers|

<img width="725" height="293" alt="image" src="https://github.com/user-attachments/assets/25af3f4e-fbec-4598-b0f8-3ec1bf0ecca5" />

## Thinking on similar Dashboard in Admin UI

<img width="785" height="643" alt="image" src="https://github.com/user-attachments/assets/a34942c1-fa27-415e-b266-08feef390723" />

