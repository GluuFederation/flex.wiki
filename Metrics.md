## General

![Passkey Metrics Dashboard General Tab](https://github.com/user-attachments/assets/da833165-ee9c-46bf-a5cc-e3aad29cbe86)

|Graph Name|Endpoint|Field|
|-------|--------|-----|
|Passkey Authentication|/metrics/analytics/errors| successRate, failureRate, dropOffRate|
|Passkey Adoption Rate|/analytics/adoption| newUsers, totalUniqueUsers, adoptionRate|
|Onboarding Time Graph|/analytics/performance|registrationAvgDuration, registrationMaxDuration, registrationMinDuration, authenticationMinDuration, authenticationAvgDuration, authenticationMaxDuration|
## Hourly
![Passkey Metrics Dashboard Aggregation Tab Hourly (1)](https://github.com/user-attachments/assets/ad596490-181b-4d42-bc91-cc226ba23877)
|Graph Name|Endpoint|Field|
|-------|--------|-----|
|Hourly Registration and Authentication Activity|/metrics/aggregations/Hourly| registrationAttempts, registrationSuccesses, authenticationAttempts, authenticationSuccesses|
|Daily Registration and Authentication Activity|/metrics/aggregations/Daily| registrationAttempts, registrationSuccesses, authenticationAttempts, authenticationSuccesses|
|Weekly Registration and Authentication Activity|/metrics/aggregations/Weekly| registrationAttempts, registrationSuccesses, authenticationAttempts, authenticationSuccesses|
|Monthly Registration and Authentication Activity|/metrics/aggregations/Monthly| registrationAttempts, registrationSuccesses, authenticationAttempts, authenticationSuccesses|

|Graph Name|Endpoint|Field|
|-------|--------|-----|
|Hourly Registration and Authentication Duration|/metrics/aggregations/Hourly|registrationAvgDuration, authenticationAvgDuration|
|Daily Registration and Authentication Duration|/metrics/aggregations/Daily|registrationAvgDuration, authenticationAvgDuration|
|Weekly Registration and Authentication Duration|/metrics/aggregations/Weekly|registrationAvgDuration, authenticationAvgDuration|
|Monthly Registration and Authentication Duration|/metrics/aggregations/Monthly|registrationAvgDuration, authenticationAvgDuration|

## Daily Aggregation
![Passkey Metrics Dashboard Aggregation Tab Daily](https://github.com/user-attachments/assets/bc9d9207-001f-4867-8574-7d51a0f1c078)

## Weekly Aggregation
![Passkey Metrics Dashboard Aggregation Tab Weekly](https://github.com/user-attachments/assets/05a62189-a3fb-4449-80f1-0be24e61c8a3)

## Monthly Aggregation
![Passkey Metrics Dashboard Aggregation Tab Monthly](https://github.com/user-attachments/assets/2daf7ff2-76b9-43c8-93e5-d5211494ca22)



|Fields| Endpoint | Example|
|------|----------|--------|
|Passkey Authentication Success Rate|`/analytics/errors`|0.75|
|Passkey Authentication Error Rate|`/analytics/errors`|0.15|
|Passkey Authentication Drop-off Rate|/metrics/aggregations/{type}/summary|0.10|
|------|----------|--------|
|Passkey Enrollment Rate|||
|New Registered Users|/analytics/adoption|1|
|Total Registered Users|/analytics/adoption|1|
|Passkey Admoption Rate|/analytics/adoption|0.50|
|------|----------|--------|
|Time to Authentication|||
|Authentication Avg Duration| /analytics/performance| 172.0 msec|
|Registration Avg Duration| /analytics/performance| 261.0 msec|
|Registration Max Duration| /analytics/performance| 472.0 msec|
|Authentication Min Duration| /analytics/performance| 172.0 msec|
|Registration Min Duration| /analytics/performance| 51.0 msec|
|Authentication Max Duration| /analytics/performance| 172.0 msec|

Aggregation

|Fields| Endpoint | Example|
|------|----------|--------|
|startTime|||
|endTime|||
|uniqueUsers|||
|deviceTypes - platform, cross-platform|||
|registrationAttempts|||
|registrationFailures|||
|registrationSuccesses|||
|authenticationAttempts|||
|authenticationFailures|||
|authenticationSuccesses|||
|registrationAvgDuration|||
|registrationSuccessRate|||
|authenticationAvgDuration|||
|authenticationSuccessRate|||


<img width="626" height="472" alt="image" src="https://github.com/user-attachments/assets/32626dbf-25e5-46b3-a97b-d104f8f87a0c" />

<img width="626" height="472" alt="image" src="https://github.com/user-attachments/assets/30f5d657-da9f-4234-bcf4-ad1eead66236" />

<img width="626" height="472" alt="image" src="https://github.com/user-attachments/assets/9b02618b-da47-4ed1-8e9c-dd551ef89f09" />

<img width="703" height="530" alt="image" src="https://github.com/user-attachments/assets/74aab6ba-1f35-47d0-bb40-787e43eb59d3" />

<img width="703" height="530" alt="image" src="https://github.com/user-attachments/assets/f30b4e8c-3c4d-40b6-a249-b03c8e294ec9" />

<img width="1000" height="400" alt="Code_Generated_Image" src="https://github.com/user-attachments/assets/27d0f80e-fd3e-4142-aa12-e38980acda4a" />

<img width="1000" height="400" alt="Code_Generated_Image (1)" src="https://github.com/user-attachments/assets/3fed4d07-a3a7-4ba2-901a-60f73b4b694d" />

<img width="1600" height="933" alt="Code_Generated_Image (2)" src="https://github.com/user-attachments/assets/057b85a0-56f7-47be-9a6a-05e62f7cb470" />
<img width="1024" height="1024" alt="Gemini_Generated_Image_8tf5qf8tf5qf8tf5" src="https://github.com/user-attachments/assets/3b3df42d-b5fb-4bf2-bf80-57ee12164440" />
