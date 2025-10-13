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

 <summary>Sample Policies</summary>

```
@id("AdminCanAccessAllResourceGropedUnderAdmin")
permit (
  principal in Gluu::Flex::AdminUI::Role::"admin",
  action in [Gluu::Flex::AdminUI::Action::"read",
  Gluu::Flex::AdminUI::Action::"write",
  Gluu::Flex::AdminUI::Action::"delete"],
  resource is Gluu::Flex::AdminUI::Resources::Admin
);


permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read", Gluu::Flex::AdminUI::Action::"Write", Gluu::Flex::AdminUI::Action::"Delete"],
  resource is Gluu::Flex::AdminUI::Resources::dashboard
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read", Gluu::Flex::AdminUI::Action::"Write", Gluu::Flex::AdminUI::Action::"Delete"],
  resource is Gluu::Flex::AdminUI::Resources::health
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::license
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::mau
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::settings
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::webhooks
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::assets
);

permit(
  principal in Gluu::Flex::AdminUI::Role::"auditor",
  action in [Gluu::Flex::AdminUI::Action::"Read"],
  resource is Gluu::Flex::AdminUI::Resources::auditlogs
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

<details>
<summary>Code to create role-to-scopes mapping from policy-store</summary>

```

package io.jans;


import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ArrayNode;

import java.io.IOException;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.Base64;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

/**
 * Maps principals found inside policy-store policies to capabilities (scopes) derived from SQL JSON.
 *
 * Key functionalities:
 * - Decodes base64 policy_content for each policy
 * - Extracts principals matching pattern Gluu::Flex::AdminUI::Role::...
 * - Maps resources in policy to capabilities using resourcesJson
 * - Falls back to schema decoding when resources are not directly found
 *
 * Returns: Map<principal, Set<capabilities>>
 */
public final class PolicyToScopeMapper2 {

    // Constants
    private static final ObjectMapper MAPPER = new ObjectMapper();
    private static final Locale DEFAULT_LOCALE = Locale.ROOT;

    // Regex patterns for parsing Cedar DSL
    private static final Pattern PRINCIPAL_PATTERN =
            Pattern.compile("Gluu::Flex::AdminUI::Role::\"([A-Za-z0-9_\\-\\.]+)");
    private static final Pattern RESOURCE_ASSIGNMENT_PATTERN =
            Pattern.compile("resource\\s*(?:==|in|is)\\s*([^;\\n]+)");
    private static final Pattern SINGLE_ACTION_PATTERN =
            Pattern.compile("action\\s*==\\s*([^;\\n]+)");
    private static final Pattern MULTI_ACTION_PATTERN =
            Pattern.compile("action\\s*in\\s*\\[([^\\]]+)\\]");

    private PolicyToScopeMapper2() {
        // Utility class - prevent instantiation
    }

    /**
     * Main entry point for mapping principals to scopes.
     *
     * @param policyStoreJson Root JSON containing policy_stores array
     * @param resourcesJson JSON array from SQL with resource and capabilities arrays
     * @return Map of principal (sanitized lowercase) to set of capabilities
     */
    public static Map<String, Set<String>> mapPrincipalsToScopes(JsonNode policyStoreJson, JsonNode resourcesJson) {
        Map<String, Set<String>> resourceToCaps = buildResourceToCapabilities(resourcesJson);
        Set<String> allResourceKeys = resourceToCaps.keySet();
        Map<String, Set<String>> principalToScopes = new HashMap<>();

        ArrayNode policyStores = getPolicyStoresArray(policyStoreJson);

        for (JsonNode policyStore : policyStores) {
            ArrayNode policies = getArrayNode(policyStore, "policies");
            if (policies == null) continue;

            for (JsonNode policy : policies) {
                processPolicy(policy, policyStore, resourceToCaps, allResourceKeys, principalToScopes);
            }
        }

        return principalToScopes;
    }

    /**
     * Processes a single policy to extract principals and map them to scopes.
     */
    private static void processPolicy(JsonNode policy, JsonNode policyStore,
                                      Map<String, Set<String>> resourceToCaps,
                                      Set<String> allResourceKeys,
                                      Map<String, Set<String>> principalToScopes) {
        String cedarDsl = decodeBase64ToString(policy, "policy_content");
        if (cedarDsl == null) return;

        Set<String> principals = extractPrincipalsFromCedarDsl(cedarDsl);
        if (principals.isEmpty()) return;

        JsonNode schemaNode = decodeBase64ToJson(policyStore, "schema");
        Set<String> policyResources = extractResourceActionPairs(cedarDsl, schemaNode);
        Set<String> aggregatedScopes = aggregateScopes(policyResources, resourceToCaps, allResourceKeys);

        // Attach scopes to principals
        for (String principal : principals) {
            principalToScopes.computeIfAbsent(principal, k -> new HashSet<>()).addAll(aggregatedScopes);
        }
    }

    /**
     * Aggregates scopes from policy resources using direct matching and schema fallback.
     */
    private static Set<String> aggregateScopes(Set<String> policyResources,
                                               Map<String, Set<String>> resourceToCaps,
                                               Set<String> allResourceKeys) {
        Set<String> aggregatedScopes = new HashSet<>();

        for (String rawResource : policyResources) {
            if (rawResource == null || rawResource.isEmpty()) continue;

            String resourceKey = rawResource.toLowerCase(DEFAULT_LOCALE);
            findAndAddScopes(resourceKey, resourceToCaps, allResourceKeys, aggregatedScopes);
        }

        return aggregatedScopes;
    }

    /**
     * Finds scopes for a resource key and adds them to the aggregated set.
     */
    private static void findAndAddScopes(String resourceKey,
                                         Map<String, Set<String>> resourceToCaps,
                                         Set<String> allResourceKeys,
                                         Set<String> aggregatedScopes) {
        // Direct match
        if (resourceToCaps.containsKey(resourceKey)) {
            aggregatedScopes.addAll(resourceToCaps.get(resourceKey));
            return;
        }

        // Case-insensitive match
        allResourceKeys.stream()
                .filter(key -> key.equalsIgnoreCase(resourceKey))
                .findFirst()
                .ifPresent(matchedKey -> aggregatedScopes.addAll(resourceToCaps.get(matchedKey)));
    }

    // ==================== HELPER METHODS ====================

    /**
     * Gets policy stores array from JSON, handling both array and single object formats.
     */
    private static ArrayNode getPolicyStoresArray(JsonNode policyStoreJson) {
        ArrayNode policyStores = getArrayNode(policyStoreJson, "policy_stores");
        if (policyStores == null) {
            policyStores = MAPPER.createArrayNode().add(policyStoreJson);
        }
        return policyStores;
    }

    /**
     * Extracts array node from parent JSON, converting objects to arrays if needed.
     */
    private static ArrayNode getArrayNode(JsonNode parent, String field) {
        if (parent == null) return null;

        ArrayNode arrayNode = MAPPER.createArrayNode();
        JsonNode node = parent.path(field);

        if (node != null && node.isObject()) {
            // Convert object to array of values
            node.fields().forEachRemaining(entry -> arrayNode.add(entry.getValue()));
        } else if (node != null && node.isArray()) {
            return (ArrayNode) node;
        }

        return arrayNode;
    }

    /**
     * Extracts principals from Cedar DSL policy content.
     */
    private static Set<String> extractPrincipalsFromCedarDsl(String cedarDsl) {
        Set<String> principals = new HashSet<>();
        Matcher matcher = PRINCIPAL_PATTERN.matcher(cedarDsl);

        while (matcher.find()) {
            principals.add(matcher.group(1).toLowerCase(DEFAULT_LOCALE));
        }

        return principals;
    }

    /**
     * Extracts resource-action pairs from Cedar DSL policy.
     */
    private static Set<String> extractResourceActionPairs(String policy, JsonNode schemaNode) {
        Set<String> resources = extractResourcesFromPolicy(policy);
        Set<String> actions = extractActionsFromPolicy(policy);

        return buildResourceActionPairs(resources, actions, schemaNode);
    }

    /**
     * Extracts resources from policy text.
     */
    private static Set<String> extractResourcesFromPolicy(String policy) {
        Set<String> resources = new HashSet<>();
        Matcher matcher = RESOURCE_ASSIGNMENT_PATTERN.matcher(policy);

        while (matcher.find()) {
            String resourceValue = cleanValue(matcher.group(1));
            extractResourcesFromValue(resourceValue, resources);
        }

        return resources;
    }

    /**
     * Extracts resources from a resource value (single or array).
     */
    private static void extractResourcesFromValue(String resourceValue, Set<String> resources) {
        if (resourceValue.startsWith("[") && resourceValue.endsWith("]")) {
            // Array form: [Resource1, Resource2]
            String arrayContent = resourceValue.substring(1, resourceValue.length() - 1);
            Arrays.stream(arrayContent.split(","))
                    .map(PolicyToScopeMapper2::cleanValue)
                    .map(PolicyToScopeMapper2::normalizeResource)
                    .filter(cleaned -> !cleaned.isEmpty())
                    .forEach(resources::add);
        } else if (!resourceValue.isEmpty()) {
            // Single resource
            resources.add(normalizeResource(resourceValue));
        }
    }

    /**
     * Extracts actions from policy text.
     */
    private static Set<String> extractActionsFromPolicy(String policy) {
        Set<String> actions = new HashSet<>();

        // Single action
        Matcher singleMatcher = SINGLE_ACTION_PATTERN.matcher(policy);
        if (singleMatcher.find()) {
            actions.add(normalizeAction(cleanValue(singleMatcher.group(1))));
        }

        // Multiple actions
        Matcher multiMatcher = MULTI_ACTION_PATTERN.matcher(policy);
        if (multiMatcher.find()) {
            String actionsString = multiMatcher.group(1);
            Arrays.stream(actionsString.split(","))
                    .map(PolicyToScopeMapper2::cleanValue)
                    .map(PolicyToScopeMapper2::normalizeAction)
                    .filter(cleaned -> !cleaned.isEmpty())
                    .forEach(actions::add);
        }

        return actions;
    }

    /**
     * Builds resource-action pairs combining resources and actions.
     */
    private static Set<String> buildResourceActionPairs(Set<String> resources, Set<String> actions, JsonNode schemaNode) {
        Set<String> pairs = new HashSet<>();

        for (String resource : resources) {
            Map<String, Set<String>> entityTypeToMembers = schemaNode == null ?
                    Collections.emptyMap() : buildEntityTypeIndex(schemaNode, resource);

            Set<String> resourceSet = entityTypeToMembers.keySet();
            for (String entity : resourceSet) {
                for (String action : actions) {
                    String pair = (entity + "~" + action).toLowerCase(DEFAULT_LOCALE).replace("\"", "");
                    pairs.add(pair);
                }
            }
        }

        return pairs;
    }

    /**
     * Normalizes resource by removing namespace prefix.
     */
    private static String normalizeResource(String value) {
        return value.replace("Gluu::Flex::AdminUI::Resources::", "").trim();
    }

    /**
     * Normalizes action by removing namespace prefix.
     */
    private static String normalizeAction(String value) {
        return value.replace("Gluu::Flex::AdminUI::Action::", "").trim();
    }

    /**
     * Cleans string value by removing quotes and trimming.
     */
    private static String cleanValue(String value) {
        if (value == null) return null;
        return value.trim()
                .replaceAll("^\"|\"$", "")
                .replaceAll("^'|'$", "")
                .trim();
    }

    /**
     * Builds resource to capabilities mapping from SQL-derived JSON.
     */
    private static Map<String, Set<String>> buildResourceToCapabilities(JsonNode resourcesJson) {
        Map<String, Set<String>> map = new HashMap<>();
        if (resourcesJson == null) return map;

        Iterable<JsonNode> items = extractResourcesArray(resourcesJson);

        for (JsonNode item : items) {
            String resource = firstNonEmptyText(item, "resource", "name");
            String accessType = firstNonEmptyText(item, "access_type", "accessType", "type");

            if (resource == null || accessType == null) continue;

            String key = (resource + "~" + accessType).toLowerCase(DEFAULT_LOCALE);
            Set<String> capabilities = extractCapabilities(item);

            map.merge(key, capabilities, (oldSet, newSet) -> {
                oldSet.addAll(newSet);
                return oldSet;
            });
        }

        return map;
    }

    /**
     * Extracts resources array from JSON structure.
     */
    private static Iterable<JsonNode> extractResourcesArray(JsonNode resourcesJson) {
        if (resourcesJson.isArray()) {
            return resourcesJson;
        } else {
            JsonNode arr = resourcesJson.path("resources");
            return arr.isArray() ? arr : Collections.emptyList();
        }
    }

    /**
     * Extracts capabilities from JSON item.
     */
    private static Set<String> extractCapabilities(JsonNode item) {
        Set<String> capabilities = new HashSet<>();
        JsonNode capsNode = item.has("capabilities") ? item.get("capabilities") : item.get("capability");

        if (capsNode != null && capsNode.isArray()) {
            for (JsonNode capability : capsNode) {
                if (capability.isTextual()) {
                    capabilities.add(capability.asText());
                }
            }
        }

        return capabilities;
    }

    /**
     * Decodes base64 field to string.
     */
    private static String decodeBase64ToString(JsonNode parent, String field) {
        String base64String = getFieldAsText(parent, field);
        if (base64String == null) return null;

        try {
            byte[] raw = Base64.getDecoder().decode(base64String);
            return new String(raw, StandardCharsets.UTF_8);
        } catch (IllegalArgumentException ex) {
            return null;
        }
    }

    /**
     * Decodes base64 field to JSON.
     */
    private static JsonNode decodeBase64ToJson(JsonNode parent, String field) {
        String base64String = getFieldAsText(parent, field);
        if (base64String == null) return null;

        try {
            byte[] raw = Base64.getDecoder().decode(base64String);
            return MAPPER.readTree(new String(raw, StandardCharsets.UTF_8));
        } catch (IllegalArgumentException | IOException ex) {
            return null;
        }
    }

    /**
     * Gets field value as text, returns null if missing or empty.
     */
    private static String getFieldAsText(JsonNode parent, String field) {
        if (parent == null) return null;
        JsonNode node = parent.path(field);
        if (node.isMissingNode() || node.isNull()) return null;

        String value = node.asText("");
        return value.isEmpty() ? null : value;
    }

    /**
     * Builds entity type index from schema JSON.
     */
    private static Map<String, Set<String>> buildEntityTypeIndex(JsonNode schemaJson, String resource) {
        Map<String, Set<String>> index = new HashMap<>();
        if (schemaJson == null || resource == null) return index;

        String resourceLower = resource.toLowerCase(DEFAULT_LOCALE);
        JsonNode entityTypesNode = findEntityTypesNode(schemaJson);

        if (entityTypesNode != null && !entityTypesNode.isMissingNode()) {
            if (entityTypesNode.isObject()) {
                processEntityTypesObject(entityTypesNode, resourceLower, index);
            } else if (entityTypesNode.isArray()) {
                processEntityTypesArray(entityTypesNode, resourceLower, index);
            }
        }

        return index;
    }

    /**
     * Finds entityTypes node in schema JSON.
     */
    private static JsonNode findEntityTypesNode(JsonNode schemaJson) {
        // Try direct path first
        JsonNode resourcesNode = schemaJson.path("Gluu::Flex::AdminUI::Resources");
        JsonNode entityTypesNode = resourcesNode.has("entityTypes") ?
                resourcesNode.get("entityTypes") : null;

        // Fallback: search for any "entityTypes" field
        return entityTypesNode != null ? entityTypesNode : findNodeByFieldName(schemaJson, "entityTypes");
    }

    /**
     * Processes entity types from object structure.
     */
    private static void processEntityTypesObject(JsonNode entityTypesNode, String resourceLower,
                                                 Map<String, Set<String>> index) {
        entityTypesNode.fields().forEachRemaining(entry -> {
            String entityTypeName = entry.getKey();
            JsonNode entityTypeNode = entry.getValue();

            if (shouldIncludeEntityType(entityTypeName, entityTypeNode, resourceLower)) {
                Set<String> members = extractMemberOfTypes(entityTypeNode);
                index.put(entityTypeName.toLowerCase(DEFAULT_LOCALE), members);
            }
        });
    }

    /**
     * Processes entity types from array structure.
     */
    private static void processEntityTypesArray(JsonNode entityTypesNode, String resourceLower,
                                                Map<String, Set<String>> index) {
        for (JsonNode entityTypeNode : entityTypesNode) {
            String entityTypeName = firstNonEmptyText(entityTypeNode, "name", "entityType", "id");
            if (entityTypeName == null) continue;

            if (shouldIncludeEntityType(entityTypeName, entityTypeNode, resourceLower)) {
                Set<String> members = extractMemberOfTypes(entityTypeNode);
                index.put(entityTypeName.toLowerCase(DEFAULT_LOCALE), members);
            }
        }
    }

    /**
     * Determines if entity type should be included based on resource matching.
     */
    private static boolean shouldIncludeEntityType(String entityTypeName, JsonNode entityTypeNode, String resourceLower) {
        // Direct name match
        if (entityTypeName.equalsIgnoreCase(resourceLower)) {
            return true;
        }

        // MemberOf types match
        JsonNode memberOf = entityTypeNode.path("memberOfTypes");
        if (memberOf.isArray()) {
            for (JsonNode member : memberOf) {
                if (member.isTextual() && member.asText().equalsIgnoreCase(resourceLower)) {
                    return true;
                }
            }
        }

        return false;
    }

    /**
     * Extracts memberOf types from entity type node.
     */
    private static Set<String> extractMemberOfTypes(JsonNode entityTypeNode) {
        Set<String> members = new HashSet<>();
        JsonNode memberOf = entityTypeNode.path("memberOfTypes");

        if (memberOf.isArray()) {
            for (JsonNode member : memberOf) {
                if (member.isTextual()) {
                    members.add(member.asText().toLowerCase(DEFAULT_LOCALE));
                }
            }
        }

        return members;
    }

    /**
     * Finds node by field name using DFS.
     */
    private static JsonNode findNodeByFieldName(JsonNode root, String fieldName) {
        if (root == null) return null;

        Deque<JsonNode> stack = new ArrayDeque<>();
        stack.push(root);

        while (!stack.isEmpty()) {
            JsonNode node = stack.pop();
            if (node.has(fieldName)) return node.get(fieldName);
            if (node.isContainerNode()) {
                node.elements().forEachRemaining(stack::push);
            }
        }

        return null;
    }

    /**
     * Gets first non-empty text value from multiple possible field names.
     */
    private static String firstNonEmptyText(JsonNode node, String... fieldNames) {
        if (node == null) return null;

        for (String field : fieldNames) {
            if (node.has(field) && node.get(field).isTextual()) {
                String value = node.get(field).asText().trim();
                if (!value.isEmpty()) return value;
            }
        }

        return null;
    }

    // ==================== MAIN & UTILITY METHODS ====================

    /**
     * Main method for testing with policy store URL.
     */
    public static Map<String, Set<String>> mapPrincipalsToScopesFromPolicyStoreUrl(String policyStoreUrl,
                                                                                   JsonNode resourcesJson)
            throws IOException {
        JsonNode root = MAPPER.readTree(new URL(policyStoreUrl));
        return mapPrincipalsToScopes(root, resourcesJson);
    }

    /**
     * Demo main method with sample data.
     */
    public static void main(String[] args) {
        try {
            String policyStoreUrl = "https://raw.githubusercontent.com/duttarnab/cedarling_store/refs/heads/agama-lab-policy-designer/3cf98caf8e7fdb289c922ba9514118dcba716ce426ae.json";
            String sqlJson = getSampleSqlJson();

            ObjectMapper mapper = new ObjectMapper();
            JsonNode resourcesJson = mapper.readTree(sqlJson);

            Map<String, Set<String>> principalToScopes =
                    PolicyToScopeMapper.mapPrincipalsToScopesFromPolicyStoreUrl(policyStoreUrl, resourcesJson);

            System.out.println("===== PRINCIPAL → SCOPES MAPPING =====");
            principalToScopes.forEach((principal, scopes) ->
                    System.out.println(principal + " => " + scopes));

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Returns sample SQL JSON for testing.
     */
    private static String getSampleSqlJson() {
        return """
                [
                       {
                         "resource": "dashboard",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/stats.readonly",
                           "jans_stat",
                           "https://jans.io/oauth/config/data.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "license",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/license.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "license",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/license.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "mau",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/stats.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "settings",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/properties.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "settings",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/properties.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "webhooks",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "webhooks",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "webhooks",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "assets",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/jans_asset-read",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "assets",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/jans_asset-write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "assets",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/oauth/config/jans_asset-delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "audit_logs",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/logging.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "clients",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/openid/clients.readonly",
                           "https://jans.io/oauth/config/scopes.readonly",
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "clients",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/openid/clients.write",
                           "https://jans.io/oauth/config/scopes.readonly",
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "clients",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/oauth/config/openid/clients.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scopes",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/scopes.readonly",
                           "https://jans.io/oauth/config/attributes.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scopes",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/scopes.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scopes",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/oauth/config/scopes.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "keys",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/jwks.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "authentication_server_configuration",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
                           "https://jans.io/oauth/config/acrs.readonly",
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "authentication_server_configuration",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/properties.write",
                           "https://jans.io/oauth/config/acrs.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "logging",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/logging.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "logging",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/logging.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "authentication",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/database/ldap.readonly",
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/config/acrs.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
                           "https://jans.io/oauth/config/agama.readonly",
                           "https://jans.io/oauth/config/agama-repo.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "authentication",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/database/ldap.write",
                           "https://jans.io/oauth/jans-auth-server/config/properties.write",
                           "https://jans.io/oauth/config/agama.write",
                           "https://jans.io/oauth/config/agama-repo.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "config_api_configuration",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/properties.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "config_api_configuration",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/properties.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "session",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/session.readonly",
                           "revoke_session",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "session",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/session.delete",
                           "revoke_session",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "users",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/user.readonly",
                           "https://jans.io/oauth/config/attributes.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "users",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/user.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "users",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/oauth/config/user.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scripts",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/scripts.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scripts",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/scripts.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scripts",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/oauth/config/scripts.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "attributes",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/attributes.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "attributes",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/attributes.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "attributes",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/oauth/config/attributes.delete",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/webhook.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "cache",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/cache.readonly"
                         ]
                       },
                       {
                         "resource": "cache",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/cache.write"
                         ]
                       },
                       {
                         "resource": "persistence",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/jans-auth-server/config/properties.readonly"
                         ]
                       },
                       {
                         "resource": "smtp",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/smtp.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "smtp",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/smtp.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scim",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/scim/config.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "scim",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/scim/config.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "fido",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/fido2.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "fido",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/fido2.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "saml",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/config/saml-config.readonly",
                           "https://jans.io/oauth/config/saml.readonly",
                           "https://jans.io/idp/saml.readonly",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "saml",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/config/saml-config.write",
                           "https://jans.io/idp/saml.write",
                           "https://jans.io/oauth/config/saml.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "saml",
                         "access_type": "DELETE",
                         "capabilities": [
                           "https://jans.io/idp/saml.delete",
                           "https://jans.io/oauth/config/saml.write",
                           "https://jans.io/oauth/jans-auth-server/config/adminui/logging.write"
                         ]
                       },
                       {
                         "resource": "lock",
                         "access_type": "READ",
                         "capabilities": [
                           "https://jans.io/oauth/lock-config.readonly",
                           "https://jans.io/oauth/lock/read-all",
                           "jans_stat",
                           "https://jans.io/oauth/lock/telemetry.readonly"
                         ]
                       },
                       {
                         "resource": "lock",
                         "access_type": "WRITE",
                         "capabilities": [
                           "https://jans.io/oauth/lock-config.write",
                           "https://jans.io/oauth/lock/telemetry.write",
                           "https://jans.io/oauth/lock/log.write",
                           "https://jans.io/oauth/lock/health.write"
                         ]
                       }
                     ]
                """;
    }
}

```
</details>