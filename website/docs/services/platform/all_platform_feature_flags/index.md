--- 
title: all_platform_feature_flags
hide_title: false
hide_table_of_contents: false
keywords:
  - all_platform_feature_flags
  - platform
  - railway
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the all_platform_feature_flags resource in the railway platform service using SQL"
custom_edit_url: null
image: /img/stackql-railway-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>all_platform_feature_flags</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="all_platform_feature_flags" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="railway.platform.all_platform_feature_flags" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

One row per PlatformFeatureFlagStatus.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="flag" /></td>
    <td><code>string</code></td>
    <td> (ACTIVITY_FEED_FILTERS_KILLSWITCH, AGENT_BOOTSTRAPS_KILLSWITCH, AGENT_BYOK_KILLSWITCH, AGENT_CACHE_TOKEN_BILLING, AGENT_DASHBOARD_NEW_ACCOUNTS, AGENT_USAGE_CH_INGEST, AI_GATEWAY_AGENTS, ALERT_SUS_USERS_CRON_KILLSWITCH, AUTOMATION_PR_TRIGGER_WEBHOOK, BUILD_DEPLOY_QUEUE_V2, CAC_T0_KILLSWITCH, CANVAS_CROSS_ENV_GUARD_ENFORCE, CLICKHOUSE_WORKSPACE_LIMIT_ENFORCE, CONNECTOR_TUNNELS_KILLSWITCH, CS_MCP, CS_MCP_EXPRESS, CTRD_IMAGE_STORE_ROLLOUT, DEFAULT_USAGE_ALERTS, DEK_REGISTRY_CACHE, DEK_REGISTRY_RECORD_ON_MISS, DEMO_PERCENTAGE_ROLLOUT, DEPLOYMENT_ARCHIVE_PRODUCE, DEPLOYMENT_DIAGNOSIS_KILLSWITCH, DEPLOYMENT_RETENTION_ARCHIVE, DEPLOYMENT_RETENTION_SEED, DEPLOY_SUPERSEDE_ON_PUSH, DEV_STUDIO, DEV_STUDIO_ANON_PROVISIONS, DOMAIN_RECONCILE_KILLSWITCH, EMAIL_FORWARDING_KILLSWITCH, EMAIL_LOGIN_UNANSWERED_PAUSE, ENVIRONMENT_PATCH_ARCHIVE_PRODUCE, ENVIRONMENT_PATCH_ARCHIVE_READ, ENVIRONMENT_PATCH_ARCHIVE_READ_SIMULATE, ENVIRONMENT_PATCH_PRUNE, GEMINI_DECISIONS_ROLLOUT, INBOUND_HOOKS_RECEIVER, KAFKA_EPHEMERAL_ENVIRONMENT_UPDATES, LOGS_LONG_WINDOW_CHUNKING, MANAGED_VOLUME_MIGRATION_KILLSWITCH, MCP_OAUTH_AUDIENCE_ENFORCE, MCP_OAUTH_CIMD, MCP_OAUTH_SCOPE_CHALLENGES, MCP_OAUTH_TOKEN_ROUTE_FENCE, NEW_PROJECT_PAGE, NEW_STRIPE_WEBHOOK_VERSION_ROLLOUT, NUDGES, NUDGE_BACKUP_SCHEDULE_MISSING, NUDGE_CONNECTOR_NEEDS_ATTENTION, NUDGE_FIRST_DEPLOY_FAILED, NUDGE_PUBLIC_DB_URL_WITHIN_PROJECT, NUDGE_RESUBSCRIBE_AFTER_DEAD_INVOICE, NUDGE_UPGRADE_TO_PRO, OAUTH_DCR_KILLSWITCH, PRE_DEPLOY_TIMEOUT_KILLSWITCH, PROJECT_HISTORY_DUAL_WRITE, RADAR_DNS_ANON_ENFORCEMENT, RADAR_HTTP_PATTERN_DETECTION, RADAR_SIGNUP_ENFORCE, RAILQL_GET_LOGS_NUDGE, RAILQL_HIDE_OLD_MCP_TOOLS, RAILQL_ROLLOUT, RBS_FREE_PLAN_DEFAULT, RBS_HOBBY_PLAN_DEFAULT, RBS_PRO_PLAN_DEFAULT, RELAY_SPEND_RESERVATION_KILLSWITCH, RESTRICTED_SOURCE_REUSE_ENFORCE, RESTRICTED_WORKSPACE_API_ENFORCE, RESTRICTION_ABUSE_QUEUE, SECRETS_SHADOW_COMPARE_SAMPLE, SECRET_SCANNING_EMAIL, SECRET_SCANNING_REVOKE, SERVICEINSTANCE_DATALOADER_FOR_STATIC_URL, SIGNAL_ROLLOUTS, SLIDING_BILLING_THRESHOLD, SPLIT_USAGE_QUERIES, SSH_ANON_PROVISIONING, SSH_ANON_REFUSE_NO_PTY, SSH_ANON_REFUSE_ZERO_SIZE_PTY, SSH_TRIAL_GUEST_IDLE_SLEEP, STRIPE_INTERACTIVE_SUBSCRIPTION_ON_SESSION, STRIPE_METERS_NEW_ACCOUNTS, STRIPE_METERS_SHADOW_ENABLED, STRIPE_WEBHOOK_DISPUTE_CANCELLATION, TRIAL_RELAY_MODEL_ALLOWLIST_KILLSWITCH, UPDATED_VM_QUERIES, USAGE_RAILQL_ROLLOUT, USAGE_SETTLED_DAY_CACHE, VERIFIERS, VM_COUPON_MIGRATION, VM_ROLLOUT_EVACUATE, VM_ROLLOUT_PAUSE, VM_USAGE_CH_INGEST, WORKSPACE_MCP_KILLSWITCH, X_AGENT_BUILDS)</td>
</tr>
<tr>
    <td><CopyableCode code="rollout_percentage" /></td>
    <td><code>integer</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>boolean</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td> (BOOLEAN, PERCENTAGE)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Returns the platform feature flags enabled for the current user. Backed by the Railway GraphQL query allPlatformFeatureFlags.</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

Returns the platform feature flags enabled for the current user. Backed by the Railway GraphQL query allPlatformFeatureFlags.

```sql
SELECT
flag,
rollout_percentage,
status,
type
FROM railway.platform.all_platform_feature_flags
;
```
</TabItem>
</Tabs>
