## Auth Failure Spike Timeline

Line chart of authenticationFailures per hour vs rolling 7-day baseline. Spikes signal brute-force or credential stuffing campaigns.

**Rolling 7-day baseline**: The typical number of authentication failures for that same hour, calculated using data from the preceding 7 days.

|API|Fields|
|---|------|
|GET /metrics/aggregations/HOURLY| authenticationFailures, authenticationAttempts, startTime / period|

<img width="741" height="299" alt="image" src="https://github.com/user-attachments/assets/607ec3af-6155-4ef8-826e-afddfe44e71d" />
