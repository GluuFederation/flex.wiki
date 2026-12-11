# Lock Admin UI – Index

1. [Lock Configuration](#lock-configuration) – Edit and manage the Lock server configuration.
2. [Policy Stores](#policy-stores) – Register, enable, disable, and remove policy store sources, and view the stores currently loaded by Lock.
3. [Audit Logs](#audit-logs) – Search and inspect authorization decision logs submitted by PDPs to Lock.
4. [Health and Telemetry](#health-and-telemetry) – View health and telemetry records reported by Lock nodes and PDPs, along with Lock statistics.
5. [TRACE Records](#trace-records) – Browse and inspect signed TRACE records, including their contents, signers, and integrity status.
6. [Trace Executions](#trace-executions) - An execution is one run of an agent or workload.
7. [Trace Invocations](#trace-invocations) - An invocation is one use of a capability on a resource, for example PublishReport on Report r-3. Lock tries to link each invocation to its decision, bootstrap and authentication records.

## Backend 

- `jans-config-api/plugins/lock-plugin`: PolicyStoreResource (the Config API operations the screen calls).

## Lock Configuration

### Purpose

Edit Lock server configuration

## Operations
 
| Operation | Endpoint | Operation ID | Scopes | Used by screen |
|---|---|---|---|---|
| Get configuration | `GET /lock/lockConfig` | `get-lock-properties` | `lock-config.readonly`. Also accepted: `lock-config.write`, `config/lock.admin`, `lock/read-all`, `config/read-all` | Yes. Loads the form |
| Patch configuration | `PATCH /lock/lockConfig` | `patch-lock-properties` | `lock-config.write`. Same extra scopes as PUT | Yes. Saves the form |

### Fields

#### General
 
Lock identity and connection to the Auth Server.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `baseEndpoint` | Lock base endpoint URL. | Yes | String | none |
| `openIdIssuer` | OpenID issuer URL. | Yes | String | none |
| `clientId` | Lock client ID. | Yes | String | none |
| `clientPassword` | Lock client password. Secret: write-only in the UI. | Conditional | String | none |
| `baseDN` | Entry base distinguished name (DN) that identifies the starting point of a search. | No | String | none |
| `tokenChannels` | List of token channel names. | No | List of String | jans_token |
| `messageConsumerType` | PubSub consumer service. | No | String | DISABLED |
| `errorReasonEnabled` | Return the detailed reason of an error from the Auth Server. | No | Boolean | false |
 
#### Protection & Audit
 
How Lock endpoints are protected and where audit entries are stored.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `protectionMode` | Protection mode for the Lock server. | No | Enum: oauth, cedarling | oauth |
| `auditPersistenceMode` | Audit persistence mode. internal keeps entries in Lock storage. config-api forwards them to the Config API. | No | Enum: internal, config-api | internal |
 
#### Cedarling
 
Embedded policy engine. Policy sources are also managed on the Policy Stores screen.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `cedarlingConfiguration.enabled` | Specify if Cedarling is enabled. | No | Boolean | false |
| `cedarlingConfiguration.logType` | Log type. | No | Enum: OFF, MEMORY, STD_OUT | STD_OUT |
| `cedarlingConfiguration.logLevel` | System log level. | No | Enum: FATAL, ERROR, WARN, INFO, DEBUG, TRACE | INFO |
| `cedarlingConfiguration.externalPolicyStoreUri` | External policy store URI. | No | String | none |
| `cedarlingConfiguration.maxEntries` | Maximum number of entries in the policy store file. | No | Integer | 0 |
| `cedarlingConfiguration.policySources[].policyStoreUri` | URI to a policy store. Can be a JSON file, a zip or a .cjar archive. | Yes (per source) | String | none |
| `cedarlingConfiguration.policySources[].authorizationToken` | Authorization token to access the policy store URI. Secret. | No | String | none |
| `cedarlingConfiguration.policySources[].enabled` | Specify if the policy source is enabled. | No | Boolean | none |
 
#### gRPC
 
gRPC server for Cedarling and TRACE clients.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `grpcConfiguration.serverMode` | gRPC server mode. | No | Enum: disabled, bridge, plain_server, tls_server | bridge |
| `grpcConfiguration.grpcPort` | Specify the gRPC port. | No | Integer | 50051 |
| `grpcConfiguration.useTls` | Use TLS for gRPC communication. | No | Boolean | false |
| `grpcConfiguration.tlsCertChainFilePath` | Path of the PEM certificate chain file. Needed when TLS is used. | Conditional | String | none |
| `grpcConfiguration.tlsPrivateKeyFilePath` | Path of the PEM private key file. Needed when TLS is used. | Conditional | String | none |
 
#### TRACE
 
Signed evidence ingestion. A value of 0 or less falls back to the default, except where noted.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `traceConfiguration.enabled` | Enable TRACE evidence ingestion endpoints. When off, TRACE calls return invalid_request. | No | Boolean | true |
| `traceConfiguration.defaultEvidenceDomainId` | Evidence domain used when a submitting client has no explicit binding. | No | String | none |
| `traceConfiguration.defaultAllowedProducerIds` | Producer IDs a client without a binding may submit records for. Empty means none. | No | List of String | empty |
| `traceConfiguration.latenessThresholdSeconds` | Seconds after signed_at that a record is accepted before it is flagged late. | No | Integer | 300 |
| `traceConfiguration.policyMismatchGraceSeconds` | Seconds after the last Lock node stops serving a policy store release during which records are not flagged policy_mismatch_flag. 0 is allowed. | No | Integer | 300 |
| `traceConfiguration.policyReleaseRetentionDays` | Days a policy store release that no node serves is kept for the release check. | No | Integer | 30 |
| `traceConfiguration.maxFutureSkewSeconds` | Seconds that signed_at may be ahead of the Lock clock before the record is rejected. | No | Integer | 300 |
| `traceConfiguration.maxRequestBytes` | Maximum accepted TRACE request body size. | No | Integer | 262144 |
| `traceConfiguration.maxJsonDepth` | Maximum accepted JSON nesting depth of an assertion. | No | Integer | 32 |
| `traceConfiguration.maxStringLength` | Maximum accepted JSON string length (UTF-16 units). | No | Integer | 8192 |
| `traceConfiguration.maxArrayLength` | Maximum accepted JSON array length. | No | Integer | 256 |
| `traceConfiguration.maxObjectMembers` | Maximum accepted JSON object member count. | No | Integer | 256 |
| `traceConfiguration.receiptAllocationRetryLimit` | Maximum attempts to claim one receipt-chain sequence number on the one-by-one path. | No | Integer | 8 |
| `traceConfiguration.rangeAllocationRetryLimit` | Maximum attempts to reserve a contiguous receipt range for a batch before it falls back to per-record ingest. | No | Integer | 32 |
| `traceConfiguration.rangeAllocationBackoffMs` | Base of the jittered exponential backoff before a batch retries its receipt range. 0 disables the wait. | No | Integer | 5 |
| `traceConfiguration.rangeAllocationMaxBackoffMs` | Cap of one backoff wait before a receipt range retry. | No | Integer | 250 |
| `traceConfiguration.batchIngestEnabled` | Write a bulk request with one atomic database transaction when the store supports it. | No | Boolean | false |
| `traceConfiguration.batchVerifyThreads` | Threads that verify elements of one batch in parallel. 0 verifies in the request thread. Clamped to 64. | No | Integer | 0 |
| `traceConfiguration.postCommitCorrelationThreads` | Threads that update derived flags of neighboring records after a batch commit. 0 updates in the request thread. Clamped to 64. | No | Integer | 0 |
| `traceConfiguration.correlationRetryLimit` | Maximum retries when a correlation neighbor update hits a version conflict. | No | Integer | 3 |
| `traceConfiguration.receiptRepairIntervalSeconds` | Interval between receipt repair timer runs. | No | Integer | 300 |
| `traceConfiguration.pendingReceiptTimeoutSeconds` | Seconds a PENDING receipt may stay unresolved before the repair timer settles it. | No | Integer | 120 |
| `traceConfiguration.maxBulkRecords` | Maximum number of assertions in one bulk request. | No | Integer | 100 |
| `traceConfiguration.maxBulkRequestBytes` | Maximum total body size buffered for one bulk request. Clamped to 16777216. | No | Integer | 4194304 |
| `traceConfiguration.chainRegistrationMode` | How producer chains come to exist. PRE_REGISTERED allows the admin API only. FIRST_OBSERVED registers a chain on its first genesis record. An unknown value is treated as PRE_REGISTERED. | No | Enum: PRE_REGISTERED, FIRST_OBSERVED | PRE_REGISTERED |
| `traceConfiguration.cryptoProvider` | TRACE cryptography implementation. JAVA is in-process. NATIVE uses the native binding. An unknown value is treated as JAVA. | No | Enum: JAVA, NATIVE | JAVA |
| `traceConfiguration.clientDomainBindings[].clientId` | OAuth client ID bound to the evidence domain. | Yes (per binding) | String | none |
| `traceConfiguration.clientDomainBindings[].evidenceDomainId` | Evidence domain the client is bound to. | Yes (per binding) | String | none |
| `traceConfiguration.clientDomainBindings[].allowedProducerIds` | Producer IDs the client may submit for. "*" allows any producer. | No | List of String | none |
 
#### Logging
 
Logger settings.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `loggingLevel` | Logging level of loggers. | No | String | none |
| `loggingLayout` | Logging layout used for the loggers. | No | String | none |
| `externalLoggerConfiguration` | Path to the external log4j2 logging configuration. | No | String | none |
| `disableJdkLogger` | Disable JDK loggers. | No | Boolean | true |
| `disableExternalLoggerConfiguration` | Disable the external log4j override. | No | Boolean | true |
 
#### Metrics & Statistics
 
Statistics capture and metric reporting.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `statEnabled` | Active stat enabled. | No | Boolean | false |
| `statTimerIntervalInSeconds` | Statistical data capture time interval. | No | Integer | none |
| `metricReporterEnabled` | Enable the metric reporter. | No | Boolean | none |
| `metricReporterInterval` | Interval for the metric reporter. | No | Integer | none |
| `metricReporterKeepDataDays` | Days to keep reported metric data. | No | Integer | none |
 
#### Metric Aggregation
 
Builds HOURLY, DAILY, WEEKLY and MONTHLY rows from raw metric rows. Runs only when the metric reporter is enabled. Missing values use the defaults.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `metricAggregationConfiguration.enabled` | Turn aggregation on. | No | Boolean | true |
| `metricAggregationConfiguration.runIntervalSeconds` | Seconds between aggregation runs. | No | Integer | 300 |
| `metricAggregationConfiguration.maxBucketsPerRun` | Maximum buckets built in one run. | No | Integer | 48 |
| `metricAggregationConfiguration.recomputeHourly` | Number of recent hourly buckets recomputed per run. | No | Integer | 2 |
| `metricAggregationConfiguration.recomputeDaily` | Number of recent daily buckets recomputed per run. | No | Integer | 1 |
| `metricAggregationConfiguration.recomputeWeekly` | Number of recent weekly buckets recomputed per run. | No | Integer | 1 |
| `metricAggregationConfiguration.recomputeMonthly` | Number of recent monthly buckets recomputed per run. | No | Integer | 1 |
| `metricAggregationConfiguration.keepHourlyDays` | Days to keep hourly rows. | No | Integer | 90 |
| `metricAggregationConfiguration.keepDailyDays` | Days to keep daily rows. | No | Integer | 730 |
| `metricAggregationConfiguration.keepWeeklyDays` | Days to keep weekly rows. | No | Integer | 1825 |
| `metricAggregationConfiguration.keepMonthlyDays` | Days to keep monthly rows. | No | Integer | 3650 |
| `metricAggregationConfiguration.leaseSeconds` | Lease time of the aggregation job lock. | No | Integer | 600 |
 
#### Clean Service
 
Removal of expired data.
 
| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `cleanServiceInterval` | Time interval for the Clean Service. | No | Integer | none |
| `cleanServiceBatchChunkSize` | Each clean up iteration fetches a chunk of expired data per base DN and removes it from storage. | No | Integer | none |
<img alt="Jans Lock Configuration" src="https://github.com/user-attachments/assets/a873e1d2-874c-457c-bcc2-1f4000059135" />



## Policy Stores

### Purpose

Let administrators register, enable, disable and remove the policy store sources that Lock loads, and see which stores Lock has loaded.

## Operations
 
| Action | Config API operation | Scope | Notes |
|---|---|---|---|
| List sources | `GET /lock/policy-stores` | `lock-config.readonly` | Also accepted: `lock-config.write`, `lock.readonly`, `lock.admin`. Returns `{ "sources": [...], "loaded": ... }`. The screen uses only `sources`. Each source has `policyStoreUri` and `enabled` |
| Add or update a source | `POST /lock/policy-stores` | `lock-config.write` | Upsert by `policyStoreUri`. Returns the saved `policyStoreUri` and `enabled`. Returns 400 when the URI is not an absolute https URI or when `authorizationToken` is sent |
| Remove a source | `DELETE /lock/policy-stores?policyStoreUri=...` | `lock-config.write` | Returns 204 on success and 404 when the URI is not registered |

## Fields

| Field name | Description | Mandatory | Field type | Default |
|---|---|---|---|---|
| `policyStoreUri` | URI of the policy store. | Yes | String (URI) | none |
| `enabled` | Whether Policy store is enabled. | No | Boolean | true |
| `authorizationToken` | Token used to fetch the URI. Should have `https://jans.io/oauth/lock/policy.readonly` scope.  | No | String (secret) | none |


<img alt="Policy Stores" src="https://github.com/user-attachments/assets/92028ecb-3a3b-4465-8a09-ab5461135082" />

## Audit Logs

### Purpose

Search the authorization decision logs that PDPs send to Lock, and inspect single entries.

## Operations
 
| Operation | Endpoint | Operation ID | Scopes | Used by screen |
|---|---|---|---|---|
| Search log entries | `GET /lock/audit/log/search` | `request-lock-log-records-event-range` | `lock/log.readonly`. Also accepted: `lock/log.write`, `config/lock.admin`, `lock/read-all`, `config/read-all` | Yes |

## Fields

| Field name | Screen label | Description | Mandatory | Field type |
|---|---|---|---|---|
| `eventStartDate` | Start Date | Start of the event time range. Inclusive. Compared with `eventTime`. Must be ISO 8601 in UTC with a trailing `Z`, for example `2026-12-02T00:00:00Z`. | Yes | String, ISO 8601 instant |
| `eventEndDate` | End Date | End of the event time range. Inclusive. Same format as the start date. | Yes | String, ISO 8601 instant |
| `requestId` | Request ID | Exact match on the Cedarling request ID. Not a partial match. Ignored when blank. | No | String, 64 characters maximum |
| `policyStoreId` | Policy Store ID | Exact match on the policy store ID used for the decision. Ignored when blank. | No | String, 255 characters maximum |
| `policyStoreVersion` | Version | Exact match on the policy store version. Ignored when blank. | No | String, 255 characters maximum |
| `limit` | Not shown. Set by the rows-per-page control | Maximum number of entries the server returns. Default 50 (shared `ApiConstants.DEFAULT_LIST_SIZE`, not in the checked sources, so not verified). See "Paging". | No | Integer |

## Response Fields

| Field name | Description | Mandatory | Field type | Shown in |
|---|---|---|---|---|
| `inum` | Unique ID of the stored entry. Set by the server. | Server-set | String | Row key |
| `creationDate` | Time Lock stored the entry. Not the decision time. | Server-set | String, ISO 8601, UTC | Detail |
| `eventTime` | Time the decision happened. Used for the date range and for sorting in the browser. | Yes | String, ISO 8601, UTC | Date and Time columns |
| `service` | Name of the service that wrote the entry, for example `Lock Server`. | No | String | Detail |
| `nodeName` | ID of the node that wrote the entry. | No | String | Detail |
| `eventType` | Type of event, for example `Decision`. | No | String | Detail |
| `severityLevel` | Severity of the event. Values: `info`, `warning`, `error`, `critical`. | No | String, enum | Detail, as a chip |
| `action` | Action that was requested, in Cedar form, for example `Jans::Action::"POST"`. | No | String | Log Entry column |
| `requestedResource` | Resource that was requested, in Cedar form. | No | String | Log Entry column |
| `principalId` | ID of the user or workload that made the request. | No | String | Log Entry column, detail |
| `clientId` | ID of the client that made the request. | No | String | Detail |
| `jti` | ID of the token used for the request. | No | String | Detail |
| `decisionResult` | Result of the decision. Values: `ALLOW`, `DENY`. | No | String, enum | Decision column, as a chip |
| `requestId` | Cedarling request ID. The value in `contextInformation.request_id` wins when it is present. | No | String | Detail |
| `policyStoreId` | Policy store used for the decision. The value in `contextInformation.policystore_id` wins when present. | No | String | Detail |
| `policyStoreVersion` | Policy store version used for the decision. The value in `contextInformation.policystore_version` wins when present. | No | String | Detail |
| `contextInformation` | Extra context from the client as flat key and value pairs. | No | Object, string to string map | Detail, as key and value rows |


<img alt="Lock Audit Log" src="https://github.com/user-attachments/assets/fba9c668-d918-49ba-a534-022c708a7830" />

## Health and Telemetry

### Purpose

Show health and telemetry records that Lock nodes and PDPs report, and the Lock statistics report.

## Operations
 
| Operation | Endpoint | Operation ID | Scopes | Used by screen |
|---|---|---|---|---|
| Search health entries | `GET /lock/audit/health/search` | `request-lock-health-records-event-range` | `lock/health.readonly`. Also accepted: `lock/health.write`, `config/lock.admin`, `lock/read-all`, `config/read-all` | Yes |

## Response Fields

| Field name | Description | Mandatory | Field type | Shown in |
|---|---|---|---|---|
| `inum` | Unique ID of the stored entry. Set by the server. | Server-set | String | Row key |
| `creationDate` | Time Lock stored the entry. Not the report time. | Server-set | String, ISO 8601, UTC | Not shown |
| `eventTime` | Time the node made the report. Used for the date range and for sorting in the browser. | Yes | String, ISO 8601, UTC | Event Date and Event Time columns |
| `service` | Name of the service that sent the report, for example `Lock Server`. | No | String | Service column |
| `nodeName` | ID of the node that sent the report. | No | String | Node column |
| `status` | Overall status of the node, for example `running`. The model defines no fixed list. See "Status values". | No | String | Status column, as a chip |
| `engineStatus` | State of each engine component, as key and value pairs. Keys are component names, for example `policy_load` and `core`. The key set is not fixed. Values are strings. | No | Object, string to string map | Engine status column and panel |


<img alt="Lock Health" src="https://github.com/user-attachments/assets/3dc3c295-e542-45f2-a6c6-cebcf6138d70" />

## Telemetry

## Operations
 
| Operation | Endpoint | Operation ID | Scopes | Used by screen |
|---|---|---|---|---|
| Search telemetry entries | `GET /lock/audit/telemetry/search` | `request-lock-telemetry-records-event-range` | `lock/telemetry.readonly`. Also accepted: `lock/telemetry.write`, `config/lock.admin`, `lock/read-all`, `config/read-all` | Yes |

## Response Fields

| Field name | Description | Mandatory | Field type | Shown in |
|---|---|---|---|---|
| `inum` | Unique ID of the stored entry. Set by the server. | Server-set | String | Row key |
| `creationDate` | Time Lock stored the entry. This is the only time field in the model. | Server-set | String, ISO 8601, UTC | Created Date and Created Time columns |
| `service` | Name of the service that sent the report, for example `Lock Server`. | No | String | Service column |
| `nodeName` | ID of the node that sent the report. | No | String | Node column |
| `status` | Status of the service, for example `running`. The model defines no fixed list. | No | String | Status column, as a chip |
| `intervalSecs` | Collection interval of the report, in seconds, for example `5`. | No | Integer (64-bit) | Interval column |
| `policyStats` | Evaluation counter per policy. Key is the policy name. Value is the count. | No | Object, string to number map | Policy stats column and panel |
| `errorCounters` | Error counter per error type. Key is the error type. Value is the count. | No | Object, string to number map | Error counters column and panel |
| `operationalStats` | Operational counters, for example requests, decisions and evaluation times. Key is the metric name. Value is the number. | No | Object, string to number map | Operational stats column and panel |

<img alt="Lock Telemetry" src="https://github.com/user-attachments/assets/55399f49-71ae-4f69-8301-a8a73ea81fe6" />

## TRACE Records

### Purpose

Let an administrator or auditor browse signed TRACE records and see what was signed, by whom, and whether the record is in good standing.

### Search parameters, `GET /lock/audit/trace/records` 

| Field name | Screen label | Description | Mandatory | Field type |
|---|---|---|---|---|
| `policy_store_id` | Policy Store ID | Matches `trace.policy.policy_store_id` in the record. | Conditional. One of `policy_store_id` or `bundle_hash` must be non-blank | String |
| `bundle_hash` | Bundle Hash | Matches `trace.policy.bundle_hash` in the record. | Conditional. See above | String, `sha256:<hex>` |
| `policy_store_version` | Version | Extra filter on `trace.policy.policy_store_version`. | No | String |
| `received_from` | Received From | Earliest time Lock received the record. Inclusive. | No | String, RFC 3339 |
| `received_to` | Received To | Latest time Lock received the record. Inclusive. | No | String, RFC 3339 |
| `start` | Not shown | Paging offset. Starts at 0. | No | Integer, default 0 |
| `count` | Rows per page | Page size, 1 to 1000. | No | Integer, default 100 |


### Search parameters, Find one record by record_id , `GET /lock/audit/trace/records/{record_id}` 

| Field name | Screen label | Description | Mandatory | Field type |
|---|---|---|---|---|
| `record_id` | Record ID | ID of the signed record. In the URL path. | Yes | String |
| `producer_id` | Producer ID | Needed only when more than one producer uses the same record ID. The server answers 409 in that case. | No | String |

### Response fields: Record fields (`TraceRecordResponse`)
 
| Field name | Description | Mandatory | Field type | Shown in |
|---|---|---|---|---|
| `producer_id` | Stable ID of the producer that signed the record. | Yes | String | Producer column |
| `record_id` | ID of the signed record. | Yes | String | Record ID column |
| `assertion` | The full producer-signed assertion as parsed JSON. It is a re-emission: member order, spaces and number format can differ from what was received. | Yes | Object | Detail, JSON block |
| `assertion_raw` | The exact assertion text, byte for byte as received. Signature and digest are checked on this text. | Yes | String | Detail, "Copy raw assertion" |
| `content_digest` | Digest of the full signed assertion. | Yes | String, `sha256:<hex>` | Detail |
| `verification` | Signature check result. See Table 4. | Yes | Object | Signature column and detail |
| `ingestion` | Receipt chain position and flags. See Table 5. | Yes | Object | Receipt, Received At, Flags and detail |
 
#### Verification fields (`verification`)
 
| Field name | Description | Mandatory | Field type |
|---|---|---|---|
| `signature_valid` | `true` when the Ed25519 signature matched the registered key. | Yes | Boolean |
| `key_id` | `kid` of the key used. | No | String |
| `key_thumbprint` | RFC 7638 thumbprint of the key. Missing on records stored before it was kept. | No | String, `sha256:<hex>` |
| `key_authorized` | `true` when the key existed, was valid and not revoked at ingestion, was registered for the producer, and was allowed for the event kind. Missing on older records. | No | Boolean |
| `verified_at` | Time the check ran. | No | String, RFC 3339 UTC |
| `algorithm` | Signature algorithm, for example `Ed25519`. | No | String |
 
#### Ingestion fields (`ingestion`)
 
| Field name | Description | Mandatory | Field type |
|---|---|---|---|
| `receipt_sequence` | Position in the receipt chain of the domain. | Yes | Integer (64-bit) |
| `received_at` | Time Lock received the record. | Yes | String, RFC 3339 UTC |
| `prev_receipt_hash` | Hash of the previous receipt in the chain. | No | String, `sha256:<hex>` |
| `receipt_hash` | Hash of this receipt. | No | String, `sha256:<hex>` |
| `receipt_state` | `COMMITTED`, or `PENDING` while the claim is not settled. | No | String |
| `coverage_gap_flag` | `true` when the previous record of this producer chain is missing. | No | Boolean |
| `chain_link_failure_flag` | `true` when `prev_record_hash` does not match the previous record. | No | Boolean |
| `equivocation_flag` | `true` when another record already holds this producer-chain position. | No | Boolean |
| `late_flag` | `true` when the record arrived after `latenessThresholdSeconds`. | No | Boolean |
| `policy_mismatch_flag` | `true` when the record names a policy store release that this Lock node did not serve at the signing time (or within the grace period before it). | No | Boolean |
| `reserved_member_flag` | `true` when Lock ignored Lock-owned members that the producer put in its signed body, for example `trace.trust_tier`. | No | Boolean |
| `reserved_members` | First 32 paths of the ignored members. | No | List of String |


<img alt="Trace Records" src="https://github.com/user-attachments/assets/e7df01ce-4342-4a57-af64-a3c074651a7c" />



## Trace Executions

### Purpose

An execution is one run of an agent or workload.

### Search parameters, `GET /lock/audit/trace/executions` 

| Field name | Screen label | Description | Mandatory | Field type |
|---|---|---|---|---|
| `person_issuer` | Person Issuer | Issuer of the person identity that started the execution. | Yes | String |
| `person_sub` | Person Subject | Subject of that identity at the issuer. | Yes | String |
| `from` | From | Start of the period. Inclusive. | Yes | String, RFC 3339 |
| `to` | To | End of the period. Exclusive. | Yes | String, RFC 3339 |
| `cursor` | Not shown | Cursor from the previous page (`next_cursor`). | No | String, opaque |
| `count` | Page size | Page size, 1 to `investigationMaxPageSize`. | No | Integer, default 100 |

### Response field : `GET /lock/audit/trace/executions`

| Field name | Description | Mandatory | Field type | Shown in |
|---|---|---|---|---|
| `trace_execution_id` | ID of the execution. | Yes | String | Execution ID column |
| `execution_authority` | Authority that issued the execution ID. | Yes | String | Authority column |
| `started_at` | `signed_at` of the bootstrap record. | Yes | String, RFC 3339 UTC | Started At column |
| `workload_id` | Workload that ran the execution, for example `spiffe://example.org/agent/agent-17`. | No | String | Workload column |
| `session_id` | Session ID in the bootstrap record. | No | String | Detail |
| `session_issuer` | Session issuer in the bootstrap record. | No | String | Detail |
| `bootstrap_record` | Reference to the bootstrap record: `producer_id` and `record_id`. | No | Object (Table 11) | Detail |
| `bootstrap_record.record_id` | Record ID | ID of the signed record. In the URL path. | Yes | String |
| `bootstrap_record.producer_id` | Producer ID | Needed only when more than one producer uses the same record ID. The server answers 409 in that case. | No | String |
| `authentication` | Link to the authentication record. See Table 10. | No | Object | Authentication column and detail |
| `authentication.status` | `resolved`, `pending`, `conflict` or `removed`. | Yes | String, enum |
| `authentication.reason` | Why the link is not resolved, for example `record_not_received`. Present when `status` is not `resolved`. | No | String |
| `authentication.record` | Reference to the linked record. | No | Object (Table 11) |
| `authentication.record.producer_id` | Producer of the record. | Yes | String |
| `authentication.record.record_id` | ID of the record. | Yes | String |

### Search parameters, `GET /lock/audit/trace/executions/{trace_execution_id}`

| Field name | Screen label | Description | Mandatory | Field type |
|---|---|---|---|---|
| `trace_execution_id` | Execution ID | ID of the execution. In the URL path. | Yes | String |
| `execution_authority` | Execution Authority | Needed only when more than one authority uses the same ID (answer 409). | No | String |
| `start` | Not shown | Paging offset. | No | Integer, default 0 |
| `count` | Rows per page | Page size, 1 to 1000. | No | Integer, default 100 |

### Response field : `GET /lock/audit/trace/executions/{trace_execution_id}`


| Field name | Description | Mandatory | Field type | Shown in |
|---|---|---|---|---|
| `producer_id` | Stable ID of the producer that signed the record. | Yes | String | Producer column |
| `record_id` | ID of the signed record. | Yes | String | Record ID column |
| `assertion` | The full producer-signed assertion as parsed JSON. It is a re-emission: member order, spaces and number format can differ from what was received. | Yes | Object | Detail, JSON block |
| `assertion_raw` | The exact assertion text, byte for byte as received. Signature and digest are checked on this text. | Yes | String | Detail, "Copy raw assertion" |
| `content_digest` | Digest of the full signed assertion. | Yes | String, `sha256:<hex>` | Detail |
| `verification` | Signature check result. See Table 4. | Yes | Object | Signature column and detail |
| `ingestion` | Receipt chain position and flags. See Table 5. | Yes | Object | Receipt, Received At, Flags and detail |
 
#### Verification fields (`verification`)
 
| Field name | Description | Mandatory | Field type |
|---|---|---|---|
| `signature_valid` | `true` when the Ed25519 signature matched the registered key. | Yes | Boolean |
| `key_id` | `kid` of the key used. | No | String |
| `key_thumbprint` | RFC 7638 thumbprint of the key. Missing on records stored before it was kept. | No | String, `sha256:<hex>` |
| `key_authorized` | `true` when the key existed, was valid and not revoked at ingestion, was registered for the producer, and was allowed for the event kind. Missing on older records. | No | Boolean |
| `verified_at` | Time the check ran. | No | String, RFC 3339 UTC |
| `algorithm` | Signature algorithm, for example `Ed25519`. | No | String |
 
#### Ingestion fields (`ingestion`)
 
| Field name | Description | Mandatory | Field type |
|---|---|---|---|
| `receipt_sequence` | Position in the receipt chain of the domain. | Yes | Integer (64-bit) |
| `received_at` | Time Lock received the record. | Yes | String, RFC 3339 UTC |
| `prev_receipt_hash` | Hash of the previous receipt in the chain. | No | String, `sha256:<hex>` |
| `receipt_hash` | Hash of this receipt. | No | String, `sha256:<hex>` |
| `receipt_state` | `COMMITTED`, or `PENDING` while the claim is not settled. | No | String |
| `coverage_gap_flag` | `true` when the previous record of this producer chain is missing. | No | Boolean |
| `chain_link_failure_flag` | `true` when `prev_record_hash` does not match the previous record. | No | Boolean |
| `equivocation_flag` | `true` when another record already holds this producer-chain position. | No | Boolean |
| `late_flag` | `true` when the record arrived after `latenessThresholdSeconds`. | No | Boolean |
| `policy_mismatch_flag` | `true` when the record names a policy store release that this Lock node did not serve at the signing time (or within the grace period before it). | No | Boolean |
| `reserved_member_flag` | `true` when Lock ignored Lock-owned members that the producer put in its signed body, for example `trace.trust_tier`. | No | Boolean |
| `reserved_members` | First 32 paths of the ignored members. | No | List of String |



<img alt="Trace Executions" src="https://github.com/user-attachments/assets/f89e7ab9-c4d7-4c77-89ea-da48b5d559f0" />

<img alt="Trace Execution detail" src="https://github.com/user-attachments/assets/d6414ba6-9f44-4d2b-b3c6-057240bf25cb" />


## Trace Invocations

### Purpose

An invocation is one use of a capability on a resource, for example PublishReport on Report r-3. Lock tries to link each invocation to its decision, bootstrap and authentication records.

### Search parameters: `GET /lock/audit/trace/invocations`

| Field name | Screen label | Description | Mandatory | Field type |
|---|---|---|---|---|
| `resource_type` | Resource Type | Type of the resource. | Yes | String |
| `resource_id` | Resource ID | ID of the resource. | Yes | String |
| `from` | From | Start of the period. Inclusive. | Yes | String, RFC 3339 |
| `to` | To | End of the period. Exclusive. | Yes | String, RFC 3339 |
| `cursor` | Not shown | Cursor from the previous page. | No | String, opaque |
| `count` | Page size | Page size, 1 to `investigationMaxPageSize`. | No | Integer, default 100 |

### Response field : `GET /lock/audit/trace/invocations`

| Field name | Description | Mandatory | Field type | Shown in |
|---|---|---|---|---|
| `invocation_record` | Reference to the invocation record: `producer_id` and `record_id`. | Yes | Object (Table 11) | Detail |
| `invocation_record.producer_id` | Producer of the record. | Yes | String |
| `invocation_record.record_id` | ID of the record. | Yes | String |
| `invoked_at` | `signed_at` of the invocation record. | Yes | String, RFC 3339 UTC | Invoked At column |
| `action` | Action that was invoked, for example `PublishReport`. | No | String | Action column |
| `outcome` | Result of the invocation, for example `SUCCESS`. The model gives no fixed list. | No | String | Outcome column |
| `workload_id` | Workload that made the invocation. | No | String | Workload column |
| `trace_execution_id` | Execution the invocation belongs to. | No | String | Execution column |
| `execution_authority` | Authority of that execution. | No | String | Detail |
| `initiator` | Person who started the execution: `issuer` and `sub`. | No | Object (Table 12) | Initiator column and detail |
| `initiator.issuer` | Issuer of the identity. | Yes | String |
| `initiator.sub` | Subject at the issuer. | Yes | String |
| `decision` | Link to the decision record. | No | Object (Table 10) | Decision column |
| `decision.status` | `resolved`, `pending`, `conflict` or `removed`. | Yes | String, enum |
| `decision.reason` | Why the link is not resolved, for example `record_not_received`. Present when `status` is not `resolved`. | No | String |
| `decision.record` | Reference to the linked record. | No | Object (Table 11) |
| `decision.record.producer_id` | Producer of the record. | Yes | String |
| `decision.record.record_id` | ID of the record. | Yes | String |
| `bootstrap` | Link to the bootstrap record. | No | Object (Table 10) | Bootstrap column |
| `bootstrap.status` | `resolved`, `pending`, `conflict` or `removed`. | Yes | String, enum |
| `bootstrap.reason` | Why the link is not resolved, for example `record_not_received`. Present when `status` is not `resolved`. | No | String |
| `bootstrap.record` | Reference to the linked record. | No | Object (Table 11) |
| `bootstrap.record.producer_id` | Producer of the record. | Yes | String |
| `bootstrap.record.record_id` | ID of the record. | Yes | String |
| `authentication` | Link to the authentication record. | No | Object (Table 10) | Authentication column |
| `authentication.status` | `resolved`, `pending`, `conflict` or `removed`. | Yes | String, enum |
| `authentication.reason` | Why the link is not resolved, for example `record_not_received`. Present when `status` is not `resolved`. | No | String |
| `authentication.record` | Reference to the linked record. | No | Object (Table 11) |
| `authentication.record.producer_id` | Producer of the record. | Yes | String |
| `authentication.record.record_id` | ID of the record. | Yes | String |
| `findings` | The links that are not resolved. Each has `link` (`decision`, `bootstrap` or `authentication`), `status` and `reason`. | No | List of object | Detail, Findings table |

<img width="2720" height="3200" alt="Trace Invocations" src="https://github.com/user-attachments/assets/57635fd4-2fa2-4998-91a0-ca6abf2352e0" />
