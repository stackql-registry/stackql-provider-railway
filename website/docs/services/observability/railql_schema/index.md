--- 
title: railql_schema
hide_title: false
hide_table_of_contents: false
keywords:
  - railql_schema
  - observability
  - railway
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the railql_schema resource in the railway observability service using SQL"
custom_edit_url: null
image: /img/stackql-railway-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>railql_schema</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="railql_schema" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="railway.observability.railql_schema" /></td></tr>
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

One RailqlSchema row. Everything a RailQL query against a scope may reference. Label values and attribute keys are not part of it; they come from their own queries.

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
    <td><CopyableCode code="events" /></td>
    <td><code>array</code></td>
    <td>List of RailqlEventSource objects</td>
</tr>
<tr>
    <td><CopyableCode code="metric_labels" /></td>
    <td><code>array</code></td>
    <td>What each label a metric carries means</td>
</tr>
<tr>
    <td><CopyableCode code="metrics" /></td>
    <td><code>array</code></td>
    <td>List of RailqlMetricDefinition objects</td>
</tr>
<tr>
    <td><CopyableCode code="version" /></td>
    <td><code>string</code></td>
    <td>Changes whenever anything else on this type does, so a client can cache the schema by it</td>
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
    <td></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-workspace_id"><code>workspace_id</code></a></td>
    <td>The metrics and event sources a RailQL query may reference, for exactly one of an environment or a workspace. Backed by the Railway GraphQL query railqlSchema.</td>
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
<tr id="parameter-environment_id">
    <td><CopyableCode code="environment_id" /></td>
    <td><code>string</code></td>
    <td>An environment, for its metrics, logs and traces.</td>
</tr>
<tr id="parameter-workspace_id">
    <td><CopyableCode code="workspace_id" /></td>
    <td><code>string</code></td>
    <td>A workspace, for its usage. Needs the admin role.</td>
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

The metrics and event sources a RailQL query may reference, for exactly one of an environment or a workspace. Backed by the Railway GraphQL query railqlSchema.

```sql
SELECT
events,
metric_labels,
metrics,
version
FROM railway.observability.railql_schema
WHERE environment_id = '{{ environment_id }}'
AND workspace_id = '{{ workspace_id }}'
;
```
</TabItem>
</Tabs>
