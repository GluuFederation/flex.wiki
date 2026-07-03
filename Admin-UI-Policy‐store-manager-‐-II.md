<html><head></head><body><h1>Admin UI Policy Store</h1>
<h2>Overview</h2>
<p>After installation, Admin UI uses a <strong>default policy store</strong> to manage access control. This default
policy store is stored by the Flex installer in persistence and is automatically activated on first
boot. The Cedarling PDP embedded in the Admin UI browser app loads this policy store at login time
and uses it to evaluate every Read / Write / Delete permission check for the duration of the
session.</p>
<hr>
<h2>Database Schema</h2>
<p>All policy stores are persisted in the <code>adminUIPolicyStore</code> table:</p>
<pre><code class="language-sql">-- Table to store Admin UI policy stores
CREATE TABLE adminUIPolicyStore (
    doc_id       varchar(64)  NULL,   -- Auto-generated unique document ID
    objectclass  varchar(48)  NULL,
    dn           varchar(128) NULL,
    inum         varchar(64)  NULL,   -- Policy Store ID
    displayname  varchar(128) NULL,   -- Policy Store name
    description  varchar(768) NULL,   -- Policy Store description
    document     text         NULL,   -- Policy store byte-array encoded as string
    creationdate timestamp    NULL,   -- Policy store creation date
    jansLastUpd  timestamp    NULL,   -- Policy store last updated date
    jansStatus   varchar(16)  NULL    -- Either 'active' or 'inactive'
);
</code></pre>
<h3>Sample Default Policy Store Entry</h3>

Column | Value
-- | --
doc_id | 3983c975-ff18-4bee-9430-0a44ad6b8a5f
objectclass | adminUIPolicyStore
dn | inum=3983c975-ff18-4bee-9430-0a44ad6b8a5f,ou=adminUIPolicyStore,ou=admin-ui,o=jans
inum | 3983c975-ff18-4bee-9430-0a44ad6b8a5f
description | Default Admin UI Policy Store
document | UEsDBBQAAAAAAPdcylwAAAAAAAAAAAAAAAAJAAAAZW50aXRpZXMvUEsDBBQAAAAAAPd...
creationdate | 2026-07-03 09:58:37.204
jansLastUpd | (empty on first creation)
jansStatus | active

</body></html><html><head></head><body><h1>Admin UI Policy Store</h1>
<h2>Overview</h2>
<p>After installation, Admin UI uses a <strong>default policy store</strong> to manage access control. This default
policy store is stored by the Flex installer in persistence and is automatically activated on first
boot. The Cedarling PDP embedded in the Admin UI browser app loads this policy store at login time
and uses it to evaluate every Read / Write / Delete permission check for the duration of the
session.</p>
<hr>
<h2>Database Schema</h2>
<p>All policy stores are persisted in the <code>adminUIPolicyStore</code> table:</p>
<pre><code class="language-sql">-- Table to store Admin UI policy stores
CREATE TABLE adminUIPolicyStore (
    doc_id       varchar(64)  NULL,   -- Auto-generated unique document ID
    objectclass  varchar(48)  NULL,
    dn           varchar(128) NULL,
    inum         varchar(64)  NULL,   -- Policy Store ID
    displayname  varchar(128) NULL,   -- Policy Store name
    description  varchar(768) NULL,   -- Policy Store description
    document     text         NULL,   -- Policy store byte-array encoded as string
    creationdate timestamp    NULL,   -- Policy store creation date
    jansLastUpd  timestamp    NULL,   -- Policy store last updated date
    jansStatus   varchar(16)  NULL    -- Either 'active' or 'inactive'
);
</code></pre>
<h3>Sample Default Policy Store Entry</h3>

Column | Value
-- | --
doc_id | 3983c975-ff18-4bee-9430-0a44ad6b8a5f
objectclass | adminUIPolicyStore
dn | inum=3983c975-ff18-4bee-9430-0a44ad6b8a5f,ou=adminUIPolicyStore,ou=admin-ui,o=jans
inum | 3983c975-ff18-4bee-9430-0a44ad6b8a5f
description | Default Admin UI Policy Store
document | UEsDBBQAAAAAAPdcylwAAAAAAAAAAAAAAAAJAAAAZW50aXRpZXMvUEsDBBQAAAAAAPd...
creationdate | 2026-07-03 09:58:37.204
jansLastUpd | (empty on first creation)
jansStatus | active

</body></html>