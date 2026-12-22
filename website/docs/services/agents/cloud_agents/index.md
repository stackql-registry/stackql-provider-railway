--- 
title: cloud_agents
hide_title: false
hide_table_of_contents: false
keywords:
  - cloud_agents
  - agents
  - railway
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cloud_agents resource in the railway agents service using SQL"
custom_edit_url: null
image: /img/stackql-railway-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cloud_agents</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cloud_agents" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="railway.agents.cloud_agents" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' },
        { label: 'list_mine', value: 'list_mine' }
    ]}
>
<TabItem value="get">

One CloudAgent row. A persistent cloud agent for running coding harnesses.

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
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="console_target_id" /></td>
    <td><code>string</code></td>
    <td>Target ID for console or command execution. Null while unavailable.</td>
</tr>
<tr>
    <td><CopyableCode code="environment_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="agent_ws_url" /></td>
    <td><code>string</code></td>
    <td>WebSocket endpoint of the in-VM harness gate, for the dashboard chat. Survives sleep: the domain is stable across sleep and wake. Prefers the machine observation; when that carries no gate domain it falls back to the domain network-cp actively serves, so an agent whose observation lagged still offers chat. Null on agents created before the gate existed, or asleep/absent machines.</td>
</tr>
<tr>
    <td><CopyableCode code="archived_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the agent was archived; null if it isn't.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td>The agent machine's public HTTP domain (port 8080) — the live preview. Prefers the observation (falling back to the first declared domain when 8080 was never requested); when the observation carries no domains it falls back to the domain network-cp actively serves on 8080, so a preview shows even when the observation lagged. Returns null while the machine sleeps.</td>
</tr>
<tr>
    <td><CopyableCode code="domains" /></td>
    <td><code>array</code></td>
    <td>Every public domain on the agent's machine, one per port, in the order the machine declared them.</td>
</tr>
<tr>
    <td><CopyableCode code="preview_domain" /></td>
    <td><code>string</code></td>
    <td>The agent machine's own public HTTP domain (port 8080), known whether or not the machine is up: the observed one, else derived from the machine's id as the orchestrator names it. A fork's is its own machine's, never the source's. Null without a machine.</td>
</tr>
<tr>
    <td><CopyableCode code="private_domain" /></td>
    <td><code>string</code></td>
    <td>Hostname on the environment's private network, e.g. &lt;name&gt;.railway.internal, reachable on any port from services in that environment. Null when the VM is isolated or its private endpoint isn't registered yet.</td>
</tr>
<tr>
    <td><CopyableCode code="project" /></td>
    <td><code>object</code></td>
    <td>Project object</td>
</tr>
<tr>
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>Region the agent's machine runs in. Null briefly after creation, before the machine has been placed.</td>
</tr>
<tr>
    <td><CopyableCode code="sessions" /></td>
    <td><code>array</code></td>
    <td>Coding-agent sessions, one entry per session, newest first. Kept while the agent sleeps, so it still lists what it was doing.</td>
</tr>
<tr>
    <td><CopyableCode code="source" /></td>
    <td><code>object</code></td>
    <td>Repo this agent's workspace was created from. Null for agents created without a source.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td> (CRASHED, DELETING, FAILED, RUNNING, SLEEPING, STARTING)</td>
</tr>
<tr>
    <td><CopyableCode code="viewer_can_drive" /></td>
    <td><code>boolean</code></td>
    <td>Whether the caller may use this agent's chat: its owner, anyone with MEMBER access when it has no owner, and staff with an active sudo. The same answer cloudAgentHarnessToken gives this caller, so a client can show a teammate's chat as not theirs without asking for a token it would be refused.</td>
</tr>
<tr>
    <td><CopyableCode code="work_status" /></td>
    <td><code>object</code></td>
    <td>Where the agent's work stands: its most urgent session's status. Kept while the agent sleeps.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

One row per CloudAgent. A persistent cloud agent for running coding harnesses.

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
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="console_target_id" /></td>
    <td><code>string</code></td>
    <td>Target ID for console or command execution. Null while unavailable.</td>
</tr>
<tr>
    <td><CopyableCode code="environment_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="agent_ws_url" /></td>
    <td><code>string</code></td>
    <td>WebSocket endpoint of the in-VM harness gate, for the dashboard chat. Survives sleep: the domain is stable across sleep and wake. Prefers the machine observation; when that carries no gate domain it falls back to the domain network-cp actively serves, so an agent whose observation lagged still offers chat. Null on agents created before the gate existed, or asleep/absent machines.</td>
</tr>
<tr>
    <td><CopyableCode code="archived_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the agent was archived; null if it isn't.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td>The agent machine's public HTTP domain (port 8080) — the live preview. Prefers the observation (falling back to the first declared domain when 8080 was never requested); when the observation carries no domains it falls back to the domain network-cp actively serves on 8080, so a preview shows even when the observation lagged. Returns null while the machine sleeps.</td>
</tr>
<tr>
    <td><CopyableCode code="domains" /></td>
    <td><code>array</code></td>
    <td>Every public domain on the agent's machine, one per port, in the order the machine declared them.</td>
</tr>
<tr>
    <td><CopyableCode code="preview_domain" /></td>
    <td><code>string</code></td>
    <td>The agent machine's own public HTTP domain (port 8080), known whether or not the machine is up: the observed one, else derived from the machine's id as the orchestrator names it. A fork's is its own machine's, never the source's. Null without a machine.</td>
</tr>
<tr>
    <td><CopyableCode code="private_domain" /></td>
    <td><code>string</code></td>
    <td>Hostname on the environment's private network, e.g. &lt;name&gt;.railway.internal, reachable on any port from services in that environment. Null when the VM is isolated or its private endpoint isn't registered yet.</td>
</tr>
<tr>
    <td><CopyableCode code="project" /></td>
    <td><code>object</code></td>
    <td>Project object</td>
</tr>
<tr>
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>Region the agent's machine runs in. Null briefly after creation, before the machine has been placed.</td>
</tr>
<tr>
    <td><CopyableCode code="sessions" /></td>
    <td><code>array</code></td>
    <td>Coding-agent sessions, one entry per session, newest first. Kept while the agent sleeps, so it still lists what it was doing.</td>
</tr>
<tr>
    <td><CopyableCode code="source" /></td>
    <td><code>object</code></td>
    <td>Repo this agent's workspace was created from. Null for agents created without a source.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td> (CRASHED, DELETING, FAILED, RUNNING, SLEEPING, STARTING)</td>
</tr>
<tr>
    <td><CopyableCode code="viewer_can_drive" /></td>
    <td><code>boolean</code></td>
    <td>Whether the caller may use this agent's chat: its owner, anyone with MEMBER access when it has no owner, and staff with an active sudo. The same answer cloudAgentHarnessToken gives this caller, so a client can show a teammate's chat as not theirs without asking for a token it would be refused.</td>
</tr>
<tr>
    <td><CopyableCode code="work_status" /></td>
    <td><code>object</code></td>
    <td>Where the agent's work stands: its most urgent session's status. Kept while the agent sleeps.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_mine">

One row per CloudAgent. A persistent cloud agent for running coding harnesses.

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
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="console_target_id" /></td>
    <td><code>string</code></td>
    <td>Target ID for console or command execution. Null while unavailable.</td>
</tr>
<tr>
    <td><CopyableCode code="environment_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="agent_ws_url" /></td>
    <td><code>string</code></td>
    <td>WebSocket endpoint of the in-VM harness gate, for the dashboard chat. Survives sleep: the domain is stable across sleep and wake. Prefers the machine observation; when that carries no gate domain it falls back to the domain network-cp actively serves, so an agent whose observation lagged still offers chat. Null on agents created before the gate existed, or asleep/absent machines.</td>
</tr>
<tr>
    <td><CopyableCode code="archived_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the agent was archived; null if it isn't.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td>The agent machine's public HTTP domain (port 8080) — the live preview. Prefers the observation (falling back to the first declared domain when 8080 was never requested); when the observation carries no domains it falls back to the domain network-cp actively serves on 8080, so a preview shows even when the observation lagged. Returns null while the machine sleeps.</td>
</tr>
<tr>
    <td><CopyableCode code="domains" /></td>
    <td><code>array</code></td>
    <td>Every public domain on the agent's machine, one per port, in the order the machine declared them.</td>
</tr>
<tr>
    <td><CopyableCode code="preview_domain" /></td>
    <td><code>string</code></td>
    <td>The agent machine's own public HTTP domain (port 8080), known whether or not the machine is up: the observed one, else derived from the machine's id as the orchestrator names it. A fork's is its own machine's, never the source's. Null without a machine.</td>
</tr>
<tr>
    <td><CopyableCode code="private_domain" /></td>
    <td><code>string</code></td>
    <td>Hostname on the environment's private network, e.g. &lt;name&gt;.railway.internal, reachable on any port from services in that environment. Null when the VM is isolated or its private endpoint isn't registered yet.</td>
</tr>
<tr>
    <td><CopyableCode code="project" /></td>
    <td><code>object</code></td>
    <td>Project object</td>
</tr>
<tr>
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>Region the agent's machine runs in. Null briefly after creation, before the machine has been placed.</td>
</tr>
<tr>
    <td><CopyableCode code="sessions" /></td>
    <td><code>array</code></td>
    <td>Coding-agent sessions, one entry per session, newest first. Kept while the agent sleeps, so it still lists what it was doing.</td>
</tr>
<tr>
    <td><CopyableCode code="source" /></td>
    <td><code>object</code></td>
    <td>Repo this agent's workspace was created from. Null for agents created without a source.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td> (CRASHED, DELETING, FAILED, RUNNING, SLEEPING, STARTING)</td>
</tr>
<tr>
    <td><CopyableCode code="viewer_can_drive" /></td>
    <td><code>boolean</code></td>
    <td>Whether the caller may use this agent's chat: its owner, anyone with MEMBER access when it has no owner, and staff with an active sudo. The same answer cloudAgentHarnessToken gives this caller, so a client can show a teammate's chat as not theirs without asking for a token it would be refused.</td>
</tr>
<tr>
    <td><CopyableCode code="work_status" /></td>
    <td><code>object</code></td>
    <td>Where the agent's work stands: its most urgent session's status. Kept while the agent sleeps.</td>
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
    <td>A cloud agent by ID, within an environment. Null when the agent belongs to another one, so a caller cannot render an agent it has switched away from. Backed by the Railway GraphQL query cloudAgent.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td><a href="#parameter-archived"><code>archived</code></a>, <a href="#parameter-mine"><code>mine</code></a></td>
    <td>Cloud agents in an environment. Backed by the Railway GraphQL query cloudAgents.</td>
</tr>
<tr>
    <td><a href="#list_mine"><CopyableCode code="list_mine" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-archived"><code>archived</code></a></td>
    <td>Cloud agents you own, across every project and environment you can reach. The dashboard can also request workspace Scratchpad agents. Answers "where are my agents" in one request; `cloudAgents` needs one call per environment. Machine fields (`status`, `domain`, `domains`) read the last observed state in batched queries, so selecting them across many environments is fine. Backed by the Railway GraphQL query myCloudAgents.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td></td>
    <td>Create a cloud agent. Backed by the Railway GraphQL mutation cloudAgentCreate.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Delete a cloud agent. Backed by the Railway GraphQL mutation cloudAgentDelete.</td>
</tr>
<tr>
    <td><a href="#archive"><CopyableCode code="archive" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Archive a cloud agent, hiding it from lists of unarchived agents. Requires permission to manage the agent. Backed by the Railway GraphQL mutation cloudAgentArchive.</td>
</tr>
<tr>
    <td><a href="#create_scratchpad"><CopyableCode code="create_scratchpad" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-workspace_id"><code>workspace_id</code></a></td>
    <td><a href="#parameter-agent_definition"><code>agent_definition</code></a>, <a href="#parameter-context_keys"><code>context_keys</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-name_prompt"><code>name_prompt</code></a>, <a href="#parameter-source"><code>source</code></a></td>
    <td>Create an agent in a workspace's Scratchpad. Backed by the Railway GraphQL mutation cloudAgentScratchpadCreate.</td>
</tr>
<tr>
    <td><a href="#deploy"><CopyableCode code="deploy" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-path"><code>path</code></a>, <a href="#parameter-regions"><code>regions</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td>Build the agent's code inside its own VM and deploy it. Creates the named service (default: the agent's name) or reuses it. Needs an agent booted with the builder. Backed by the Railway GraphQL mutation cloudAgentDeploy.</td>
</tr>
<tr>
    <td><a href="#fork"><CopyableCode code="fork" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-name"><code>name</code></a>, <a href="#parameter-prompt"><code>prompt</code></a>, <a href="#parameter-session_id"><code>session_id</code></a>, <a href="#parameter-variables"><code>variables</code></a></td>
    <td>Duplicate a running cloud agent. With sessionId, the new agent keeps that chat and its history; without it, it starts with no chats. Backed by the Railway GraphQL mutation cloudAgentFork.</td>
</tr>
<tr>
    <td><a href="#harness_token"><CopyableCode code="harness_token" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>A token for the agent's harness gate: its WebSocket (see agentWsUrl) and its HTTP endpoints on the same host. It is valid for 5 minutes, and any request made before then can reuse it. Backed by the Railway GraphQL mutation cloudAgentHarnessToken.</td>
</tr>
<tr>
    <td><a href="#mark_seen"><CopyableCode code="mark_seen" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-cloud_agent_id"><code>cloud_agent_id</code></a></td>
    <td><a href="#parameter-session_id"><code>session_id</code></a></td>
    <td>Mark the agent's finished and failed sessions as seen, or only sessionId's. Requires permission to manage the agent. Backed by the Railway GraphQL mutation cloudAgentMarkSeen.</td>
</tr>
<tr>
    <td><a href="#output_name"><CopyableCode code="output_name" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-ask"><code>ask</code></a>, <a href="#parameter-cloud_agent_id"><code>cloud_agent_id</code></a>, <a href="#parameter-session_id"><code>session_id</code></a>, <a href="#parameter-turn_key"><code>turn_key</code></a></td>
    <td><a href="#parameter-chat_name"><code>chat_name</code></a>, <a href="#parameter-plan"><code>plan</code></a>, <a href="#parameter-reply"><code>reply</code></a></td>
    <td>Name one output of a chat (a turn that puts something out) once, by what the turn does: from what it asked, the agent's plan and, once done, its reply. A turn already named keeps its name. Null when nothing usable came of it. Requires permission to manage the agent. Backed by the Railway GraphQL mutation cloudAgentOutputName.</td>
</tr>
<tr>
    <td><a href="#promote_scratchpad"><CopyableCode code="promote_scratchpad" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-name"><code>name</code></a></td>
    <td>Promote a draft to a workspace project without deploying it. Backed by the Railway GraphQL mutation cloudAgentScratchpadPromote.</td>
</tr>
<tr>
    <td><a href="#rename_session"><CopyableCode code="rename_session" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-cloud_agent_id"><code>cloud_agent_id</code></a>, <a href="#parameter-session_id"><code>session_id</code></a>, <a href="#parameter-title"><code>title</code></a></td>
    <td></td>
    <td>Set a session's title, shown over its generated one. An empty title clears it. Backed by the Railway GraphQL mutation cloudAgentSessionRename.</td>
</tr>
<tr>
    <td><a href="#sleep"><CopyableCode code="sleep" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Sleep a running cloud agent, keeping its volume. Processes on the machine are terminated; waking re-runs its entrypoint. Backed by the Railway GraphQL mutation cloudAgentSleep.</td>
</tr>
<tr>
    <td><a href="#unarchive"><CopyableCode code="unarchive" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Restore an archived cloud agent. Requires permission to manage the agent. Backed by the Railway GraphQL mutation cloudAgentUnarchive.</td>
</tr>
<tr>
    <td><a href="#wake"><CopyableCode code="wake" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Wake a sleeping cloud agent. Backed by the Railway GraphQL mutation cloudAgentWake.</td>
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
<tr id="parameter-archived">
    <td><CopyableCode code="archived" /></td>
    <td><code>boolean</code></td>
    <td>true: only archived agents; false: only unarchived ones. By default both.</td>
</tr>
<tr id="parameter-mine">
    <td><CopyableCode code="mine" /></td>
    <td><code>boolean</code></td>
    <td>Return only the agents that belong to you. By default every agent in the environment is returned, including your teammates'.</td>
</tr>
<tr id="parameter-agent_definition">
    <td><CopyableCode code="agent_definition" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-ask">
    <td><CopyableCode code="ask" /></td>
    <td><code>string</code></td>
    <td>What that message asked; empty for a turn no person started.</td>
</tr>
<tr id="parameter-chat_name">
    <td><CopyableCode code="chat_name" /></td>
    <td><code>string</code></td>
    <td>The chat's name, to make a vague ask specific.</td>
</tr>
<tr id="parameter-cloud_agent_id">
    <td><CopyableCode code="cloud_agent_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-context_keys">
    <td><CopyableCode code="context_keys" /></td>
    <td><code>array</code></td>
    <td></td>
</tr>
<tr id="parameter-name">
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-name_prompt">
    <td><CopyableCode code="name_prompt" /></td>
    <td><code>string</code></td>
    <td>Without a name: the prompt to name the Scratchpad from. The create answers with a random name, and the project is renamed a moment later; the random name stays when none can be made.</td>
</tr>
<tr id="parameter-path">
    <td><CopyableCode code="path" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-plan">
    <td><CopyableCode code="plan" /></td>
    <td><code>array</code></td>
    <td>The steps the agent planned for the turn.</td>
</tr>
<tr id="parameter-prompt">
    <td><CopyableCode code="prompt" /></td>
    <td><code>string</code></td>
    <td>What the fork is being made to do (the first message it will be sent). With sessionId, the carried chat is named for it instead of the source's title marked as a fork.</td>
</tr>
<tr id="parameter-regions">
    <td><CopyableCode code="regions" /></td>
    <td><code>object</code></td>
    <td>Replicas per region, e.g. &#123; "us-west2": 3 &#125;. Saved on the service; omit to keep its current regions.</td>
</tr>
<tr id="parameter-reply">
    <td><CopyableCode code="reply" /></td>
    <td><code>string</code></td>
    <td>What the agent said once the turn was done; none while it works.</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-session_id">
    <td><CopyableCode code="session_id" /></td>
    <td><code>string</code></td>
    <td>The harness's session id of the chat to carry over.</td>
</tr>
<tr id="parameter-source">
    <td><CopyableCode code="source" /></td>
    <td><code>object</code></td>
    <td>JSON object of GraphQL type CloudAgentSourceInput; keys keep the API's camelCase names.</td>
</tr>
<tr id="parameter-title">
    <td><CopyableCode code="title" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-turn_key">
    <td><CopyableCode code="turn_key" /></td>
    <td><code>string</code></td>
    <td>The key of the message that started the turn, as the agent's history gives it.</td>
</tr>
<tr id="parameter-variables">
    <td><CopyableCode code="variables" /></td>
    <td><code>object</code></td>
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
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' },
        { label: 'list_mine', value: 'list_mine' }
    ]}
>
<TabItem value="get">

A cloud agent by ID, within an environment. Null when the agent belongs to another one, so a caller cannot render an agent it has switched away from. Backed by the Railway GraphQL query cloudAgent.

```sql
SELECT
id,
name,
console_target_id,
environment_id,
project_id,
agent_ws_url,
archived_at,
created_at,
domain,
domains,
preview_domain,
private_domain,
project,
region,
sessions,
source,
status,
viewer_can_drive,
work_status
FROM railway.agents.cloud_agents
WHERE environment_id = '{{ environment_id }}' -- required
AND id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list">

Cloud agents in an environment. Backed by the Railway GraphQL query cloudAgents.

```sql
SELECT
id,
name,
console_target_id,
environment_id,
project_id,
agent_ws_url,
archived_at,
created_at,
domain,
domains,
preview_domain,
private_domain,
project,
region,
sessions,
source,
status,
viewer_can_drive,
work_status
FROM railway.agents.cloud_agents
WHERE environment_id = '{{ environment_id }}' -- required
AND archived = '{{ archived }}'
AND mine = '{{ mine }}'
;
```
</TabItem>
<TabItem value="list_mine">

Cloud agents you own, across every project and environment you can reach. The dashboard can also request workspace Scratchpad agents. Answers "where are my agents" in one request; `cloudAgents` needs one call per environment. Machine fields (`status`, `domain`, `domains`) read the last observed state in batched queries, so selecting them across many environments is fine. Backed by the Railway GraphQL query myCloudAgents.

```sql
SELECT
id,
name,
console_target_id,
environment_id,
project_id,
agent_ws_url,
archived_at,
created_at,
domain,
domains,
preview_domain,
private_domain,
project,
region,
sessions,
source,
status,
viewer_can_drive,
work_status
FROM railway.agents.cloud_agents
WHERE archived = '{{ archived }}'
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

Create a cloud agent. Backed by the Railway GraphQL mutation cloudAgentCreate.

```sql
INSERT INTO railway.agents.cloud_agents (
cloud_agent_checkpoint_id,
code_endpoint,
environment_id,
name,
region,
source,
variables
)
SELECT 
'{{ cloud_agent_checkpoint_id }}',
'{{ code_endpoint }}',
'{{ environment_id }}' /* required */,
'{{ name }}',
'{{ region }}',
'{{ source }}',
'{{ variables }}'
RETURNING
id,
name,
console_target_id,
environment_id,
project_id,
agent_ws_url,
archived_at,
created_at,
domain,
domains,
preview_domain,
private_domain,
project,
region,
sessions,
source,
status,
viewer_can_drive,
work_status
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: cloud_agents
  props:
    - name: cloud_agent_checkpoint_id
      value: "{{ cloud_agent_checkpoint_id }}"
      description: |
        Create the cloud agent from an existing checkpoint.
    - name: code_endpoint
      value: "{{ code_endpoint }}"
      description: |
        Provision a code-* domain. Omit to disable, including when restoring a checkpoint or bootstrap. JSON object of GraphQL type CloudAgentCodeEndpointInput; keys keep the API's camelCase names.
    - name: environment_id
      value: "{{ environment_id }}"
    - name: name
      value: "{{ name }}"
    - name: region
      value: "{{ region }}"
      description: |
        Region to run the agent in, e.g. us-west2. Defaults to the checkpoint's region when booting from one, else the workspace's preferred region.
    - name: source
      value: "{{ source }}"
      description: |
        JSON object of GraphQL type CloudAgentSourceInput; keys keep the API's camelCase names.
    - name: variables
      value: "{{ variables }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete"
    values={[
        { label: 'delete', value: 'delete' }
    ]}
>
<TabItem value="delete">

Delete a cloud agent. Backed by the Railway GraphQL mutation cloudAgentDelete.

```sql
DELETE FROM railway.agents.cloud_agents
WHERE 
id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

<Tabs
    defaultValue="archive"
    values={[
        { label: 'archive', value: 'archive' },
        { label: 'create_scratchpad', value: 'create_scratchpad' },
        { label: 'deploy', value: 'deploy' },
        { label: 'fork', value: 'fork' },
        { label: 'harness_token', value: 'harness_token' },
        { label: 'mark_seen', value: 'mark_seen' },
        { label: 'output_name', value: 'output_name' },
        { label: 'promote_scratchpad', value: 'promote_scratchpad' },
        { label: 'rename_session', value: 'rename_session' },
        { label: 'sleep', value: 'sleep' },
        { label: 'unarchive', value: 'unarchive' },
        { label: 'wake', value: 'wake' }
    ]}
>
<TabItem value="archive">

Archive a cloud agent, hiding it from lists of unarchived agents. Requires permission to manage the agent. Backed by the Railway GraphQL mutation cloudAgentArchive.

```sql
EXEC railway.agents.cloud_agents.archive 
@id='{{ id }}' --required
;
```
</TabItem>
<TabItem value="create_scratchpad">

Create an agent in a workspace's Scratchpad. Backed by the Railway GraphQL mutation cloudAgentScratchpadCreate.

```sql
EXEC railway.agents.cloud_agents.create_scratchpad 
@workspace_id='{{ workspace_id }}', --required
@agent_definition='{{ agent_definition }}',
@context_keys='{{ context_keys }}',
@name='{{ name }}',
@name_prompt='{{ name_prompt }}',
@source='{{ source }}'
;
```
</TabItem>
<TabItem value="deploy">

Build the agent's code inside its own VM and deploy it. Creates the named service (default: the agent's name) or reuses it. Needs an agent booted with the builder. Backed by the Railway GraphQL mutation cloudAgentDeploy.

```sql
EXEC railway.agents.cloud_agents.deploy 
@id='{{ id }}', --required
@path='{{ path }}',
@regions='{{ regions }}',
@service_name='{{ service_name }}'
;
```
</TabItem>
<TabItem value="fork">

Duplicate a running cloud agent. With sessionId, the new agent keeps that chat and its history; without it, it starts with no chats. Backed by the Railway GraphQL mutation cloudAgentFork.

```sql
EXEC railway.agents.cloud_agents.fork 
@id='{{ id }}', --required
@name='{{ name }}',
@prompt='{{ prompt }}',
@session_id='{{ session_id }}',
@variables='{{ variables }}'
;
```
</TabItem>
<TabItem value="harness_token">

A token for the agent's harness gate: its WebSocket (see agentWsUrl) and its HTTP endpoints on the same host. It is valid for 5 minutes, and any request made before then can reuse it. Backed by the Railway GraphQL mutation cloudAgentHarnessToken.

```sql
EXEC railway.agents.cloud_agents.harness_token 
@environment_id='{{ environment_id }}', --required
@id='{{ id }}' --required
;
```
</TabItem>
<TabItem value="mark_seen">

Mark the agent's finished and failed sessions as seen, or only sessionId's. Requires permission to manage the agent. Backed by the Railway GraphQL mutation cloudAgentMarkSeen.

```sql
EXEC railway.agents.cloud_agents.mark_seen 
@cloud_agent_id='{{ cloud_agent_id }}', --required
@session_id='{{ session_id }}'
;
```
</TabItem>
<TabItem value="output_name">

Name one output of a chat (a turn that puts something out) once, by what the turn does: from what it asked, the agent's plan and, once done, its reply. A turn already named keeps its name. Null when nothing usable came of it. Requires permission to manage the agent. Backed by the Railway GraphQL mutation cloudAgentOutputName.

```sql
EXEC railway.agents.cloud_agents.output_name 
@ask='{{ ask }}', --required
@cloud_agent_id='{{ cloud_agent_id }}', --required
@session_id='{{ session_id }}', --required
@turn_key='{{ turn_key }}', --required
@chat_name='{{ chat_name }}',
@plan='{{ plan }}',
@reply='{{ reply }}'
;
```
</TabItem>
<TabItem value="promote_scratchpad">

Promote a draft to a workspace project without deploying it. Backed by the Railway GraphQL mutation cloudAgentScratchpadPromote.

```sql
EXEC railway.agents.cloud_agents.promote_scratchpad 
@id='{{ id }}', --required
@name='{{ name }}'
;
```
</TabItem>
<TabItem value="rename_session">

Set a session's title, shown over its generated one. An empty title clears it. Backed by the Railway GraphQL mutation cloudAgentSessionRename.

```sql
EXEC railway.agents.cloud_agents.rename_session 
@cloud_agent_id='{{ cloud_agent_id }}', --required
@session_id='{{ session_id }}', --required
@title='{{ title }}' --required
;
```
</TabItem>
<TabItem value="sleep">

Sleep a running cloud agent, keeping its volume. Processes on the machine are terminated; waking re-runs its entrypoint. Backed by the Railway GraphQL mutation cloudAgentSleep.

```sql
EXEC railway.agents.cloud_agents.sleep 
@id='{{ id }}' --required
;
```
</TabItem>
<TabItem value="unarchive">

Restore an archived cloud agent. Requires permission to manage the agent. Backed by the Railway GraphQL mutation cloudAgentUnarchive.

```sql
EXEC railway.agents.cloud_agents.unarchive 
@id='{{ id }}' --required
;
```
</TabItem>
<TabItem value="wake">

Wake a sleeping cloud agent. Backed by the Railway GraphQL mutation cloudAgentWake.

```sql
EXEC railway.agents.cloud_agents.wake 
@id='{{ id }}' --required
;
```
</TabItem>
</Tabs>
