--- 
title: cloud_agent_tasks
hide_title: false
hide_table_of_contents: false
keywords:
  - cloud_agent_tasks
  - agents
  - railway
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cloud_agent_tasks resource in the railway agents service using SQL"
custom_edit_url: null
image: /img/stackql-railway-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cloud_agent_tasks</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cloud_agent_tasks" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="railway.agents.cloud_agent_tasks" /></td></tr>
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

One row per CloudAgentTask. Task lifecycle and correlation. Read cloudAgentTask for the latest session response.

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
    <td><CopyableCode code="cloud_agent_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="requested_by_user_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="session_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="attachments" /></td>
    <td><code>array</code></td>
    <td>Files the agent linked in this turn's result.</td>
</tr>
<tr>
    <td><CopyableCode code="completed_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="created_via" /></td>
    <td><code>string</code></td>
    <td> (API, MCP)</td>
</tr>
<tr>
    <td><CopyableCode code="error" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="external_ref" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="metadata" /></td>
    <td><code>object</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="model" /></td>
    <td><code>string</code></td>
    <td>The model the turn ran on, once it was submitted.</td>
</tr>
<tr>
    <td><CopyableCode code="prompt_preview" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="reasoning_effort" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="started_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td> (AWAITING_INPUT, CANCELLED, COMPLETED, FAILED, PENDING, RUNNING)</td>
</tr>
<tr>
    <td><CopyableCode code="structured_output" /></td>
    <td><code>object</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="text" /></td>
    <td><code>string</code></td>
    <td>The turn's closing text, once it has finished.</td>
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
    <td><a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td><a href="#parameter-cloud_agent_id"><code>cloud_agent_id</code></a>, <a href="#parameter-session_id"><code>session_id</code></a>, <a href="#parameter-status"><code>status</code></a></td>
    <td>List task records in an environment, newest first. Filter to one agent, or with sessionId to one session's turns. Backed by the Railway GraphQL query cloudAgentTasks.</td>
</tr>
<tr>
    <td><a href="#cancel"><CopyableCode code="cancel" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-task_id"><code>task_id</code></a></td>
    <td></td>
    <td>Stop a task. Before its prompt is sent it never starts; after, only its own run is aborted. The task ends CANCELLED, with "The task was cancelled" as its error. A finished task is left as is. Backed by the Railway GraphQL mutation cloudAgentTaskCancel.</td>
</tr>
<tr>
    <td><a href="#dispatch"><CopyableCode code="dispatch" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-prompt"><code>prompt</code></a></td>
    <td><a href="#parameter-agent_name"><code>agent_name</code></a>, <a href="#parameter-allow_create"><code>allow_create</code></a>, <a href="#parameter-cloud_agent_id"><code>cloud_agent_id</code></a>, <a href="#parameter-context"><code>context</code></a>, <a href="#parameter-conversation_key"><code>conversation_key</code></a>, <a href="#parameter-dashboard_handoff"><code>dashboard_handoff</code></a>, <a href="#parameter-external_ref"><code>external_ref</code></a>, <a href="#parameter-idempotency_key"><code>idempotency_key</code></a>, <a href="#parameter-images"><code>images</code></a>, <a href="#parameter-interactive"><code>interactive</code></a>, <a href="#parameter-metadata"><code>metadata</code></a>, <a href="#parameter-mode"><code>mode</code></a>, <a href="#parameter-model"><code>model</code></a>, <a href="#parameter-output_schema"><code>output_schema</code></a>, <a href="#parameter-reasoning_effort"><code>reasoning_effort</code></a>, <a href="#parameter-reply_to_task_id"><code>reply_to_task_id</code></a>, <a href="#parameter-session_id"><code>session_id</code></a>, <a href="#parameter-source"><code>source</code></a>, <a href="#parameter-webhook_progress"><code>webhook_progress</code></a>, <a href="#parameter-webhook_secret"><code>webhook_secret</code></a>, <a href="#parameter-webhook_url"><code>webhook_url</code></a></td>
    <td>Start a task and return its handle. Creates a fresh agent by default; replyToTaskId continues the original conversation. Backed by the Railway GraphQL mutation cloudAgentTaskDispatch.</td>
</tr>
<tr>
    <td><a href="#publish"><CopyableCode code="publish" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-task_id"><code>task_id</code></a></td>
    <td></td>
    <td>Publish what the task's agent offered to publish (see cloudAgentTask's `publish`): create a GitHub repository owned by the caller, push the agent's workspace to it, create the Railway service the agent configured, and deploy. The same as the Publish button in the agent's chat. Returns once the publish has started; poll cloudAgentTask's `publish` for the outcome. Backed by the Railway GraphQL mutation cloudAgentTaskPublish.</td>
</tr>
<tr>
    <td><a href="#respond"><CopyableCode code="respond" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-action"><code>action</code></a>, <a href="#parameter-request_id"><code>request_id</code></a>, <a href="#parameter-task_id"><code>task_id</code></a></td>
    <td><a href="#parameter-answered_by"><code>answered_by</code></a>, <a href="#parameter-content"><code>content</code></a></td>
    <td>Answer a question the task is waiting on. Wakes a sleeping VM to deliver it (the question survives sleep); poll cloudAgentTask for the outcome. Backed by the Railway GraphQL mutation cloudAgentTaskRespond.</td>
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
<tr id="parameter-cloud_agent_id">
    <td><CopyableCode code="cloud_agent_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-session_id">
    <td><CopyableCode code="session_id" /></td>
    <td><code>string</code></td>
    <td>Requires cloudAgentId.</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-action">
    <td><CopyableCode code="action" /></td>
    <td><code>string</code></td>
    <td>(ACCEPT, ALLOW, APPROVE, CANCEL, DECLINE, DENY)</td>
</tr>
<tr id="parameter-agent_name">
    <td><CopyableCode code="agent_name" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-allow_create">
    <td><CopyableCode code="allow_create" /></td>
    <td><code>string</code></td>
    <td>false refuses, with code AGENT_CREATE_REQUIRED, a task that would start a new agent, so you can ask before one is billed. Nothing is created or charged. Defaults to true. Boolean passed as a string, for example 'true'.</td>
</tr>
<tr id="parameter-answered_by">
    <td><CopyableCode code="answered_by" /></td>
    <td><code>string</code></td>
    <td>Who gave the answer, for the audit log (e.g. linear:&lt;userId&gt;). Not verified.</td>
</tr>
<tr id="parameter-content">
    <td><CopyableCode code="content" /></td>
    <td><code>object</code></td>
    <td>ACCEPT only: the form values, keyed by field name.</td>
</tr>
<tr id="parameter-context">
    <td><CopyableCode code="context" /></td>
    <td><code>object</code></td>
    <td>Up to 32 entries of &#123;type, text?, ...scalar attributes&#125; the model reads beside the prompt as background, not instructions: earlier messages, the page a user was on, a log excerpt. On a continued conversation, send only what is new since the last task: earlier turns are already in the session.</td>
</tr>
<tr id="parameter-conversation_key">
    <td><CopyableCode code="conversation_key" /></td>
    <td><code>string</code></td>
    <td>Your conversation's id (e.g. linear:DEMO-1). The first task starts an agent; later tasks with the same key continue its session, each waiting for the one before it to finish. Mutually exclusive with replyToTaskId and cloudAgentId/sessionId.</td>
</tr>
<tr id="parameter-dashboard_handoff">
    <td><CopyableCode code="dashboard_handoff" /></td>
    <td><code>string</code></td>
    <td>For chat clients: a prompt that starts a new conversation and asks for code to be written goes to the agent dashboard as a new run (its own build agent on the service's repository) instead, and the handle carries dashboardRunUrl. Questions and operations stay here. Needs the agent dashboard turned on; ignored for continued conversations and with outputSchema, webhookUrl, idempotencyKey or allowCreate false. Boolean passed as a string, for example 'true'.</td>
</tr>
<tr id="parameter-external_ref">
    <td><CopyableCode code="external_ref" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-idempotency_key">
    <td><CopyableCode code="idempotency_key" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-images">
    <td><CopyableCode code="images" /></td>
    <td><code>array</code></td>
    <td>Up to 4 images the model sees with the prompt (screenshots, mockups), 5 MiB in total. Kept as the agent's attachments. JSON array of objects of GraphQL type CloudAgentTaskImageInput; keys keep the API's camelCase names.</td>
</tr>
<tr id="parameter-interactive">
    <td><CopyableCode code="interactive" /></td>
    <td><code>string</code></td>
    <td>Whether someone will answer the agent. true: it may ask a question, which parks the task in AWAITING_INPUT until your next prompt on the conversation (delivered as the answer) or a respond. false: nobody will answer, so it decides or gives up with a reason. Omit for neither. Requires PROMPT mode. Boolean passed as a string, for example 'true'.</td>
</tr>
<tr id="parameter-metadata">
    <td><CopyableCode code="metadata" /></td>
    <td><code>object</code></td>
    <td></td>
</tr>
<tr id="parameter-mode">
    <td><CopyableCode code="mode" /></td>
    <td><code>string</code></td>
    <td>(FOLLOW_UP, PROMPT, STEER)</td>
</tr>
<tr id="parameter-model">
    <td><CopyableCode code="model" /></td>
    <td><code>string</code></td>
    <td>A model id from cloudAgentTaskModels. Applies when the task starts a conversation; a later turn may repeat it but not change it. Defaults to your agent model setting.</td>
</tr>
<tr id="parameter-output_schema">
    <td><CopyableCode code="output_schema" /></td>
    <td><code>object</code></td>
    <td>JSON Schema object for structured output; requires PROMPT mode.</td>
</tr>
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-prompt">
    <td><CopyableCode code="prompt" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-reasoning_effort">
    <td><CopyableCode code="reasoning_effort" /></td>
    <td><code>string</code></td>
    <td>One of the model's reasoningEfforts. May change between turns in PROMPT mode.</td>
</tr>
<tr id="parameter-reply_to_task_id">
    <td><CopyableCode code="reply_to_task_id" /></td>
    <td><code>string</code></td>
    <td>Continue this task's original agent/session. Mutually exclusive with cloudAgentId/sessionId.</td>
</tr>
<tr id="parameter-request_id">
    <td><CopyableCode code="request_id" /></td>
    <td><code>string</code></td>
    <td>pendingInteractions&#91;&#93;.requestId.</td>
</tr>
<tr id="parameter-source">
    <td><CopyableCode code="source" /></td>
    <td><code>object</code></td>
    <td>JSON object of GraphQL type CloudAgentSourceInput; keys keep the API's camelCase names.</td>
</tr>
<tr id="parameter-task_id">
    <td><CopyableCode code="task_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-webhook_progress">
    <td><CopyableCode code="webhook_progress" /></td>
    <td><code>string</code></td>
    <td>Also send task.progress callbacks, at most one per task every 15 seconds. Boolean passed as a string, for example 'true'.</td>
</tr>
<tr id="parameter-webhook_secret">
    <td><CopyableCode code="webhook_secret" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-webhook_url">
    <td><CopyableCode code="webhook_url" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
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

List task records in an environment, newest first. Filter to one agent, or with sessionId to one session's turns. Backed by the Railway GraphQL query cloudAgentTasks.

```sql
SELECT
id,
cloud_agent_id,
requested_by_user_id,
session_id,
attachments,
completed_at,
created_at,
created_via,
error,
external_ref,
metadata,
model,
prompt_preview,
reasoning_effort,
started_at,
status,
structured_output,
text
FROM railway.agents.cloud_agent_tasks
WHERE environment_id = '{{ environment_id }}' -- required
AND cloud_agent_id = '{{ cloud_agent_id }}'
AND session_id = '{{ session_id }}'
AND status = '{{ status }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

<Tabs
    defaultValue="cancel"
    values={[
        { label: 'cancel', value: 'cancel' },
        { label: 'dispatch', value: 'dispatch' },
        { label: 'publish', value: 'publish' },
        { label: 'respond', value: 'respond' }
    ]}
>
<TabItem value="cancel">

Stop a task. Before its prompt is sent it never starts; after, only its own run is aborted. The task ends CANCELLED, with "The task was cancelled" as its error. A finished task is left as is. Backed by the Railway GraphQL mutation cloudAgentTaskCancel.

```sql
EXEC railway.agents.cloud_agent_tasks.cancel 
@task_id='{{ task_id }}' --required
;
```
</TabItem>
<TabItem value="dispatch">

Start a task and return its handle. Creates a fresh agent by default; replyToTaskId continues the original conversation. Backed by the Railway GraphQL mutation cloudAgentTaskDispatch.

```sql
EXEC railway.agents.cloud_agent_tasks.dispatch 
@environment_id='{{ environment_id }}', --required
@project_id='{{ project_id }}', --required
@prompt='{{ prompt }}', --required
@agent_name='{{ agent_name }}',
@allow_create='{{ allow_create }}',
@cloud_agent_id='{{ cloud_agent_id }}',
@context='{{ context }}',
@conversation_key='{{ conversation_key }}',
@dashboard_handoff='{{ dashboard_handoff }}',
@external_ref='{{ external_ref }}',
@idempotency_key='{{ idempotency_key }}',
@images='{{ images }}',
@interactive='{{ interactive }}',
@metadata='{{ metadata }}',
@mode='{{ mode }}',
@model='{{ model }}',
@output_schema='{{ output_schema }}',
@reasoning_effort='{{ reasoning_effort }}',
@reply_to_task_id='{{ reply_to_task_id }}',
@session_id='{{ session_id }}',
@source='{{ source }}',
@webhook_progress='{{ webhook_progress }}',
@webhook_secret='{{ webhook_secret }}',
@webhook_url='{{ webhook_url }}'
;
```
</TabItem>
<TabItem value="publish">

Publish what the task's agent offered to publish (see cloudAgentTask's `publish`): create a GitHub repository owned by the caller, push the agent's workspace to it, create the Railway service the agent configured, and deploy. The same as the Publish button in the agent's chat. Returns once the publish has started; poll cloudAgentTask's `publish` for the outcome. Backed by the Railway GraphQL mutation cloudAgentTaskPublish.

```sql
EXEC railway.agents.cloud_agent_tasks.publish 
@task_id='{{ task_id }}' --required
;
```
</TabItem>
<TabItem value="respond">

Answer a question the task is waiting on. Wakes a sleeping VM to deliver it (the question survives sleep); poll cloudAgentTask for the outcome. Backed by the Railway GraphQL mutation cloudAgentTaskRespond.

```sql
EXEC railway.agents.cloud_agent_tasks.respond 
@action='{{ action }}', --required
@request_id='{{ request_id }}', --required
@task_id='{{ task_id }}', --required
@answered_by='{{ answered_by }}',
@content='{{ content }}'
;
```
</TabItem>
</Tabs>
