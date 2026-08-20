# Admin UI Policy Store
 
## Overview
 
After installation, Admin UI uses a **default policy store** to manage access control. This default
policy store is stored by the Flex installer in persistence and is automatically activated on first
boot. The Cedarling PDP embedded in the Admin UI browser app loads this policy store at login time
and uses it to evaluate every Read / Write / Delete permission check for the duration of the
session.
 
---
 
## Database Schema
 
All policy stores are persisted in the `adminUIPolicyStore` table:
 
```sql
-- Table to store Admin UI policy stores
CREATE TABLE "adminUIPolicyStore" (
    doc_id       varchar(64)  NOT NULL,   -- Auto-generated unique document ID
    "objectClass"  varchar(48)  NULL,
    dn           varchar(128) NULL,
    inum         varchar(64)  NULL,   -- Policy Store ID
    displayname  varchar(128) NULL,   -- Policy Store name
    description  varchar(768) NULL,   -- Policy Store description
    document     text         NULL,   -- Policy store byte-array encoded as string
    "jansUsrDN"    varchar(128) NULL,   -- Uploaded by
    "creationDate" timestamp    NULL,   -- Policy store creation date
    "jansLastUpd"  timestamp    NULL,   -- Policy store last updated date
    "jansStatus"   varchar(16)  NULL    -- Either 'active' or 'inactive'
);

```
 
### Sample Default Policy Store Entry
 
| Column | Value |
|--------|-------|
| `doc_id` | `3983c975-ff18-4bee-9430-0a44ad6b8a5f` |
| `objectclass` | `adminUIPolicyStore` |
| `dn` | `inum=3983c975-ff18-4bee-9430-0a44ad6b8a5f,ou=adminUIPolicyStore,ou=admin-ui,o=jans` |
| `inum` | `3983c975-ff18-4bee-9430-0a44ad6b8a5f` |
| `displayname` | `ps-1` |
| `description` | `Default Admin UI Policy Store` |
| `document` | `UEsDBBQAAAAAAPdcylwAAAAAAAAAAAAAAAAJAAAAZW50aXRpZXMvUEsDBBQAAAAAAPd...` |
| `creationdate` | `2026-07-03 09:58:37.204` |
| `jansLastUpd` | *(empty on first creation)* |
| `jansStatus` | `active` |
| `jansUsrDN` | `inum=f7f332c2-5422-4e9d-a59e-6e92bfa4ca9b,ou=people,o=jans` |
 
> **Note:** The `document` column holds the `.cjar` archive content as a Base64-encoded string.
> One and only one row must always have `jansStatus = 'active'` at any given time.
 
---
 
## Retrieving Policy Stores
 
The following REST endpoints are available to query policy stores:
 
```
GET /api/v1/admin-ui/security/policyStore
```
Returns all policy stores regardless of status.
 
```
GET /api/v1/admin-ui/security/policyStore/{status}
```
Filters by status. Accepted values: `active`, `inactive`.
 
```
GET /api/v1/admin-ui/security/policyStore/{policyStoreId}
```
Returns a single policy store by its ID (`inum`).
 
---
 
## Uploading a New Policy Store
 
Users can upload a new policy store through the **Cedarling Configuration** screen, accessible
via **Security → Cedarling** in the left navigation menu.
 
On upload, the backend:
- Validates the file is a well-formed `.cjar` archive.
- Parses the Cedar policies to extract roles and role-to-scope mappings.
- Create a new Policy-Store record and stores the archive content (Base64-encoded) in the `document` column.
- Sets `jansStatus` of the new record to `inactive` (the administrator must explicitly activate it).

<img width="738" height="579" alt="image" src="https://github.com/user-attachments/assets/b528300d-615c-4dcf-96db-1782e997280c" />

**API endpoint:**
 
```
POST /api/v1/admin-ui/security/policyStore
```
 
---
 
## Browsing Policy Stores
 
All uploaded policy stores, along with their upload date, status, and comments, are visible on the
**Policy Store History** page under **Security → Cedarling**.
 
<img width="1470" height="500" alt="image" src="https://github.com/user-attachments/assets/2eee41e1-2e64-4935-a7a6-d53be6510262" />

Each row in the table shows:
 
| Column | Description |
|--------|-------------|
| Filename | Auto-generated timestamped `.cjar` filename |
| Status | `active` (currently in use) or `backup` |
| Uploaded | Date and time the store was uploaded |
| Size | Archive size |
| By | The user who uploaded the store |
| Comments | Free-text notes entered at upload time |
 
Available actions per row:
 
| Action | Description |
|--------|-------------|
| Open | Browse the archive directory tree and view / edit individual files |
| Set active | Activate this store (deactivates the currently active one) |
| Download | Download the `.cjar` file |
| Delete | Permanently remove the store (not available on the active store) |
 
---
 
## Activating and Deactivating a Policy Store
 
Exactly **one** policy store must always be active in Admin UI. The system enforces this constraint:
 
- A user **cannot** mark all policy stores as inactive simultaneously.
- To activate a new policy store, the currently active store is automatically set to `inactive`.
- The active policy store is the one loaded by Cedarling at the start of each browser session.
To activate a policy store, click the **Set active** button (▶) on the desired row in the Policy
Store History page. A confirmation prompt will appear before the change is applied.
 
**API endpoint:**
 
```
PUT /api/v1/admin-ui/security/policyStore/{policyStoreId}
```
 
Request body should include the updated `jansStatus` value (`active` or `inactive`).
 
---
 
## Editing a Policy Store Archive
 
Users can inspect and modify the contents of any policy store directly in the browser using the
**Archive Explorer**, opened by clicking the **Open** button on any row in the Policy Store History
page.
 
 
<img width="1470" height="674" alt="image" src="https://github.com/user-attachments/assets/21772203-9bad-4ef3-bb3e-09fb74e6cfa3" />

The explorer provides a split-pane view:
 
- **Left pane** — directory tree showing all files and folders inside the `.cjar` archive.
  Unsaved changes are indicated with an amber dot (●) next to the filename.
- **Right pane** — file content viewer with an **Edit / Save** toggle. The editor supports all
  text-based file types present in the archive (`.cedar` policy files, `.json` configuration
  files, `MANIFEST.MF`, etc.).
**Available operations inside the archive:**
 
| Operation | How |
|-----------|-----|
| View a file | Click any filename in the tree |
| Edit a file | Click **Edit**, make changes, click **Save** |
| Discard edits | Click **Discard** before saving |
| Add a new file | Click **Add file**, enter the path (e.g. `policies/new-policy.cedar`), click **Create** |
| Delete a file | Select the file, click the trash icon, confirm |
| Download modified archive | Click **Download** in the toolbar |
 
> All edits are held in browser memory. Click **Download** to export the modified `.cjar` file.
> The downloaded archive can then be uploaded back to Admin UI and activated if required.
 
**API endpoint to upload the modified archive back:**
 
```
POST /api/v1/admin-ui/security/policyStore
```
 
---
 
## Deleting a Policy Store
 
Any policy store with status `inactive` can be permanently deleted from the Policy Store History
page by clicking the **Delete** (🗑) button. A confirmation prompt is shown before deletion.
 
> The currently **active** policy store cannot be deleted. Activate a different store first, then
> delete the former active store if needed.
 
**API endpoint:**
 
```
DELETE /api/v1/admin-ui/security/policyStore/{policyStoreId}
```
 
---
 
## API Summary
 
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/admin-ui/security/policyStore` | List all policy stores |
| `GET` | `/api/v1/admin-ui/security/policyStore/{status}` | List by status (`active` / `inactive`) |
| `GET` | `/api/v1/admin-ui/security/policyStore/{policyStoreId}` | Get a single policy store by ID |
| `POST` | `/api/v1/admin-ui/security/policyStore` | Upload a new policy store |
| `PUT` | `/api/v1/admin-ui/security/policyStore/{policyStoreId}` | Activate or deactivate a policy store |
| `DELETE` | `/api/v1/admin-ui/security/policyStore/{policyStoreId}` | Delete a policy store |

## Audit of Policy Store upload

Whenever a policy store is uploaded or modified, an audit log entry will be created containing the user ID, policy store name, upload/ edit/ delete timestamp, and the user-provided comments explaining the reason for the upload or modification.

The exiting audit log module will be used to register an audit log from admin-ui.

## Supports alerting via webhooks

Users must be able to configure webhook call on uploading, editing or deleting any policy-store.

The exiting Weekhooks module will be used for this.