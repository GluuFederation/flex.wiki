## 1. Auth Failure Spike Timeline

Line chart showing hourly authenticationFailures against a rolling 7-day baseline. Significant spikes may indicate brute-force attacks or credential-stuffing campaigns.

|API|Fields|
|---|------|
|GET /metrics/aggregations/HOURLY| authenticationFailures, authenticationAttempts, startTime / period|

<img width="741" height="299" alt="image" src="https://github.com/user-attachments/assets/607ec3af-6155-4ef8-826e-afddfe44e71d" />

**Rolling 7-day baseline**: The typical number of authentication failures for that same hour, calculated using data from the preceding 7 days. For example, if you are looking at 10:00–11:00 AM today, the baseline could be:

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

<img width="741" height="299" alt="image" src="https://github.com/user-attachments/assets/74b953c2-5d69-42fb-a290-d796c2fdd477" />

