We will maintain following resource:scopes mapping in `adminui_resource_scopes_mapping` table in database.

#### adminui_resource_scopes_mapping

| resource| access_type| scope|
|--------|------------|-----------|
|user_claims|READ|https://jans.io/oauth/config/attributes.readonly|
|user_claims|WRITE|https://jans.io/oauth/config/attributes.write|
|user_claims|DELETE|https://jans.io/oauth/config/attributes.delete|
|scopes|READ|https://jans.io/oauth/config/scopes.readonly|
|scopes|WRITE|https://jans.io/oauth/config/scopes.write|
|scopes|DELETE|https://jans.io/oauth/config/scopes.delete|
|scripts|READ|https://jans.io/oauth/config/scripts.readonly|
|scripts|WRITE|https://jans.io/oauth/config/scripts.write|
|scripts|DELETE|https://jans.io/oauth/config/scripts.delete|
|smtp|READ|https://jans.io/oauth/config/smtp.readonly|
|smtp|WRITE|https://jans.io/oauth/config/smtp.write|
|clients|READ|https://jans.io/oauth/config/openid/clients.readonly|
|clients|WRITE|https://jans.io/oauth/config/openid/clients.write|
|clients|DELETE|https://jans.io/oauth/config/openid/clients.delete|
|dashboard|READ|https://jans.io/oauth/config/openid/dashboard.readonly|
|dashboard|WRITE|https://jans.io/oauth/config/openid/dashboard.write|
|dashboard|DELETE|https://jans.io/oauth/config/openid/dashboard.delete|


Now, suppose we have following below policies in policy-store, we will write logic in Update_token script of admin-ui : 

1. Get all the policies by role (e.g. `auditor`) 
2. Get the actions and resources other those policies. Here in the below example the actions of first policy are READ, WRITE, DELETE and resource is `dashboard`. 
3. The update_token script will refer `adminui_resource_scopes_mapping` table and pull the scopes matching with READ, WRITE, DELETE actions and `dashboard` resource and add those in access_token.
4. In this way the script will add all the scopes into the access_token, matching with actions and resource of each and every policy in policy-store.

<details>

 <summary>Policies</summary>

```
permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read", Gluu::Action::"Write", Gluu::Action::"Delete"],
  resource is Gluu::Flex::AdminUI::dashboard
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read", Gluu::Action::"Write", Gluu::Action::"Delete"],
  resource is Gluu::Flex::AdminUI::health
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::license
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::mau
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::settings
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::webhooks
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::assets
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Action::"Read"],
  resource is Gluu::Flex::AdminUI::auditlogs
);
```
</details>

<details>

 <summary>DB scripts of **adminui_resource_scopes_mapping** table</summary>

```
-- Create the table
CREATE TABLE adminui_resource_scopes_mapping (
id SERIAL PRIMARY KEY,
resource VARCHAR(100) NOT NULL,
access_type VARCHAR(20) NOT NULL,
scopes TEXT[] NOT NULL
);

-- Create an index on resource and access_type for faster lookups
CREATE INDEX idx_adminui_resource_access_type
ON adminui_resource_scopes_mapping (resource, access_type);

-- Insert the records
INSERT INTO adminui_resource_scopes_mapping (resource, access_type, scopes) VALUES
('dashboard', 'READ', ARRAY[
'https://jans.io/oauth/config/stats.readonly',
'jans_stat',
'https://jans.io/oauth/config/data.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('license', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/license.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('license', 'WRITE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/license.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('mau', 'READ', ARRAY[
'https://jans.io/oauth/config/stats.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('settings', 'READ', ARRAY[
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('settings', 'WRITE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/properties.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('webhooks', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('webhooks', 'WRITE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('webhooks', 'DELETE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('assets', 'READ', ARRAY[
'https://jans.io/oauth/config/jans_asset-read',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('assets', 'WRITE', ARRAY[
'https://jans.io/oauth/config/jans_asset-write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('assets', 'DELETE', ARRAY[
'https://jans.io/oauth/config/jans_asset-delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('audit_logs', 'READ', ARRAY[
'https://jans.io/oauth/config/logging.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('clients', 'READ', ARRAY[
'https://jans.io/oauth/config/openid/clients.readonly',
'https://jans.io/oauth/config/scopes.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('clients', 'READ', ARRAY[
'https://jans.io/oauth/config/openid/clients.readonly',
'https://jans.io/oauth/config/scopes.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('clients', 'WRITE', ARRAY[
'https://jans.io/oauth/config/openid/clients.write',
'https://jans.io/oauth/config/scopes.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('clients', 'DELETE', ARRAY[
'https://jans.io/oauth/config/openid/clients.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scopes', 'READ', ARRAY[
'https://jans.io/oauth/config/scopes.readonly',
'https://jans.io/oauth/config/attributes.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scopes', 'WRITE', ARRAY[
'https://jans.io/oauth/config/scopes.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scopes', 'DELETE', ARRAY[
'https://jans.io/oauth/config/scopes.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('keys', 'READ', ARRAY[
'https://jans.io/oauth/config/jwks.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authentication_server_configuration', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/config/acrs.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authentication_server_configuration', 'WRITE', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/properties.write',
'https://jans.io/oauth/config/acrs.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('logging', 'READ', ARRAY[
'https://jans.io/oauth/config/logging.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('logging', 'WRITE', ARRAY[
'https://jans.io/oauth/config/logging.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authentication', 'READ', ARRAY[
'https://jans.io/oauth/config/database/ldap.readonly',
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/config/acrs.readonly',
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/config/agama.readonly',
'https://jans.io/oauth/config/agama-repo.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('authentication', 'WRITE', ARRAY[
'https://jans.io/oauth/config/database/ldap.write',
'https://jans.io/oauth/jans-auth-server/config/properties.write',
'https://jans.io/oauth/config/agama.write',
'https://jans.io/oauth/config/agama-repo.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('config_api_configuration', 'READ', ARRAY[
'https://jans.io/oauth/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('config_api_configuration', 'WRITE', ARRAY[
'https://jans.io/oauth/config/properties.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('session', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/session.readonly',
'revoke_session',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('session', 'DELETE', ARRAY[
'https://jans.io/oauth/jans-auth-server/session.delete',
'revoke_session',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('users', 'READ', ARRAY[
'ttps://jans.io/oauth/config/user.readonly',
'https://jans.io/oauth/config/attributes.readonly',
'https://jans.io/oauth/jans-auth-server/config/properties.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('users', 'WRITE', ARRAY[
'ttps://jans.io/oauth/config/user.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('users', 'DELETE', ARRAY[
'ttps://jans.io/oauth/config/user.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scripts', 'READ', ARRAY[
'https://jans.io/oauth/config/scripts.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scripts', 'WRITE', ARRAY[
'https://jans.io/oauth/config/scripts.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scripts', 'DELETE', ARRAY[
'https://jans.io/oauth/config/scripts.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('attributes', 'READ', ARRAY[
'https://jans.io/oauth/config/attributes.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('attributes', 'WRITE', ARRAY[
'https://jans.io/oauth/config/attributes.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('attributes', 'DELETE', ARRAY[
'https://jans.io/oauth/config/attributes.delete',
'https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('cache', 'READ', ARRAY[
'https://jans.io/oauth/config/cache.readonly'
]
),
('cache', 'WRITE', ARRAY[
'https://jans.io/oauth/config/cache.write'
]
),
('persistence', 'READ', ARRAY[
'https://jans.io/oauth/jans-auth-server/config/properties.readonly'
]
),
('smtp', 'READ', ARRAY[
'https://jans.io/oauth/config/smtp.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('smtp', 'WRITE', ARRAY[
'https://jans.io/oauth/config/smtp.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scim', 'READ', ARRAY[
'https://jans.io/scim/config.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('scim', 'WRITE', ARRAY[
'https://jans.io/scim/config.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('fido', 'READ', ARRAY[
'https://jans.io/oauth/config/fido2.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('fido', 'WRITE', ARRAY[
'https://jans.io/oauth/config/fido2.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('saml', 'READ', ARRAY[
'https://jans.io/oauth/config/saml-config.readonly',
'https://jans.io/oauth/config/saml.readonly',
'https://jans.io/idp/saml.readonly',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('saml', 'WRITE', ARRAY[
'https://jans.io/oauth/config/saml-config.write',
'https://jans.io/idp/saml.write',
'https://jans.io/oauth/config/saml.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('saml', 'jans_asset-delete', ARRAY[
'https://jans.io/idp/saml.delete',
'https://jans.io/oauth/config/saml.write',
'https://jans.io/oauth/jans-auth-server/config/adminui/logging.write'
]
),
('lock', 'READ', ARRAY[
'https://jans.io/oauth/lock-config.readonly',
'https://jans.io/oauth/lock/read-all',
'jans_stat',
'https://jans.io/oauth/lock/telemetry.readonly'
]
),
('lock', 'WRITE', ARRAY[
'https://jans.io/oauth/lock-config.write',
'https://jans.io/oauth/lock/telemetry.write',
'https://jans.io/oauth/lock/log.write',
'https://jans.io/oauth/lock/health.write'
]
);

```
</details>

<details>
<summary>Policy Store</summary>
https://raw.githubusercontent.com/duttarnab/cedarling_store/refs/heads/agama-lab-policy-designer/3cf98caf8e7fdb289c922ba9514118dcba716ce426ae.json
</details>

```
// Requires these dependencies:
//  - com.fasterxml.jackson.core:jackson-databind
//  - org.apache.commons:commons-text (optional, for StringEscapeUtils) but not required
//
// Example Maven coordinates:
// <dependency>
//   <groupId>com.fasterxml.jackson.core</groupId>
//   <artifactId>jackson-databind</artifactId>
//   <version>2.15.2</version>
// </dependency>

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.JsonNodeType;

import java.io.IOException;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.Base64;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

public class PolicyToScopeMapper {

    private static final ObjectMapper M = new ObjectMapper();

    // Pattern to find principals of the form Gluu::Flex::AdminUI::Role::<RoleName>
    // matches both with or without quotes
    private static final Pattern PRINCIPAL_PATTERN =
            Pattern.compile("Gluu::Flex::AdminUI::Role::([A-Za-z0-9_\\-]+)", Pattern.CASE_INSENSITIVE);

    /**
     * main entry point if you want to load policy-store from URL
     */
    public static Map<String, Set<String>> mapPrincipalsToScopesFromPolicyStoreUrl(String policyStoreUrl,
                                                                                  JsonNode resourcesJson)
            throws IOException {
        JsonNode root = M.readTree(new URL(policyStoreUrl));
        return mapPrincipalsToScopes(root, resourcesJson);
    }

    /**
     * Primary function that implements your described logic.
     *
     * @param policyStoreJson   root JSON of policy-store (the file you referenced)
     * @param resourcesJson     JSON array (or object containing array) produced from SQL -> the JSON you already have
     * @return map principal(lowercase) -> set of scopes/capabilities
     */
    public static Map<String, Set<String>> mapPrincipalsToScopes(JsonNode policyStoreJson, JsonNode resourcesJson) {
        // 1) Build fast lookup from resourcesJson: resource(lowercased) -> capabilities set
        Map<String, Set<String>> resourcesLookup = buildResourcesLookup(resourcesJson);

        // 2) Prepare result mapping
        Map<String, Set<String>> principalToScopes = new HashMap<>();

        // 3) Iterate over policy_stores array (defensive: could be top-level 'policy_stores' or 'policies' fields)
        JsonNode policyStoresNode = policyStoreJson.path("policy_stores");
        if (policyStoresNode.isMissingNode() || !policyStoresNode.isArray()) {
            // fallback: maybe root is a single policy store
            policyStoresNode = M.createArrayNode().add(policyStoreJson);
        }

        for (JsonNode policyStore : policyStoresNode) {
            // decode schema once (we may need it later in step 2)
            JsonNode decodedSchemaJson = decodeBase64NodeIfPresent(policyStore, "schema");

            // policies may be under policyStore.policies or root.policies
            JsonNode policiesArray = policyStore.path("policies");
            if (!policiesArray.isArray()) continue;

            for (JsonNode policy : policiesArray) {
                // policy_content is base64 encoded JSON according to your description
                JsonNode policyJson = decodeBase64NodeIfPresent(policy, "policy_content");
                if (policyJson == null || policyJson.isMissingNode()) continue;

                // extract principals from policy JSON (set)
                Set<String> principals = extractPrincipalsFromJson(policyJson);

                // extract resource string(s) for this policy
                // We will search for keys like "resource" or string values that look like resource names.
                Set<String> policyResources = extractResourceNamesFromPolicy(policyJson);

                // For each resource found, map to capabilities via resourcesLookup
                Set<String> aggregatedScopes = new HashSet<>();
                for (String res : policyResources) {
                    String key = res.toLowerCase(Locale.ROOT);
                    if (resourcesLookup.containsKey(key)) {
                        aggregatedScopes.addAll(resourcesLookup.get(key));
                    } else {
                        // Step 2: try to find the resource in decoded schema's entityTypes
                        if (decodedSchemaJson != null && !decodedSchemaJson.isMissingNode()) {
                            Set<String> entityTypes = findEntityTypesForResourceInSchema(decodedSchemaJson, res);
                            // for each entityType, try to find matching resource entries in resourcesLookup
                            for (String et : entityTypes) {
                                String etKey = et.toLowerCase(Locale.ROOT);
                                if (resourcesLookup.containsKey(etKey)) {
                                    aggregatedScopes.addAll(resourcesLookup.get(etKey));
                                }
                            }
                        }
                    }
                }

                // Map aggregatedScopes to each principal (sanitized to lowercase)
                for (String princ : principals) {
                    principalToScopes.computeIfAbsent(princ, k -> new HashSet<>()).addAll(aggregatedScopes);
                }
            }
        }

        return principalToScopes;
    }

    /* ----------------- Helper utilities ----------------- */

    /**
     * Build a map: resourceNameLowercased -> set of capability strings
     * resourcesJson is expected to be an array of objects like:
     * { "resource": "dashboard", "access_type": "READ", "capabilities": [...] }
     *
     * If the JSON shape is different (e.g., wrapped inside an object), pass the array node (resourcesJson.path("data"))
     */
    private static Map<String, Set<String>> buildResourcesLookup(JsonNode resourcesJson) {
        Map<String, Set<String>> lookup = new HashMap<>();
        if (resourcesJson == null || resourcesJson.isMissingNode()) return lookup;

        Iterable<JsonNode> nodes;
        if (resourcesJson.isArray()) {
            nodes = resourcesJson;
        } else {
            // try to find an array inside
            JsonNode arr = resourcesJson.path("resources");
            if (arr.isArray()) nodes = arr;
            else return lookup;
        }

        for (JsonNode entry : nodes) {
            String resource = null;
            if (entry.has("resource")) resource = entry.get("resource").asText();
            else if (entry.has("name")) resource = entry.get("name").asText();

            if (resource == null) continue;
            String resourceKey = resource.toLowerCase(Locale.ROOT);

            // capabilities could be in "capabilities" or "capability" or similar
            Set<String> caps = new HashSet<>();
            JsonNode capsNode = entry.path("capabilities");
            if (!capsNode.isArray()) capsNode = entry.path("capability"); // fallback

            if (capsNode.isArray()) {
                for (JsonNode c : capsNode) {
                    if (c.isTextual()) caps.add(c.asText());
                }
            }

            // If already present, union the capabilities
            lookup.compute(resourceKey, (k, v) -> {
                if (v == null) return caps;
                v.addAll(caps);
                return v;
            });
        }
        return lookup;
    }

    /**
     * Decode base64 from a node's field if present and parse as JSON. Return null if decoding/parsing fails or missing.
     */
    private static JsonNode decodeBase64NodeIfPresent(JsonNode parent, String fieldName) {
        JsonNode node = parent.path(fieldName);
        if (node.isMissingNode() || node.isNull()) return null;
        String b64 = node.asText("");
        if (b64.isEmpty()) return null;
        try {
            byte[] decoded = Base64.getDecoder().decode(b64);
            return M.readTree(new String(decoded, StandardCharsets.UTF_8));
        } catch (IllegalArgumentException | IOException e) {
            // not valid base64 or not JSON — return null to be defensive
            return null;
        }
    }

    /**
     * Extract principal names by scanning all string values inside the JSON for the known prefix pattern.
     * Returns sanitized principals: remove prefix and convert to lowercase.
     */
    private static Set<String> extractPrincipalsFromJson(JsonNode json) {
        Set<String> results = new HashSet<>();
        // Walk the JSON and inspect textual nodes
        scanForPrincipals(json, results);
        return results.stream()
                .map(p -> p.replaceAll("^\"|\"$", "")) // remove double quotes if any
                .map(p -> p.toLowerCase(Locale.ROOT))
                .collect(Collectors.toSet());
    }

    private static void scanForPrincipals(JsonNode node, Set<String> out) {
        if (node == null) return;
        if (node.getNodeType() == JsonNodeType.STRING) {
            String txt = node.asText();
            Matcher m = PRINCIPAL_PATTERN.matcher(txt);
            while (m.find()) {
                String role = m.group(1);
                out.add(role);
            }
        } else if (node.isContainerNode()) {
            node.elements().forEachRemaining(child -> scanForPrincipals(child, out));
            node.fields().forEachRemaining(f -> scanForPrincipals(f.getValue(), out));
        }
    }

    /**
     * Extract candidate resource names from policy JSON. We try:
     *  - Look for a "resource" key
     *  - Look for "resources" array of strings
     *  - Collect any textual fields that look like a resource (fallback)
     */
    private static Set<String> extractResourceNamesFromPolicy(JsonNode policyJson) {
        Set<String> res = new HashSet<>();
        if (policyJson.has("resource") && policyJson.get("resource").isTextual()) {
            res.add(policyJson.get("resource").asText());
        }
        if (policyJson.has("resources") && policyJson.get("resources").isArray()) {
            for (JsonNode r : policyJson.get("resources")) {
                if (r.isTextual()) res.add(r.asText());
            }
        }

        // fallback: scan for string tokens that do not contain spaces and are reasonably short
        // (avoid picking up long URLs)
        scanForPotentialResourceStrings(policyJson, res);

        return res.stream().filter(Objects::nonNull).collect(Collectors.toSet());
    }

    private static void scanForPotentialResourceStrings(JsonNode node, Set<String> out) {
        if (node == null) return;
        if (node.getNodeType() == JsonNodeType.STRING) {
            String txt = node.asText().trim();
            if (txt.length() > 0 && txt.length() < 128 && !txt.contains("http") && txt.matches("^[A-Za-z0-9_\\-:]+$")) {
                out.add(txt);
            }
        } else if (node.isContainerNode()) {
            node.elements().forEachRemaining(child -> scanForPotentialResourceStrings(child, out));
            node.fields().forEachRemaining(f -> scanForPotentialResourceStrings(f.getValue(), out));
        }
    }

    /**
     * Given decoded schema JSON (policy-store schema) find entityTypes that correspond
     * to the requested resource name. We match case-insensitive against:
     *   - entityType name itself
     *   - entityType.memberOfTypes array contains the resource name
     *
     * Looks under: Gluu::Flex::AdminUI::Resources.entityTypes
     */
    private static Set<String> findEntityTypesForResourceInSchema(JsonNode schemaJson, String resourceName) {
        Set<String> matches = new HashSet<>();
        if (resourceName == null) return matches;
        String target = resourceName.toLowerCase(Locale.ROOT);

        // descend to Gluu::Flex::AdminUI::Resources.entityTypes if present (defensive)
        JsonNode node = schemaJson;
        // attempt direct navigation if structure uses these nested keys
        // it's possible the schema JSON is an object with these keys; try both approaches:
        // 1) direct path: schema["Gluu::Flex::AdminUI::Resources"]["entityTypes"]
        JsonNode resourcesNode = node.path("Gluu::Flex::AdminUI::Resources");
        if (resourcesNode.isMissingNode()) {
            // try flat scanning for "entityTypes"
            resourcesNode = searchNodeByFieldName(node, "entityTypes");
        }

        if (resourcesNode != null && resourcesNode.has("entityTypes")) {
            JsonNode entityTypes = resourcesNode.get("entityTypes");
            if (entityTypes.isObject()) {
                entityTypes.fields().forEachRemaining(entry -> {
                    String etName = entry.getKey();
                    JsonNode etNode = entry.getValue();
                    // match entity type name or its memberOfTypes
                    if (etName != null && etName.equalsIgnoreCase(resourceName)) {
                        matches.add(etName);
                    }
                    JsonNode memberOf = etNode.path("memberOfTypes");
                    if (memberOf.isArray()) {
                        for (JsonNode m : memberOf) {
                            if (m.isTextual() && m.asText().equalsIgnoreCase(resourceName)) {
                                matches.add(etName);
                            }
                        }
                    }
                });
            } else if (entityTypes.isArray()) {
                // in some schemas entityTypes might be an array with objects that have name/memberOfTypes
                for (JsonNode etNode : entityTypes) {
                    String etName = etNode.path("name").asText(null);
                    if (etName != null && etName.equalsIgnoreCase(resourceName)) matches.add(etName);
                    JsonNode memberOf = etNode.path("memberOfTypes");
                    if (memberOf.isArray()) {
                        for (JsonNode m : memberOf) {
                            if (m.isTextual() && m.asText().equalsIgnoreCase(resourceName)) {
                                if (etName != null) matches.add(etName);
                            }
                        }
                    }
                }
            }
        }

        return matches;
    }

    /**
     * Utility: recursively search JSON tree for first node that has the given field name
     */
    private static JsonNode searchNodeByFieldName(JsonNode root, String fieldName) {
        if (root == null) return null;
        if (root.has(fieldName)) return root;
        if (root.isContainerNode()) {
            for (JsonNode child : root) {
                JsonNode found = searchNodeByFieldName(child, fieldName);
                if (found != null) return found;
            }
        }
        return null;
    }
}

```