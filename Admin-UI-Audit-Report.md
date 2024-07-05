# Audit Table

The audit data from actions on the Admin UI screens will be stored in the following table.

**Table Name** : audit

|Field Name|Type|
|----------|----|
|http_headers|String (JSON Array)|
|username|String|
|client_id|String|
|resource_called (rest URL called)|String|
|http_method|String (GET/POST/PUT/DELETE)|
|audit_comments|String|
|request_payload|String (JSON)|
|response_body|String (JSON)|
|response_http_code|String|
|status|String (success/failed)|
|event_time|timestamp|