--- 
title: x_agent_builds
hide_title: false
hide_table_of_contents: false
keywords:
  - x_agent_builds
  - projects
  - railway
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the x_agent_builds resource in the railway projects service using SQL"
custom_edit_url: null
image: /img/stackql-railway-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>x_agent_builds</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="x_agent_builds" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="railway.projects.x_agent_builds" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

One XAgentClaimInfo row. A build requested from @RailwayAgent on X, as its claim page shows it to the signed-in user.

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
    <td><CopyableCode code="build_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="claimable_workspaces" /></td>
    <td><code>array</code></td>
    <td>List of XAgentClaimWorkspace objects</td>
</tr>
<tr>
    <td><CopyableCode code="connected_x_username" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="expires_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="intent" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="matches_owner" /></td>
    <td><code>boolean</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="owner_username" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="preview_url" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td> (CLAIMABLE, CLAIMED, UNAVAILABLE, UNDER_REVIEW)</td>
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
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-build_id"><code>build_id</code></a></td>
    <td></td>
    <td>Details for the X build claim page: the build, whether it can be claimed, and whether the caller's connected X account owns it. Backed by the Railway GraphQL query xAgentClaimInfo.</td>
</tr>
<tr>
    <td><a href="#claim"><CopyableCode code="claim" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-build_id"><code>build_id</code></a>, <a href="#parameter-workspace_id"><code>workspace_id</code></a></td>
    <td></td>
    <td>Claim a build requested from @RailwayAgent on X into workspaceId. The caller's connected X account must be the one that requested it. Backed by the Railway GraphQL mutation xAgentProjectClaim.</td>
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
<tr id="parameter-build_id">
    <td><CopyableCode code="build_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-workspace_id">
    <td><CopyableCode code="workspace_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

Details for the X build claim page: the build, whether it can be claimed, and whether the caller's connected X account owns it. Backed by the Railway GraphQL query xAgentClaimInfo.

```sql
SELECT
build_id,
claimable_workspaces,
connected_x_username,
expires_at,
intent,
matches_owner,
owner_username,
preview_url,
status
FROM railway.projects.x_agent_builds
WHERE build_id = '{{ build_id }}' -- required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

<Tabs
    defaultValue="claim"
    values={[
        { label: 'claim', value: 'claim' }
    ]}
>
<TabItem value="claim">

Claim a build requested from @RailwayAgent on X into workspaceId. The caller's connected X account must be the one that requested it. Backed by the Railway GraphQL mutation xAgentProjectClaim.

```sql
EXEC railway.projects.x_agent_builds.claim 
@build_id='{{ build_id }}', --required
@workspace_id='{{ workspace_id }}' --required
;
```
</TabItem>
</Tabs>
