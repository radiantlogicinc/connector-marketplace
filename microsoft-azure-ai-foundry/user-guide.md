# Microsoft Azure AI Foundry pipeline configuration

This document describes the pipeline that ingests Microsoft Azure AI Foundry agent identity data into RadiantOne Identity Data Platform. It covers the agent model, configuration, vertices and edges, and release history. The pipeline reads the `vdAgentIdentity` object type that the Microsoft Azure AI Foundry connector publishes. It models every discovered AI agent as an agent identity in the Identity Data Platform graph and places it in the repository for the Azure subscription that hosts it, with no account, group, permission, or resource vertices anywhere in the model.

This pipeline ships as a reusable mapping profile ([agent-canonical-model-mapping-v1](/shared-resources/agent-canonical-model-mapping-v1.yaml)). Deploy it and reference it from a mapping overload (see the [Configuration walkthrough](#configuration-walkthrough) section of this document). For the connector's identity, supported versions, and data source properties, see the [readme](readme.md).

## Pipeline identity

This section describes how the pipeline fits into RadiantOne: its identity, what it depends on, and the platform versions it's been verified against. Refer to the following tables for more details. A mapping profile isn't a connector, so it doesn't carry the connector identity tables that the [readme](readme.md#connector-identity) does. Instead, the following tables cover what's relevant to a pipeline.

<table>
  <tr>
    <th scope="row" align="left">Name</th><td>Azure AI Foundry pipeline (<code>agent-canonical-model-mapping-v1</code>)</td>
  </tr>
  <tr>
    <th scope="row" align="left">Source system</th><td>Microsoft Azure AI Foundry, and optionally Microsoft Copilot Studio, through the Microsoft Azure AI Foundry connector</td>
  </tr>
  <tr>
    <th scope="row" align="left">Target platform</th><td>RadiantOne Identity Data Platform</td>
  </tr>
  <tr>
    <th scope="row" align="left">Deployment model</th><td>Reusable mapping profile + a short, environment-specific mapping overload example (see <a href="#configuration-walkthrough">Configuration walkthrough</a>)</td>
  </tr>
</table>

### Platform versions tested against

<table>
  <tr>
    <th scope="row" align="left">Identity Data Platform</th><td>3.2.0</td>
  </tr>
</table>

### Deployment scope

<table>
  <tr>
    <th scope="row" align="left">Current deployment</th><td>One Azure subscription per data source. A Microsoft Azure AI Foundry data source reads agents from one Azure subscription only (if your agents are in several subscriptions, create one data source per subscription). Several agentic data sources, Azure AI Foundry or other agentic connectors, share this mapping profile and can share the same mapping overload. Each one references <code>agent-canonical-model-mapping-v1</code> in its own block and applies <code>template-transformations</code> to rename the <code>ai-agents</code> source object with a suffix derived from the data source name, so the blocks don't collide. Observability auto-setup applies <code>template-transformations</code> for you. If you write the mapping overload manually, apply it yourself (see the <a href="#manually-configure-radiantone-for-identity-observability">Manually configure RadiantOne for identity observability</a> section of this document).</td>
  </tr>
</table>

## Terms

### The two systems involved

| Term | Plain-language meaning |
| --- | --- |
| **Azure AI Foundry** | Microsoft's platform for building and hosting AI agents. It's the *source of truth* that this pipeline reads from, through the Microsoft Azure AI Foundry connector. |
| **RadiantOne Identity Data Platform** | The platform this pipeline runs on. Identity Data Management is the service that defines and runs pipelines (connectors, YAML configuration, ingestion). The identity observability graph and UI are where the resulting data lives and can be browsed. |

### Azure's own vocabulary

| Term | Plain-language meaning |
| --- | --- |
| **Agent** | An AI agent hosted in an Azure AI Foundry project (or, optionally, in a Copilot Studio environment). The connector publishes each one as a `vdAgentIdentity` entry, a non-human identity that carries its model, guardrails, tools, reachable resources, and runtime identity. |
| **Foundry account and project** | The Azure resource that hosts agents (`Microsoft.CognitiveServices/accounts`) and the project child that agents are created in. One connector data source can scan one or several projects. |
| **Subscription** | The Azure subscription that the connector scans. The connector emits its ID as `repositoryId` on every agent entry, so it doubles as the repository identity in this pipeline. |

So the real-world chain that this pipeline represents is as follows: an AI agent, placed in the repository of the Azure subscription that hosts it. The model has no account, group, permission, or resource layer. The agent's tools, resources, and permission graph are kept as JSON properties on the agent vertex rather than as separate vertices.

## Configuration walkthrough

To configure RadiantOne, complete the steps in one of the following sections, not both.

### Use auto-setup to configure RadiantOne for identity observability

Observability auto-setup is available only for agentic connectors, such as the Microsoft Azure AI Foundry connector. It creates the naming context, the proxy view, the persistent cache, and the mapping overload for you. Use the manual configuration only if you need control over a step that auto-setup doesn't expose.

Before you start, make sure that the following prerequisites are met:

- The Microsoft Azure AI Foundry data source exists and **Test Connection** succeeds. For more information, see [Configure RadiantOne](readme.md#configure-radiantone) in the readme.
- The mapping profile (<a href="/shared-resources/agent-canonical-model-mapping-v1.yaml"><code>agent-canonical-model-mapping-v1.yaml</code></a>) is already loaded in **Identity Observability** > **Mapping Profiles** as `agent-canonical-model-mapping-v1`. Auto-setup lists only mapping profiles that are already loaded; it doesn't load one for you.

1. Log in to your RadiantOne Identity Data Platform's Data Sync Config URL. Next, go to **Data Catalog** > **Data Sources**, open the Microsoft Azure AI Foundry data source, and select the **Observability Auto-Setup** tab.
2. Review the sections on the tab. Most sections come with a suggested value that you can keep or change:
    - **Server Schema**: confirms that the data source schema is included in the RadiantOne server schema, which is required for object and attribute mappings and change event detection. There's nothing to change here.
    - **Publish Source View**: **Naming Context DN** is where the virtual view of the data source is mounted, for example, `o=azureaifoundry`. **Source Object** is the object type that this pipeline maps, `vdAgentIdentity`.
    - **Publish Proxy View**: identity observability reads change events through this proxy view, never through the connector data source directly. The proxy uses the connection details and credentials for your Identity Data Management instance. To view or change them, expand **Customize proxy**, which shows **Proxy Host**, **Proxy Port**, **Bind DN**, and **Bind Password**.
    - **Persistent Cache Refresh Type**: the refresh strategy for the persistent cache configured on the proxy view. **None** is selected. Select **Periodic Refresh** if you want the cache refreshed on a schedule.
    - **Mapping Profile**: the observability pipeline configuration that ingests this data source into the graph. **Pipeline Config Archive Name** is the name of the mapping overload that auto-setup writes the configuration to, suggested as `agents_mapping`. **Mapping Profile** is the mapping profile applied to the data source, preselected as `agent-canonical-model-mapping-v1`.

        If you keep the suggested `agents_mapping` name, then auto-setup creates the `agents_mapping` mapping overload only if it doesn't exist yet. If it already exists, for example because you've run auto-setup for another agentic connector, then auto-setup doesn't create a new mapping overload. Instead, it adds a new block for this data source to the existing mapping overload. The block references `agent-canonical-model-mapping-v1`, renames its `ai-agents` source object with a suffix derived from the data source name and points it at the `IDO_` proxy view that auto-setup creates. For example, for a data source named `AzureAIFoundry`, auto-setup adds the following block:

        ```yaml
        - ref: agent-canonical-model-mapping-v1
          template-transformations:
            - suffix:
                - ai-agents
              with: -azureaifoundry
          template-overload:
            source-objects:
              - name: ai-agents-azureaifoundry
                datasource: IDO_AzureAIFoundry
        ```

3. Click **Create**.
4. Apply the mapping overload that auto-setup generated. Auto-setup writes the mapping overload for you, including the `datasource` override that points at the proxy view, but it doesn't apply the mapping overload. No agent data reaches the graph until you apply it. To apply the mapping overload, follow these steps:
    1. Go to **Identity Observability** > **Pipeline Configuration**.
    2. Load the mapping overload: `agents_mapping`, or the name you entered in the **Mapping Profile** section.
    3. Apply the mapping overload.
    4. Confirm that the pipeline reaches the running state, the processed-event count matches the entry count, and the rejected-event count doesn't increase.

### Manually configure RadiantOne for identity observability

Follow this procedure only if you didn't use auto-setup. If you completed the steps in the [Use auto-setup to configure RadiantOne for identity observability](#use-auto-setup-to-configure-radiantone-for-identity-observability) section of this document, auto-setup has already created the naming context, the proxy view, the persistent cache, and the mapping overload, so skip this section.

1. [Use the connector to create a naming context](readme.md#configure-radiantone) for connecting to Microsoft Azure AI Foundry, mount the data source under it, and publish every attribute. RadiantOne automatically configures the naming attribute, but you must explicitly publish the remaining attributes. Unpublished attributes are unavailable under the naming context, and graph mappings that reference them resolve to no value without reporting an error.
2. Create a second proxy data source in your RadiantOne Identity Data Platform's Data Sync Config URL, of type **RadiantOne**, over the Microsoft Azure AI Foundry data source's naming context. Identity observability reads change events through the proxy, never through the connector data source directly. To configure the proxy data source, follow these steps:
      1. From the Data Sources page, click **+ New source** and select the **RadiantOne** Data Source Type. Name it `IDO_` followed by the Microsoft Azure AI Foundry data source name, since this is the name you'll supply through `template-overload` when creating the mapping overload, for example, `IDO_AzureAIFoundry` (see the [Pipeline configuration](#pipeline-configuration) section of this document).
      2. Enter the connection details and credentials for your Identity Data Management instance in **Host**, **Port**, **Bind DN**, and **Bind Password**.
      3. Set **Base DN** to the naming context where the Microsoft Azure AI Foundry connector's data is exposed in the Directory Namespace (for example, `o=azureaifoundry`).
      4. Click **Test Connection**, then **Save** to create the data source.
3. Load the mapping profile (<a href="/shared-resources/agent-canonical-model-mapping-v1.yaml"><code>agent-canonical-model-mapping-v1.yaml</code></a>) in **Identity Observability** > **Mapping Profiles** as `agent-canonical-model-mapping-v1`. The mapping profile contains the full model described in this document: the `source-objects`, all `vertices`, and all `edges`. **The mapping profile file must never contain a `templates:` block**. Its content is what gets referenced by a mapping overload's `ref:`; a mapping profile can't reference itself.
4. Create a mapping overload that references the mapping profile through `ref: agent-canonical-model-mapping-v1` and supplies the real data source name through `template-overload`. For an example, see the <a href="resources/microsoft-azure-ai-foundry-mapping-overload-example-v1.yaml"><code>microsoft-azure-ai-foundry-mapping-overload-example-v1.yaml</code></a> file. For the full list of overridable properties, see the [Pipeline configuration](#pipeline-configuration) section.

    The following example shows a mapping overload for a data source named `AzureAIFoundry`:

    ```yaml
    version: v1
    templates:
      - ref: functions_v1

      - ref: agent-canonical-model-mapping-v1
        template-transformations:
          - suffix:
              - ai-agents
            with: -azureaifoundry  # "-" + your data source name
        template-overload:
          source-objects:
            - name: ai-agents-azureaifoundry  # ai-agents + the suffix above
              datasource: IDO_AzureAIFoundry  # your-real-datasource name
    ```

    `template-transformations` renames the mapping profile's `ai-agents` source object with a suffix, so that several agentic data sources can share the same mapping overload without their source objects colliding. If the mapping overload already holds blocks of other agentic data sources, add only the `- ref: agent-canonical-model-mapping-v1` block under the existing `templates:` list; `functions_v1` is listed once per mapping overload. Only `datasource` is parameterized via `template-overload` here. The mapping profile still defines its own default placeholder for it (`DATASOURCE-NAME`, carrying the `# to be overwritten` marker). A mapping overload is expected to override it, as shown in the preceding example. The `functions_v1` reference is required because the mapping profile uses the `convertDate`, `jsonExtract`, and `evaluateExpression` functions.

5. Apply the mapping overload. No agent data reaches the graph until you apply it. To apply the mapping overload, follow these steps:
    1. Go to **Identity Observability** > **Pipeline Configuration**.
    2. Load the mapping overload that you created in step 4.
    3. Apply the mapping overload.
    4. Confirm that the pipeline reaches the running state, the processed-event count matches the entry count, and the rejected-event count doesn't increase.

## Agent model

The chain described in the [Terms](#terms) section, Agent → Repository, is modeled in the graph as follows:

```text
Agent identity     -is_in_repository->  Repository   (both fed by ai-agents - no rule needed)
```

```mermaid
erDiagram

    AgentIdentity }o--|| Repository : "is_in_repository"

    AgentIdentity["Agent identity"]:::agent {
        string externalId
    }

    Repository:::repository {
        string repositoryId "Azure subscription ID"
    }

    classDef agent stroke:#f90
    classDef repository stroke:#001eff
```

```mermaid
flowchart LR
    subgraph Legend
        direction TB
        Agents[Agent identities]:::agent
        Repository[Repository]:::repository
    end

    classDef agent stroke:#f90
    classDef repository stroke:#001eff
```

## Pipeline configuration

A mapping overload is intended to override the following property on the mapping profile through `template-overload` (see the example in step 4 of the [Manually configure RadiantOne for identity observability](#manually-configure-radiantone-for-identity-observability) section of this document). When you use [observability auto-setup](#use-auto-setup-to-configure-radiantone-for-identity-observability), this property is set for you:

| Property | Required | Type | Allowed values | Description |
| --- | :---: | --- | --- | --- |
| `datasource` (on `ai-agents`, renamed `ai-agents-<suffix>` by `template-transformations`) | Yes | `string` | Any Identity Data Management data source name | Real (RadiantOne proxy) data source backing the `vdAgentIdentity` feed. |

The repository fields aren't overridable. `repositoryId` and `repositoryDisplayName` are backend attributes that the connector emits on every entry, and `repository_type`, `repositoryMfaCapable`, `repositoryPasswordlessCapable`, and `repositorySsprCapable` are fixed literals (see the [Appendix A: Attribute reference](#appendix-a-attribute-reference) section of this document).

### Vertices

| Vertex | Meaning in this model |
| --- | --- |
| `rt_agent_identity` | An AI agent (`vdAgentIdentity`), keyed on `externalId`, the agent's stable platform identifier, which survives a rename |
| `rt_repository` | Keyed on `repositoryId`, the Azure subscription ID: one repository node per subscription, shared by every agent in it |

### Edges

The following table summarizes the mechanism that creates each edge in this pipeline. Every edge uses normalization: the edge is created automatically because both vertices that it connects are fed by the same source object, so no rule is needed.

This pipeline doesn't use the Key-based or Direct-link mechanisms. The model has a single edge, and both of its vertices are fed by `ai-agents`, so it doesn't need a `link-condition` rule or a derived source object.

| Edge | Source → Target | Mechanism | Purpose | Notes |
| --- | --- | --- | --- | --- |
| `is_in_repository` | `rt_agent_identity` → `rt_repository` | Normalization | Places every agent in the repository of its Azure subscription | Both vertices are fed by `ai-agents`, so no rule is needed. |

## Change log

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | 2026-10-14 | Initial version of this document. |

## Appendix A: Attribute reference

This is a complete inventory of every field this pipeline reads from the Microsoft Azure AI Foundry connector, every literal and computed value it injects, and every property it writes onto the graph - gathered directly from the current mapping profile file.

The mapping profile is generic and shared with other agentic connectors. It reads every attribute that the `vdAgentIdentity` object type declares, not only those that Azure populates. An attribute the connector can't fill is absent from the entry, and its graph property is left unset.

### Source-objects

Fields read from Azure AI Foundry, and values injected:

#### `ai-agents` (reads the connector's `vdAgentIdentity`)

One record per AI agent. The **Kind** column uses the following values:

- **backend attribute (real data)**: read from the connector's `vdAgentIdentity` entry.
- **meta-attribute (literal)**: a fixed value that the mapping profile injects.
- **computed attribute**: a value that the pipeline derives at ingestion time, rather than reading it from the connector, by applying a function to other fields.

| Field | Kind | Notes |
| --- | --- | --- |
| `actionQuarantined` | backend attribute (real data) | |
| `agentCardUrl` | backend attribute (real data) | |
| `agentId` | backend attribute (real data) | Feeds `name`. |
| `blockedAt` | backend attribute (real data) | Input to the `blocked_at_ldap` computed attribute. |
| `blockedBy` | backend attribute (real data) | |
| `createdAt` | backend attribute (real data) | Input to the `created_at_ldap` computed attribute. |
| `createdBy` | backend attribute (real data) | Feeds `agent_created_by`. |
| `deletedAt` | backend attribute (real data) | Input to the `deleted_at_ldap` computed attribute. |
| `deletedBy` | backend attribute (real data) | Feeds `agent_deleted_by`. |
| `description` | backend attribute (real data) | |
| `externalId` | backend attribute (real data) | Used as `rt_agent_identity` vertex-uid. |
| `features` | backend attribute (real data) | |
| `guardrails` | backend attribute (real data) | |
| `instruction` | backend attribute (real data) | |
| `intent` | backend attribute (real data) | |
| `lastInvokedAt` | backend attribute (real data) | Input to the `last_invoked_at_ldap` computed attribute. |
| `lastInvokedBy` | backend attribute (real data) | |
| `lastUpdatedAt` | backend attribute (real data) | Input to the `last_updated_at_ldap` computed attribute. |
| `lastUpdatedBy` | backend attribute (real data) | |
| `metadata` | backend attribute (real data) | |
| `model` | backend attribute (real data) | |
| `name` | backend attribute (real data) | Feeds `displayname`. |
| `permissionFlow` | backend attribute (real data) | |
| `platform` | backend attribute (real data) | |
| `provider` | backend attribute (real data) | Input to the `repository_family` computed attribute. |
| `publishedAt` | backend attribute (real data) | Input to the `published_at_ldap` computed attribute. |
| `publishedBy` | backend attribute (real data) | |
| `repositoryDisplayName` | backend attribute (real data) | |
| `repositoryId` | backend attribute (real data) | Used as `rt_repository` vertex-uid; also feeds its `name`. |
| `resources` | backend attribute (real data) | |
| `runtimeIdentity` | backend attribute (real data) | |
| `skills` | backend attribute (real data) | |
| `status` | backend attribute (real data) | |
| `statusChangedAt` | backend attribute (real data) | Input to the `status_changed_at_ldap` computed attribute. |
| `statusChangedBy` | backend attribute (real data) | |
| `statusReason` | backend attribute (real data) | |
| `subagents` | backend attribute (real data) | |
| `suspendedAt` | backend attribute (real data) | Input to the `suspended_at_ldap` computed attribute. |
| `suspendedBy` | backend attribute (real data) | |
| `tags` | backend attribute (real data) | Feeds `backend_labels`. |
| `tools` | backend attribute (real data) | |
| `url` | backend attribute (real data) | |
| `version` | backend attribute (real data) | |
| `agent_date_format` | meta-attribute (literal) | `yyyy-MM-dd'T'HH:mm:ss[.SSSSSSSSS]'Z'` - matches the connector's ISO-8601 UTC timestamps with nine fractional-second digits. |
| `repository_type` | meta-attribute (literal) | `Accounts` |
| `repositoryMfaCapable` | meta-attribute (literal) | `"false"` - mandatory on `rt_repository`; an agent platform says nothing about it, so it's declared `false` rather than omitted. |
| `repositoryPasswordlessCapable` | meta-attribute (literal) | `"false"` - mandatory on `rt_repository`; declared `false` rather than omitted. |
| `repositorySsprCapable` | meta-attribute (literal) | `"false"` - mandatory on `rt_repository`; declared `false` rather than omitted. |
| `blocked_at_ldap` | computed attribute | `convertDate` on `blockedAt` using `agent_date_format`. |
| `created_at_ldap` | computed attribute | `convertDate` on `createdAt` using `agent_date_format`. |
| `deleted_at_ldap` | computed attribute | `convertDate` on `deletedAt` using `agent_date_format`. |
| `last_invoked_at_ldap` | computed attribute | `convertDate` on `lastInvokedAt` using `agent_date_format`. |
| `last_updated_at_ldap` | computed attribute | `convertDate` on `lastUpdatedAt` using `agent_date_format`. |
| `published_at_ldap` | computed attribute | `convertDate` on `publishedAt` using `agent_date_format`. |
| `status_changed_at_ldap` | computed attribute | `convertDate` on `statusChangedAt` using `agent_date_format`. |
| `suspended_at_ldap` | computed attribute | `convertDate` on `suspendedAt` using `agent_date_format`. |
| `repository_family` (first declaration) | computed attribute | `jsonExtract` on `provider` - extracts its `organization` key. |
| `repository_family` (second declaration, same name) | computed attribute | `evaluateExpression` on `"{repository_family.toUpperCase()}"` - upper-cases the extracted organization. |

### Derived source-objects

None. No derived source-objects exist in the current mapping profile.

### Vertex properties

Properties written to the graph:

#### `rt_agent_identity`

| Property (graph) | Sourced from | Notes |
| --- | --- | --- |
| vertex-uid | `externalId` | |
| `action_quarantined` | `actionQuarantined` | |
| `agent_card_url` | `agentCardUrl` | |
| `agent_created_at` | `created_at_ldap` (computed) | |
| `agent_created_by` | `createdBy` | |
| `agent_deleted_at` | `deleted_at_ldap` (computed) | |
| `agent_deleted_by` | `deletedBy` | |
| `backend_labels` | `tags` | |
| `blocked_at` | `blocked_at_ldap` (computed) | |
| `blocked_by` | `blockedBy` | |
| `description` | `description` | |
| `displayname` | `name` | |
| `features` | `features` | |
| `guardrails` | `guardrails` | |
| `instruction` | `instruction` | Identity observability uses it, with the rest of the entry, to self-generate `intent`. |
| `intent` | `intent` | |
| `last_invoked_at` | `last_invoked_at_ldap` (computed) | |
| `last_invoked_by` | `lastInvokedBy` | |
| `last_updated_at` | `last_updated_at_ldap` (computed) | |
| `last_updated_by` | `lastUpdatedBy` | |
| `metadata` | `metadata` | |
| `model` | `model` | |
| `name` | `agentId` | Uses the connector's relative distinguished name (RDN) rather than the agent name; `displayname` (above) carries the friendly label. |
| `permission_flow` | `permissionFlow` | |
| `platform` | `platform` | |
| `provider` | `provider` | |
| `published_at` | `published_at_ldap` (computed) | |
| `published_by` | `publishedBy` | |
| `resources` | `resources` | |
| `runtime_identity` | `runtimeIdentity` | |
| `skills` | `skills` | |
| `status` | `status` | |
| `status_changed_at` | `status_changed_at_ldap` (computed) | |
| `status_changed_by` | `statusChangedBy` | |
| `status_reason` | `statusReason` | |
| `subagents` | `subagents` | |
| `suspended_at` | `suspended_at_ldap` (computed) | |
| `suspended_by` | `suspendedBy` | |
| `tools` | `tools` | |
| `url` | `url` | |
| `version` | `version` | |

#### `rt_repository`

Fed by one linkage (`ai-agents`), producing this set of properties from the connector's repository attributes and the mapping profile's repository literals:

| Property (graph) | Sourced from | Notes |
| --- | --- | --- |
| vertex-uid | `repositoryId` | |
| `name` | `repositoryId` | |
| `displayname` | `repositoryDisplayName` | |
| `type` | `repository_type` | |
| `family` | `repository_family` (computed) | |
| `is_mfa_capable` | `repositoryMfaCapable` | |
| `is_passwordless_capable` | `repositoryPasswordlessCapable` | |
| `is_sspr_capable` | `repositorySsprCapable` | |

### Edge rules

Rule fields used:

| Edge | Rule | Mechanism | Fields used |
| --- | --- | --- | --- |
| `is_in_repository` | None | Normalization | None. Both vertices are fed by `ai-agents`. |
