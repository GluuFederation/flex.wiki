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

Get all the available metricTypes.

**Response:**

```
["user_authentication_success", "user_authentication_failure", "dynamic_client_registration_rate", ...]
```

## 2. GET /api/v1/metrics/metricTypGrp

Get all the **metricTypGrp** (acr_values) whose entries are already present in **jansMetric** table

**Response:**

```
["basic", "otp", "fido", "agama_pw", ...]
```

## 2. GET /api/v1/metrics/entries/{metricType}

Get the entries in **jansMetric** table by metricType, metricTypGrp within a date range.

**Params:**

- start-date
- end-date
- metricTypGrp: list of acrs like basic, otp, fido2, agama_pw etc
- metricType : "user_authentication_success", "user_authentication_failure", "dynamic_client_registration_rate", ...


**Response:**

```
[{
   ...	entries from the `jansMetric` table matching the date range, metricType and metricTypGrp()
}]
```


## 3. GET /api/v1/metrics/registration/adoption

Get the fields shown in response for a given date parameter

**Params:**

- date (mm-yyyy)

**Response:**

```
{
  "totalUsersRegistered": 34,//int value for total user registered
  "mau": 15, //int value of active user for that date 
}
```

Remarks: 
MAU of that date from `jansStatEntry` table
totalUsersRegistered = Total count of active users registered from  `jansPerson` table.


## 4. GET /api/v1/metrics/authentication/summary/{aggregationType}

Get fields shown in response as per the aggregationType

**Params:**

- start-date
- end-date
- aggregationType : HOURLY, DAILY, WEEKLY, MONTHLY

**Response:**

```
[{
	"successCount": 55,
	"failureCount": 45,
	"successRate": 55, (in %)
	"failureRate": 45, (in %)

}]
```

**Remarks:** 

For `aggregationType`, this is how the records will be collected and displayed on HOURLY, DAILY, WEEKLY, MONTHLY basis.

- HOURLY - It will be the count of all the user_authentication_success rows , user_authentication_failure and rows for the hourly windows [start, start+1h] falling in the date range
- DAILY - It will be the count of all the user_authentication_success rows , user_authentication_failure and rows for daily windows [midnight, midnight+1d) falling in the date range
- WEEKLY - It will be the count of all the user_authentication_success rows , user_authentication_failure and rows for weekly windows [start, start+1week) falling in the date range
- Monthly  - It will be the count of all the user_authentication_success rows , user_authentication_failure and rows for monthly windows [start, start+1month) falling in the date range


Success Rate (%) = Success Count×100/Success Count+Failure Count

Failure Rate (%) = Failure Count×100/Success Count+Failure Count


## Possible graphs

### 1. Auth success vs failure over time

- **y-axis** : count
- **x-axis** : time axis
- **endpoint** : /api/v1/metrics/authentication/summary/{HOURLY} or /api/v1/metrics/entries/{user_authentication_success+user_authentication_failure}

<img width="477" height="250" alt="image" src="https://github.com/user-attachments/assets/ce7662c9-ddb1-47e7-a647-b207593d1f08" />

### 2. Authentication success rate

- **metricType** : user_authentication_success, user_authentication_failure
- **endpoint** : /api/v1/metrics/authentication/summary/{HOURLY} 

<img width="692" height="305" alt="image" src="https://github.com/user-attachments/assets/5abc5846-db18-4165-94f7-0951b0c0d3de" />


### 3. DCR volume per time

- **endpoint** : /api/v1/metrics/entries/{dynamic_client_registration_rate}
- **y-axis** : per-tick deltas of count
- **x-axis** : time axis

<img width="692" height="221" alt="image" src="https://github.com/user-attachments/assets/973b9ee5-049c-4ca2-ad46-b1ec0b60167f" />

### 4. Users activity rate

- **endpoint** : /api/v1/metrics/registration/adoption

<img width="681" height="319" alt="image" src="https://github.com/user-attachments/assets/091c71c1-b210-4f99-98d3-b08140cf42a4" />


### 5. Authentication : time performance

- **endpoint** : /api/v1/metrics/entries/{user_authentication_rate}
- **field** : mean of jansData column

<img width="834" height="330" alt="image" src="https://github.com/user-attachments/assets/2280ef54-2ab2-4817-bd6a-a714c04a89c2" />


### 6. Authentication request volumes by ACR

- **endpoint** : /api/v1/metrics/entries/{user_authentication_success+ user_authentication_failure}. Use `metricTypGrp` param to specify the `acr` list 

<img width="1293" height="587" alt="image" src="https://github.com/user-attachments/assets/dd8ab817-bc91-4f26-8590-a355189a8cca" />

### 7. Authentication request latency by ACR

- **endpoint** : /api/v1/metrics/entries/{user_authentication_rate}. Use `metricTypGrp` param to specify the `acr` list 
- **field** : mean of jansData column

<img width="1291" height="590" alt="image" src="https://github.com/user-attachments/assets/e389eb8f-814b-487b-98b7-f69a3a8d3fd4" />

