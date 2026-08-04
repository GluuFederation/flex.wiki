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

## Config API Metrics endpoints

## 1. GET /api/v1/metrics/metricTypes


**Response:**

["user_authentication_success", "user_authentication_failure", "dynamic_client_registration_rate", ...]


## 2. GET /api/v1/metrics/metricTypGrp

**Response:**

["basic", "otp", "fido", "agama_pw", ...]


## 2. GET /api/v1/metrics/entries/{metricType}

**Params:**

- start-date
- end-date
- metricTypGrp
- metricType : "user_authentication_success", "user_authentication_failure", "dynamic_client_registration_rate", ...


**Response:**

[{
   ...	entries from the `jansMetric` table matching the date range and metricType
}]



## 3. GET /api/v1/metrics/registration/adoption

**Params:**

- date (mm-yyyy)

**Response:**

{
  "totalUsersRegistered": 34,//int
  "mau": 15, int 
	
}

Remarks: 
MAU of that date from `jansStatEntry` table
totalUsersRegistered = Total count of active users registered from  `jansPerson` table.


## 4. GET /api/v1/metrics/authentication/summary/{aggregationType}


**Params:**

- start-date
- end-date
- aggregationType : HOURLY, DAILY, WEEKLY, MONTHLY

**Response:**

[{
	"successCount": 55,
	"failureCount": 45,
	"successRate": 55, (in %)
	"failureRate": 45, (in %)

}]

**Remarks:** 

For `aggregationType`, this is how the records will be collected and displayed on HOURLY, DAILY, WEEKLY, MONTHLY basis.

- HOURLY - It will be the count of all the user_authentication_success rows , user_authentication_failure and rows for hourly window [start, start+1h] falling in the date range
- DAILY - It will be the count of all the user_authentication_success rows , user_authentication_failure and rows for daily window [midnight, midnight+1d) falling in the date range
- WEEKLY - It will be the count of all the user_authentication_success rows , user_authentication_failure and rows for weekly window [start, start+1week) falling in the date range
- Monthly  - It will be the count of all the user_authentication_success rows , user_authentication_failure and rows for monthly window [start, start+1month) falling in the date range


Success Rate (%) = Success Count×100/Success Count+Failure Count

Failure Rate (%) = Failure Count×100/Success Count+Failure Count


## Possible graphs

### 1. Auth success vs failure over time

- **metricType** : user_authentication_success, user_authentication_failure
- **y-axis** : count
- **x-axis** : time axis
- **endpoint** : /api/v1/metrics/authentication/summary/{HOURLY} or /api/v1/metrics/entries/{user_authentication_success}

<img width="477" height="250" alt="image" src="https://github.com/user-attachments/assets/ce7662c9-ddb1-47e7-a647-b207593d1f08" />

### 2. Authentication success rate

- **metricType** : user_authentication_success, user_authentication_failure
- **formula** : 100 × succ_delta / (succ_delta + fail_delta)
delta[i] = count[i] − count[i−1]
(if a count drops (post-restart), take the new count as the delta. With your actual success rows across the Jul 27 burst:)

<img width="692" height="305" alt="image" src="https://github.com/user-attachments/assets/5abc5846-db18-4165-94f7-0951b0c0d3de" />

**Some explaination:**
<img width="692" height="638" alt="image" src="https://github.com/user-attachments/assets/85909346-c6d7-4d11-88b8-0c9881b84208" />

### 3. DCR volume per hour

- **metricType** : 'dynamic_client_registration_rate'

<img width="692" height="221" alt="image" src="https://github.com/user-attachments/assets/973b9ee5-049c-4ca2-ad46-b1ec0b60167f" />

### 4. Client registration adoption rate

- **metricType** : 'dynamic_client_registration_rate'

<img width="653" height="323" alt="image" src="https://github.com/user-attachments/assets/b1a86b59-a0f4-4af8-b4bd-20c471b9fe30" />

**Steps:**

a. Get data from database

```
-- Total registered users (denominator)
SELECT COUNT(*) FROM jansPerson;                              -- e.g. 12

SELECT jansEndDate, JSON_EXTRACT(jansData, '$.count') AS cnt
FROM   jansMetric
WHERE  jansMetricTyp = 'dynamic_client_registration_rate'
AND  jansEndDate BETWEEN :rangeStart AND :rangeEnd
ORDER  BY jansHost, jansEndDate;

```
b. Apply Formula

```
existing = total at rangeStart        (baseline before the range)
new      = total at rangeEnd − existing
totalNow = total at rangeEnd
rate     = new ÷ totalNow × 100
```

### 5. Authentication vs registration: time performance

**metricType**: _user_authentication_rate_ , _user_authentication_success_ , _dynamic_client_registration_rate_

- **metricType** : 'user_authentication_rate','dynamic_client_registration_rate'

<img width="704" height="371" alt="image" src="https://github.com/user-attachments/assets/8f47e0e6-1375-4f3a-bbb5-e761e20e7520" />

```
SELECT jansMetricTyp,
       MIN(JSON_EXTRACT(jansData,'$.min')) AS min_ms,
       MAX(JSON_EXTRACT(jansData,'$.max')) AS max_ms
FROM   jansMetric
WHERE  jansMetricTyp IN ('user_authentication_rate','dynamic_client_registration_rate')
  AND  jansEndDate BETWEEN :start AND :end
GROUP  BY jansMetricTyp;
```

### 6. Hourly registration and authentication activity

<img width="693" height="376" alt="image" src="https://github.com/user-attachments/assets/af1b4998-e190-4f65-9f22-6c908dc0e88d" />

**Auth attempts** — _user_authentication_rate_ timer count, delta'd per tick and summed per hour (that's how 14h shows 14). 
**Auth success** — _user_authentication_success_ counter deltas (13 at 14h; the gap between the two bars is exactly the one failure, which you could also plot from user_authentication_failure). 
**Reg attempts** — _dynamic_client_registration_rate_ timer count deltas. Because the timer wraps createClient in try/finally, it stops on both success and error — so its count is genuinely "attempts," which is what you want for this bar.
