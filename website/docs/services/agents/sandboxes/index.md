--- 
title: sandboxes
hide_title: false
hide_table_of_contents: false
keywords:
  - sandboxes
  - agents
  - railway
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the sandboxes resource in the railway agents service using SQL"
custom_edit_url: null
image: /img/stackql-railway-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>sandboxes</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="sandboxes" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="railway.agents.sandboxes" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

One Sandbox row.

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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Unique among the environment's live sandboxes. Null when unnamed.</td>
</tr>
<tr>
    <td><CopyableCode code="environment_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="destroy_after_idle_minutes" /></td>
    <td><code>integer</code></td>
    <td>Minutes of inactivity before the sandbox is destroyed, or 0 if it never idles out. Null for a destroyed sandbox, or when it can't be read right now.</td>
</tr>
<tr>
    <td><CopyableCode code="domains" /></td>
    <td><code>array</code></td>
    <td>Railway-provided public HTTP domains whose routes have been published.</td>
</tr>
<tr>
    <td><CopyableCode code="failure_reason" /></td>
    <td><code>string</code></td>
    <td>Why the sandbox failed. Null unless it failed; an image pull failure stays reported after the sandbox is destroyed. (IMAGE_BAD_IMAGE, IMAGE_FORBIDDEN, IMAGE_INVALID, IMAGE_NOT_FOUND, IMAGE_TOO_LARGE, IMAGE_UNAUTHORIZED, IMAGE_UNSUPPORTED, UNKNOWN)</td>
</tr>
<tr>
    <td><CopyableCode code="image" /></td>
    <td><code>string</code></td>
    <td>The external registry image the sandbox booted from, as given at create (lowercased). Forks and checkpoint restores of it report null. Null for any other boot source.</td>
</tr>
<tr>
    <td><CopyableCode code="network_isolation" /></td>
    <td><code>string</code></td>
    <td> (ISOLATED, PRIVATE)</td>
</tr>
<tr>
    <td><CopyableCode code="private_domain" /></td>
    <td><code>string</code></td>
    <td>Hostname on the environment's private network, e.g. &lt;name&gt;.railway.internal, reachable on any port from services in that environment. Null when the VM is isolated or its private endpoint isn't registered yet.</td>
</tr>
<tr>
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="sleep_after_idle_minutes" /></td>
    <td><code>integer</code></td>
    <td>Minutes of inactivity before the sandbox sleeps, or null if it never sleeps.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td> (CREATING, DESTROYED, DESTROYING, FAILED, RUNNING, SLEEPING)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

One row per Sandbox.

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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Unique among the environment's live sandboxes. Null when unnamed.</td>
</tr>
<tr>
    <td><CopyableCode code="environment_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="destroy_after_idle_minutes" /></td>
    <td><code>integer</code></td>
    <td>Minutes of inactivity before the sandbox is destroyed, or 0 if it never idles out. Null for a destroyed sandbox, or when it can't be read right now.</td>
</tr>
<tr>
    <td><CopyableCode code="domains" /></td>
    <td><code>array</code></td>
    <td>Railway-provided public HTTP domains whose routes have been published.</td>
</tr>
<tr>
    <td><CopyableCode code="failure_reason" /></td>
    <td><code>string</code></td>
    <td>Why the sandbox failed. Null unless it failed; an image pull failure stays reported after the sandbox is destroyed. (IMAGE_BAD_IMAGE, IMAGE_FORBIDDEN, IMAGE_INVALID, IMAGE_NOT_FOUND, IMAGE_TOO_LARGE, IMAGE_UNAUTHORIZED, IMAGE_UNSUPPORTED, UNKNOWN)</td>
</tr>
<tr>
    <td><CopyableCode code="image" /></td>
    <td><code>string</code></td>
    <td>The external registry image the sandbox booted from, as given at create (lowercased). Forks and checkpoint restores of it report null. Null for any other boot source.</td>
</tr>
<tr>
    <td><CopyableCode code="network_isolation" /></td>
    <td><code>string</code></td>
    <td> (ISOLATED, PRIVATE)</td>
</tr>
<tr>
    <td><CopyableCode code="private_domain" /></td>
    <td><code>string</code></td>
    <td>Hostname on the environment's private network, e.g. &lt;name&gt;.railway.internal, reachable on any port from services in that environment. Null when the VM is isolated or its private endpoint isn't registered yet.</td>
</tr>
<tr>
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="sleep_after_idle_minutes" /></td>
    <td><code>integer</code></td>
    <td>Minutes of inactivity before the sandbox sleeps, or null if it never sleeps.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td> (CREATING, DESTROYED, DESTROYING, FAILED, RUNNING, SLEEPING)</td>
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
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get a sandbox by id. Backed by the Railway GraphQL query sandbox.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td><a href="#parameter-active"><code>active</code></a></td>
    <td>List sandboxes in an environment, newest first. Passing first/after paginates; omitting them returns the full list. Backed by the Railway GraphQL query sandboxes.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td></td>
    <td>Create a sandbox in an environment. Backed by the Railway GraphQL mutation sandboxCreate.</td>
</tr>
<tr>
    <td><a href="#destroy"><CopyableCode code="destroy" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Destroy a sandbox. Backed by the Railway GraphQL mutation sandboxDestroy.</td>
</tr>
<tr>
    <td><a href="#fork"><CopyableCode code="fork" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-sandbox_id"><code>sandbox_id</code></a></td>
    <td><a href="#parameter-count"><code>count</code></a>, <a href="#parameter-destroy_after_idle_minutes"><code>destroy_after_idle_minutes</code></a>, <a href="#parameter-idempotency_key"><code>idempotency_key</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-resources"><code>resources</code></a>, <a href="#parameter-sleep_after_idle_minutes"><code>sleep_after_idle_minutes</code></a></td>
    <td>Copy a running sandbox count times from one moment: its disk is captured once and every copy boots from that capture. Nothing is saved, and the source keeps running. Returns once the copies exist; each reports its own status and failureReason. Backed by the Railway GraphQL mutation sandboxFork.</td>
</tr>
<tr>
    <td><a href="#heartbeat"><CopyableCode code="heartbeat" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Extend a sandbox's lifetime. Backed by the Railway GraphQL mutation sandboxHeartbeat.</td>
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
    <td></td>
</tr>
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-active">
    <td><CopyableCode code="active" /></td>
    <td><code>boolean</code></td>
    <td>true = live sandboxes only (excludes destroyed; FAILED and transitional states are still included), false = destroyed only, omitted = all.</td>
</tr>
<tr id="parameter-count">
    <td><CopyableCode code="count" /></td>
    <td><code>string</code></td>
    <td>How many copies, 1 to 10. Defaults to 1. Refused when the plan's running sandboxes have no room for them all. Integer passed as a string, for example '1'.</td>
</tr>
<tr id="parameter-destroy_after_idle_minutes">
    <td><CopyableCode code="destroy_after_idle_minutes" /></td>
    <td><code>integer</code></td>
    <td>Minutes of inactivity before the sandbox is destroyed. Any value &lt;= 0 means never idle out (plan-gated). Defaults to the plan's default idle timeout.</td>
</tr>
<tr id="parameter-idempotency_key">
    <td><CopyableCode code="idempotency_key" /></td>
    <td><code>string</code></td>
    <td>Retrying with the same key returns the same sandboxes and never forks again. The same key with a different request is refused with IDEMPOTENCY_CONFLICT. Kept for 24 hours.</td>
</tr>
<tr id="parameter-name">
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>The sandbox's name: 1 to 63 letters, digits, dots, dashes or underscores, starting with a letter or digit. Unique among the environment's live sandboxes; a taken name is refused.</td>
</tr>
<tr id="parameter-resources">
    <td><CopyableCode code="resources" /></td>
    <td><code>object</code></td>
    <td>Creation-time CPU and memory, including for forks and checkpoint restores. Each omitted or null field uses the workspace's sandbox default; explicit values must not exceed its independent VM maximum. JSON object of GraphQL type SandboxResourcesInput; keys keep the API's camelCase names.</td>
</tr>
<tr id="parameter-sandbox_id">
    <td><CopyableCode code="sandbox_id" /></td>
    <td><code>string</code></td>
    <td>The running sandbox to fork, in this environment.</td>
</tr>
<tr id="parameter-sleep_after_idle_minutes">
    <td><CopyableCode code="sleep_after_idle_minutes" /></td>
    <td><code>integer</code></td>
    <td>Minutes of inactivity before the sandbox sleeps until its next exec, SSH session or HTTP request. Must be less than destroyAfterIdleMinutes; omit to never sleep.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

Get a sandbox by id. Backed by the Railway GraphQL query sandbox.

```sql
SELECT
id,
name,
environment_id,
created_at,
destroy_after_idle_minutes,
domains,
failure_reason,
image,
network_isolation,
private_domain,
region,
sleep_after_idle_minutes,
status
FROM railway.agents.sandboxes
WHERE environment_id = '{{ environment_id }}' -- required
AND id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list">

List sandboxes in an environment, newest first. Passing first/after paginates; omitting them returns the full list. Backed by the Railway GraphQL query sandboxes.

```sql
SELECT
id,
name,
environment_id,
created_at,
destroy_after_idle_minutes,
domains,
failure_reason,
image,
network_isolation,
private_domain,
region,
sleep_after_idle_minutes,
status
FROM railway.agents.sandboxes
WHERE environment_id = '{{ environment_id }}' -- required
AND active = '{{ active }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Create a sandbox in an environment. Backed by the Railway GraphQL mutation sandboxCreate.

```sql
INSERT INTO railway.agents.sandboxes (
destroy_after_idle_minutes,
environment_id,
image,
name,
network_isolation,
public_domains,
region,
registry_credentials,
resources,
sleep_after_idle_minutes,
source_sandbox_id,
template,
temp_volumes,
variables
)
SELECT 
{{ destroy_after_idle_minutes }},
'{{ environment_id }}' /* required */,
'{{ image }}',
'{{ name }}',
'{{ network_isolation }}',
'{{ public_domains }}',
'{{ region }}',
'{{ registry_credentials }}',
'{{ resources }}',
{{ sleep_after_idle_minutes }},
'{{ source_sandbox_id }}',
'{{ template }}',
'{{ temp_volumes }}',
'{{ variables }}'
RETURNING
id,
name,
environment_id,
created_at,
destroy_after_idle_minutes,
domains,
failure_reason,
image,
network_isolation,
private_domain,
region,
sleep_after_idle_minutes,
status
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: sandboxes
  props:
    - name: destroy_after_idle_minutes
      value: {{ destroy_after_idle_minutes }}
      description: |
        Minutes of inactivity before the sandbox is destroyed. Any value <= 0 means never idle out (plan-gated). Defaults to the plan's default idle timeout.
    - name: environment_id
      value: "{{ environment_id }}"
    - name: image
      value: "{{ image }}"
      description: |
        Boot from an image in an external registry (e.g. python:3.12-slim). Mutually exclusive with template and sourceSandboxId.
    - name: name
      value: "{{ name }}"
      description: |
        The sandbox's name: 1 to 63 letters, digits, dots, dashes or underscores, starting with a letter or digit. Unique among the environment's live sandboxes; a taken name is refused.
    - name: network_isolation
      value: "{{ network_isolation }}"
      description: |
        Network access for the sandbox. Defaults to ISOLATED (no private network access). Public domains require PRIVATE to be selected explicitly.
      valid_values: ['ISOLATED', 'PRIVATE']
    - name: public_domains
      value: "{{ public_domains }}"
      description: |
        Railway-provided HTTP domains to publish, one per unique prefix and port. Supports up to 10 and requires explicitly selecting PRIVATE networking. Domain prefixes are generated when omitted. JSON array of objects of GraphQL type SandboxDomainInput; keys keep the API's camelCase names.
    - name: region
      value: "{{ region }}"
      description: |
        Region to place the sandbox in (e.g. us-west2, us-east4-eqdc4a). Defaults to the workspace's preferred region when it can host sandboxes, else the platform default region.
    - name: registry_credentials
      value: "{{ registry_credentials }}"
      description: |
        Credentials to pull a private image. Only valid with image. JSON object of GraphQL type RegistryCredentialsInput; keys keep the API's camelCase names.
    - name: resources
      value: "{{ resources }}"
      description: |
        Creation-time CPU and memory, including for forks and checkpoint restores. Each omitted or null field uses the workspace's sandbox default; explicit values must not exceed its independent VM maximum. JSON object of GraphQL type SandboxResourcesInput; keys keep the API's camelCase names.
    - name: sleep_after_idle_minutes
      value: {{ sleep_after_idle_minutes }}
      description: |
        Minutes of inactivity before the sandbox sleeps until its next exec, SSH session or HTTP request. Must be less than destroyAfterIdleMinutes; omit to never sleep.
    - name: source_sandbox_id
      value: "{{ source_sandbox_id }}"
      description: |
        Fork an existing running sandbox in this environment. Mutually exclusive with template and image.
    - name: template
      value: "{{ template }}"
      description: |
        JSON object of GraphQL type SandboxTemplateInput; keys keep the API's camelCase names.
    - name: temp_volumes
      value: "{{ temp_volumes }}"
      description: |
        Temporary RBS volumes to mount into the sandbox for its lifetime, in order. Supports up to 4 non-overlapping mounts; each specifies mountPath and either sizeMb (fresh volume) or forkOfVolumeId (an active durable VolumeInstance in this environment; all fork sources must be in the same zone in the sandbox's region). JSON array of objects of GraphQL type SandboxTempVolumeInput; keys keep the API's camelCase names.
    - name: variables
      value: "{{ variables }}"
      description: |
        Environment variables baked into the sandbox, available to every command. Values may contain Railway variable references (e.g. \${{shared.FOO}}, \${{ServiceName.BAR}}), resolved at create time.
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="destroy"
    values={[
        { label: 'destroy', value: 'destroy' }
    ]}
>
<TabItem value="destroy">

Destroy a sandbox. Backed by the Railway GraphQL mutation sandboxDestroy.

```sql
DELETE FROM railway.agents.sandboxes
WHERE 
environment_id = '{{ environment_id }}' --required
AND id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

<Tabs
    defaultValue="fork"
    values={[
        { label: 'fork', value: 'fork' },
        { label: 'heartbeat', value: 'heartbeat' }
    ]}
>
<TabItem value="fork">

Copy a running sandbox count times from one moment: its disk is captured once and every copy boots from that capture. Nothing is saved, and the source keeps running. Returns once the copies exist; each reports its own status and failureReason. Backed by the Railway GraphQL mutation sandboxFork.

```sql
EXEC railway.agents.sandboxes.fork 
@environment_id='{{ environment_id }}', --required
@sandbox_id='{{ sandbox_id }}', --required
@count='{{ count }}',
@destroy_after_idle_minutes='{{ destroy_after_idle_minutes }}',
@idempotency_key='{{ idempotency_key }}',
@name='{{ name }}',
@resources='{{ resources }}',
@sleep_after_idle_minutes='{{ sleep_after_idle_minutes }}'
;
```
</TabItem>
<TabItem value="heartbeat">

Extend a sandbox's lifetime. Backed by the Railway GraphQL mutation sandboxHeartbeat.

```sql
EXEC railway.agents.sandboxes.heartbeat 
@environment_id='{{ environment_id }}', --required
@id='{{ id }}' --required
;
```
</TabItem>
</Tabs>
