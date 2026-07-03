## Policy Store Upload Page

We already have a feature to upload a new policy store to customize access control within Admin UI.

<img width="820" height="425" alt="image" src="https://github.com/user-attachments/assets/26d42c94-dee5-4b20-87b3-75848e23829d" />

******Endpoint Used:******

POST /api/v1/admin-ui/security/policyStore

```
Request body

{
  "description": "policy-store description",
  ""
}
```

## Policy Store History Page

After installation, Admin UI uses a default policy store to manage access control. Users can upload a new policy store to customize access control within Admin UI. When a new policy store is uploaded, Admin UI creates a backup of the currently active policy store on disk and then activates the newly uploaded policy store.

This page lists all policy stores that have been uploaded to Admin UI.

<img width="820" height="498" alt="image" src="https://github.com/user-attachments/assets/56370c73-c755-4df8-bd1a-20a12dfac598" />

## Edit a existing policy-store archive

Users can edit the currently used policy store archive by adding, modifying, or deleting policy files within the archive. After making the desired changes, they can download the updated policy store as a .cjar archive. The downloaded policy store can then be uploaded back to Admin UI to apply the updated access control policies. 

One idea is to save changes made to the currently active policy store archive directly to disk, eliminating the need to upload it again (subject to feasibility).

<img width="820" height="509" alt="image" src="https://github.com/user-attachments/assets/32450bd5-93fd-480f-8b55-b4756ee7cd91" />

## Audit of Policy Store upload

Whenever a policy store is uploaded or modified, an audit log entry will be created containing the user ID, policy store name, upload/modification timestamp, and the user-provided comments explaining the reason for the upload or modification.

## Supports alerting via webhooks

Users must be able to configure webhook call on uploading, editing or deleting any policy-store.
