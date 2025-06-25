We will be using TBAC control in Admin UI. The application will include the bootstrap.json and policy-store.json file.

bootstrap.json
```
{
  "CEDARLING_APPLICATION_NAME": "Gluu Flex Admin UI",
  "CEDARLING_AUDIT_HEALTH_INTERVAL": 0,
  "CEDARLING_AUDIT_TELEMETRY_INTERVAL": 0,
  "CEDARLING_DYNAMIC_CONFIGURATION": "disabled",
  "CEDARLING_ID_TOKEN_TRUST_MODE": "strict",
  "CEDARLING_JWT_SIGNATURE_ALGORITHMS_SUPPORTED": [
    "HS256",
    "RS256"
  ],
  "CEDARLING_JWT_SIG_VALIDATION": "disabled",
  "CEDARLING_JWT_STATUS_VALIDATION": "disabled",
  "CEDARLING_LISTEN_SSE": "disabled",
  "CEDARLING_LOCAL_JWKS": null,
  "CEDARLING_LOCAL_POLICY_STORE": null,
  "CEDARLING_LOCK": "disabled",
  "CEDARLING_LOCK_MASTER_CONFIGURATION_URI": null,
  "CEDARLING_LOCK_SSA_JWT": null,
  "CEDARLING_LOG_LEVEL": "DEBUG",
  "CEDARLING_LOG_TTL": 120,
  "CEDARLING_LOG_TYPE": "memory",
  "CEDARLING_POLICY_STORE_ID": "cdeb4b635459898300a5893589a76b726e202dcb5a86",
  "CEDARLING_POLICY_STORE_LOCAL": "",
  "CEDARLING_PRINCIPAL_BOOLEAN_OPERATION": {
    "===": [
      {
        "var": "Jans::User"
      },
      "ALLOW"
    ]
  },
  "CEDARLING_USER_AUTHZ": "enabled",
  "CEDARLING_WORKLOAD_AUTHZ": "disabled"
}
```

The administrator can map the Admin UI Role with one or more Permission(s) using the Role-Permission Mapping page. The Role mapped with Permissions can be then assigned to the user to allow access to the corresponding operations of the GUI.

<img width="1424" alt="image" src="https://github.com/user-attachments/assets/dfe1e951-70d5-4bcc-8cf5-7de4f50a524e" />

Based on this data Admin UI will create policy-store 