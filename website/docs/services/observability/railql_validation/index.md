--- 
title: railql_validation
hide_title: false
hide_table_of_contents: false
keywords:
  - railql_validation
  - observability
  - railway
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the railql_validation resource in the railway observability service using SQL"
custom_edit_url: null
image: /img/stackql-railway-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>railql_validation</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="railql_validation" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="railway.observability.railql_validation" /></td></tr>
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

One RailqlValidation row. What a query would produce, without running it.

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
    <td><CopyableCode code="canonical" /></td>
    <td><code>string</code></td>
    <td>The query in canonical form</td>
</tr>
<tr>
    <td><CopyableCode code="columns" /></td>
    <td><code>array</code></td>
    <td>Every column a rows query's pages can carry, in order. The JSON ones are left out of a page unless `RailqlRowsInput.columns` names them</td>
</tr>
<tr>
    <td><CopyableCode code="diagnostics" /></td>
    <td><code>array</code></td>
    <td>List of RailqlDiagnostic objects</td>
</tr>
<tr>
    <td><CopyableCode code="keys" /></td>
    <td><code>array</code></td>
    <td>The labels each series of the result carries</td>
</tr>
<tr>
    <td><CopyableCode code="kind" /></td>
    <td><code>string</code></td>
    <td> (Counter, Gauge, Histogram, UpDownCounter)</td>
</tr>
<tr>
    <td><CopyableCode code="result_type" /></td>
    <td><code>string</code></td>
    <td> (ROWS, SCALAR, SERIES)</td>
</tr>
<tr>
    <td><CopyableCode code="source" /></td>
    <td><code>string</code></td>
    <td>The event source a rows query reads</td>
</tr>
<tr>
    <td><CopyableCode code="unit" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="valid" /></td>
    <td><code>boolean</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="window_seconds" /></td>
    <td><code>integer</code></td>
    <td></td>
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
    <td><a href="#parameter-query"><code>query</code></a></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-workspace_id"><code>workspace_id</code></a></td>
    <td>Compiles a RailQL query against exactly one of an environment or a workspace, and resolves its names without running it. Problems with the query come back in `diagnostics`, not as an error. Backed by the Railway GraphQL query railqlValidate.</td>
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
<tr id="parameter-query">
    <td><CopyableCode code="query" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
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

Compiles a RailQL query against exactly one of an environment or a workspace, and resolves its names without running it. Problems with the query come back in `diagnostics`, not as an error. Backed by the Railway GraphQL query railqlValidate.

```sql
SELECT
canonical,
columns,
diagnostics,
keys,
kind,
result_type,
source,
unit,
valid,
window_seconds
FROM railway.observability.railql_validation
WHERE query = '{{ query }}' -- required
AND environment_id = '{{ environment_id }}'
AND workspace_id = '{{ workspace_id }}'
;
```
</TabItem>
</Tabs>
