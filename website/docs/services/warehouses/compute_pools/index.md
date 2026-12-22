--- 
title: compute_pools
hide_title: false
hide_table_of_contents: false
keywords:
  - compute_pools
  - warehouses
  - snowflake
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the compute_pools resource in the snowflake warehouses service using SQL"
custom_edit_url: null
image: /img/stackql-snowflake-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>compute_pools</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="compute_pools" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="snowflake.warehouses.compute_pools" /></td></tr>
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

Successful request.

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
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>A Snowflake object identifier. If the identifier contains spaces or special characters, the entire string must be enclosed in double quotes. Identifiers enclosed in double quotes are also case-sensitive. (pattern: <code>^"(&#91;^"&#93;|"")+"|&#91;a-zA-Z_&#93;&#91;a-zA-Z0-9_$&#93;*$</code>, example: TEST_NAME)</td>
</tr>
<tr>
    <td><CopyableCode code="active_nodes" /></td>
    <td><code>integer</code></td>
    <td>Number of currently active nodes on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="application" /></td>
    <td><code>string</code></td>
    <td>Name of the Snowflake Native App if the compute pool is created exclusively for the app.</td>
</tr>
<tr>
    <td><CopyableCode code="auto_resume" /></td>
    <td><code>boolean</code></td>
    <td>Whether Snowflake automatically resumes the compute pool when any statement that requires the compute pool is submitted.</td>
</tr>
<tr>
    <td><CopyableCode code="auto_suspend_secs" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of seconds until the compute pool automatically suspends.</td>
</tr>
<tr>
    <td><CopyableCode code="budget" /></td>
    <td><code>string</code></td>
    <td>The name of the budget monitoring the credit usage of the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="comment" /></td>
    <td><code>string</code></td>
    <td>Comment describing the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="created_on" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the compute pool was created.</td>
</tr>
<tr>
    <td><CopyableCode code="desired_nodes" /></td>
    <td><code>integer</code></td>
    <td>Number of nodes to maintain on the compute pool</td>
</tr>
<tr>
    <td><CopyableCode code="desired_nodes_expire_after" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time after which the desired nodes on the compute pool will expire.</td>
</tr>
<tr>
    <td><CopyableCode code="error_code" /></td>
    <td><code>string</code></td>
    <td>Current error the compute pool hit if any.</td>
</tr>
<tr>
    <td><CopyableCode code="idle_nodes" /></td>
    <td><code>integer</code></td>
    <td>Number of currently idle nodes on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="instance_family" /></td>
    <td><code>string</code></td>
    <td>Instance family for the compute pool. Use the /api/v2/compute-pools/instance-families endpoint to retrieve available values.</td>
</tr>
<tr>
    <td><CopyableCode code="is_exclusive" /></td>
    <td><code>boolean</code></td>
    <td>Whether a compute pool is created exclusively for a Snowflake Native App.</td>
</tr>
<tr>
    <td><CopyableCode code="max_nodes" /></td>
    <td><code>integer</code></td>
    <td>Maximum number of nodes for the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="min_nodes" /></td>
    <td><code>integer</code></td>
    <td>Minimum number of nodes for the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="num_jobs" /></td>
    <td><code>integer</code></td>
    <td>Number of jobs on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="num_services" /></td>
    <td><code>integer</code></td>
    <td>Number of services on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="optimize_for_capacity" /></td>
    <td><code>boolean</code></td>
    <td>Whether the compute pool is optimized for capacity.</td>
</tr>
<tr>
    <td><CopyableCode code="owner" /></td>
    <td><code>string</code></td>
    <td>Identifier for the current owner of the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="placement_group" /></td>
    <td><code>string</code></td>
    <td>The name of the placement group on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="resumed_on" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the compute pool was last resumed.</td>
</tr>
<tr>
    <td><CopyableCode code="state" /></td>
    <td><code>string</code></td>
    <td>Current state of the compute pool. Possible values include UNKNOWN, STARTING, IDLE, ACTIVE, STOPPING, SUSPENDED, and RESIZING. (UNKNOWN, STARTING, IDLE, ACTIVE, STOPPING, SUSPENDED, RESIZING)</td>
</tr>
<tr>
    <td><CopyableCode code="status_message" /></td>
    <td><code>string</code></td>
    <td>Current status of the compute pool if any.</td>
</tr>
<tr>
    <td><CopyableCode code="target_nodes" /></td>
    <td><code>integer</code></td>
    <td>Number of target nodes on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="updated_on" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the compute pool was last updated.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A Snowflake compute pool definition.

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
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>A Snowflake object identifier. If the identifier contains spaces or special characters, the entire string must be enclosed in double quotes. Identifiers enclosed in double quotes are also case-sensitive. (pattern: <code>^"(&#91;^"&#93;|"")+"|&#91;a-zA-Z_&#93;&#91;a-zA-Z0-9_$&#93;*$</code>, example: TEST_NAME)</td>
</tr>
<tr>
    <td><CopyableCode code="active_nodes" /></td>
    <td><code>integer</code></td>
    <td>Number of currently active nodes on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="application" /></td>
    <td><code>string</code></td>
    <td>Name of the Snowflake Native App if the compute pool is created exclusively for the app.</td>
</tr>
<tr>
    <td><CopyableCode code="auto_resume" /></td>
    <td><code>boolean</code></td>
    <td>Whether Snowflake automatically resumes the compute pool when any statement that requires the compute pool is submitted.</td>
</tr>
<tr>
    <td><CopyableCode code="auto_suspend_secs" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of seconds until the compute pool automatically suspends.</td>
</tr>
<tr>
    <td><CopyableCode code="budget" /></td>
    <td><code>string</code></td>
    <td>The name of the budget monitoring the credit usage of the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="comment" /></td>
    <td><code>string</code></td>
    <td>Comment describing the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="created_on" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the compute pool was created.</td>
</tr>
<tr>
    <td><CopyableCode code="desired_nodes" /></td>
    <td><code>integer</code></td>
    <td>Number of nodes to maintain on the compute pool</td>
</tr>
<tr>
    <td><CopyableCode code="desired_nodes_expire_after" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time after which the desired nodes on the compute pool will expire.</td>
</tr>
<tr>
    <td><CopyableCode code="error_code" /></td>
    <td><code>string</code></td>
    <td>Current error the compute pool hit if any.</td>
</tr>
<tr>
    <td><CopyableCode code="idle_nodes" /></td>
    <td><code>integer</code></td>
    <td>Number of currently idle nodes on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="instance_family" /></td>
    <td><code>string</code></td>
    <td>Instance family for the compute pool. Use the /api/v2/compute-pools/instance-families endpoint to retrieve available values.</td>
</tr>
<tr>
    <td><CopyableCode code="is_exclusive" /></td>
    <td><code>boolean</code></td>
    <td>Whether a compute pool is created exclusively for a Snowflake Native App.</td>
</tr>
<tr>
    <td><CopyableCode code="max_nodes" /></td>
    <td><code>integer</code></td>
    <td>Maximum number of nodes for the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="min_nodes" /></td>
    <td><code>integer</code></td>
    <td>Minimum number of nodes for the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="num_jobs" /></td>
    <td><code>integer</code></td>
    <td>Number of jobs on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="num_services" /></td>
    <td><code>integer</code></td>
    <td>Number of services on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="optimize_for_capacity" /></td>
    <td><code>boolean</code></td>
    <td>Whether the compute pool is optimized for capacity.</td>
</tr>
<tr>
    <td><CopyableCode code="owner" /></td>
    <td><code>string</code></td>
    <td>Identifier for the current owner of the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="placement_group" /></td>
    <td><code>string</code></td>
    <td>The name of the placement group on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="resumed_on" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the compute pool was last resumed.</td>
</tr>
<tr>
    <td><CopyableCode code="state" /></td>
    <td><code>string</code></td>
    <td>Current state of the compute pool. Possible values include UNKNOWN, STARTING, IDLE, ACTIVE, STOPPING, SUSPENDED, and RESIZING. (UNKNOWN, STARTING, IDLE, ACTIVE, STOPPING, SUSPENDED, RESIZING)</td>
</tr>
<tr>
    <td><CopyableCode code="status_message" /></td>
    <td><code>string</code></td>
    <td>Current status of the compute pool if any.</td>
</tr>
<tr>
    <td><CopyableCode code="target_nodes" /></td>
    <td><code>integer</code></td>
    <td>Number of target nodes on the compute pool.</td>
</tr>
<tr>
    <td><CopyableCode code="updated_on" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the compute pool was last updated.</td>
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
    <td><a href="#parameter-name"><code>name</code></a>, <a href="#parameter-endpoint"><code>endpoint</code></a></td>
    <td></td>
    <td>Fetches a named compute pool. You can get the name of the compute pool from the `/api/v2/compute-pools` GET request.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-endpoint"><code>endpoint</code></a></td>
    <td><a href="#parameter-like"><code>like</code></a>, <a href="#parameter-startsWith"><code>startsWith</code></a>, <a href="#parameter-showLimit"><code>showLimit</code></a></td>
    <td>Lists the compute pools under the account.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-endpoint"><code>endpoint</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-instance_family"><code>instance_family</code></a>, <a href="#parameter-min_nodes"><code>min_nodes</code></a>, <a href="#parameter-max_nodes"><code>max_nodes</code></a></td>
    <td><a href="#parameter-createMode"><code>createMode</code></a>, <a href="#parameter-initiallySuspended"><code>initiallySuspended</code></a></td>
    <td>Creates a compute pool, with standard create modifiers as query parameters. See the Compute Pool component definition for what is required to be provided in the request body.</td>
</tr>
<tr>
    <td><a href="#create_or_alter"><CopyableCode code="create_or_alter" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-compute_pool_name"><code>compute_pool_name</code></a>, <a href="#parameter-endpoint"><code>endpoint</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-instance_family"><code>instance_family</code></a>, <a href="#parameter-min_nodes"><code>min_nodes</code></a>, <a href="#parameter-max_nodes"><code>max_nodes</code></a></td>
    <td></td>
    <td>Create a (or alter an existing) compute pool. Even if the operation is just an alter, the full property set must be provided.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-name"><code>name</code></a>, <a href="#parameter-endpoint"><code>endpoint</code></a></td>
    <td><a href="#parameter-ifExists"><code>ifExists</code></a></td>
    <td>Deletes a compute pool with the given name. If you enable the `ifExists` parameter, the operation succeeds even if the object does not exist. Otherwise, a 404 failure is returned if the object does not exist.</td>
</tr>
<tr>
    <td><a href="#resume"><CopyableCode code="resume" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-name"><code>name</code></a>, <a href="#parameter-endpoint"><code>endpoint</code></a></td>
    <td></td>
    <td>Resume a compute pool, if suspended. If the specified compute pool is already running, this will cause a 400 Bad Request error.</td>
</tr>
<tr>
    <td><a href="#suspend"><CopyableCode code="suspend" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-name"><code>name</code></a>, <a href="#parameter-endpoint"><code>endpoint</code></a></td>
    <td></td>
    <td>Suspend a compute pool, if active. If the specified compute pool is already suspended, no action is taken.</td>
</tr>
<tr>
    <td><a href="#stop_all_services"><CopyableCode code="stop_all_services" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-name"><code>name</code></a>, <a href="#parameter-endpoint"><code>endpoint</code></a></td>
    <td></td>
    <td>Stops all services in the compute pool.</td>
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
<tr id="parameter-compute_pool_name">
    <td><CopyableCode code="compute_pool_name" /></td>
    <td><code>string</code></td>
    <td>Identifier (i.e. name) for the resource.</td>
</tr>
<tr id="parameter-endpoint">
    <td><CopyableCode code="endpoint" /></td>
    <td><code>string</code></td>
    <td>Organization and account identifier (orgname-accountname) (default: orgname-accountname)</td>
</tr>
<tr id="parameter-name">
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Identifier (i.e. name) for the resource.</td>
</tr>
<tr id="parameter-createMode">
    <td><CopyableCode code="createMode" /></td>
    <td><code>string</code></td>
    <td>Parameter allowing support for different modes of resource creation. Possible values include: - `errorIfExists`: Throws an error if you try to create a resource that already exists. - `orReplace`: Automatically replaces the existing resource with the current one. - `ifNotExists`: Creates a new resource when an alter is requested for a non-existent resource.</td>
</tr>
<tr id="parameter-ifExists">
    <td><CopyableCode code="ifExists" /></td>
    <td><code>boolean</code></td>
    <td>Parameter that specifies how to handle the request for a resource that does not exist: - `true`: The endpoint does not throw an error if the resource does not exist. It returns a 200 success response, but does not take any action on the resource. - `false`: The endpoint throws an error if the resource doesn't exist.</td>
</tr>
<tr id="parameter-initiallySuspended">
    <td><CopyableCode code="initiallySuspended" /></td>
    <td><code>boolean</code></td>
    <td>Specifies whether the compute pool is created initially in the suspended state.</td>
</tr>
<tr id="parameter-like">
    <td><CopyableCode code="like" /></td>
    <td><code>string</code></td>
    <td>Parameter to filter the command output by resource name. Uses case-insensitive pattern matching, with support for SQL wildcard characters.</td>
</tr>
<tr id="parameter-showLimit">
    <td><CopyableCode code="showLimit" /></td>
    <td><code>integer</code></td>
    <td>Parameter to limit the maximum number of rows returned by a command.</td>
</tr>
<tr id="parameter-startsWith">
    <td><CopyableCode code="startsWith" /></td>
    <td><code>string</code></td>
    <td>Parameter to filter the command output based on the string of characters that appear at the beginning of the object name. Uses case-sensitive pattern matching.</td>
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

Fetches a named compute pool. You can get the name of the compute pool from the `/api/v2/compute-pools` GET request.

```sql
SELECT
name,
active_nodes,
application,
auto_resume,
auto_suspend_secs,
budget,
comment,
created_on,
desired_nodes,
desired_nodes_expire_after,
error_code,
idle_nodes,
instance_family,
is_exclusive,
max_nodes,
min_nodes,
num_jobs,
num_services,
optimize_for_capacity,
owner,
placement_group,
resumed_on,
state,
status_message,
target_nodes,
updated_on
FROM snowflake.warehouses.compute_pools
WHERE name = '{{ name }}' -- required
AND endpoint = '{{ endpoint }}' -- required
;
```
</TabItem>
<TabItem value="list">

Lists the compute pools under the account.

```sql
SELECT
name,
active_nodes,
application,
auto_resume,
auto_suspend_secs,
budget,
comment,
created_on,
desired_nodes,
desired_nodes_expire_after,
error_code,
idle_nodes,
instance_family,
is_exclusive,
max_nodes,
min_nodes,
num_jobs,
num_services,
optimize_for_capacity,
owner,
placement_group,
resumed_on,
state,
status_message,
target_nodes,
updated_on
FROM snowflake.warehouses.compute_pools
WHERE endpoint = '{{ endpoint }}' -- required
AND "like" = '{{ like }}'
AND startsWith = '{{ startsWith }}'
AND showLimit = '{{ showLimit }}'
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

Creates a compute pool, with standard create modifiers as query parameters. See the Compute Pool component definition for what is required to be provided in the request body.

```sql
INSERT INTO snowflake.warehouses.compute_pools (
name,
min_nodes,
max_nodes,
instance_family,
auto_resume,
comment,
auto_suspend_secs,
endpoint,
createMode,
initiallySuspended
)
SELECT 
'{{ name }}' /* required */,
{{ min_nodes }} /* required */,
{{ max_nodes }} /* required */,
'{{ instance_family }}' /* required */,
{{ auto_resume }},
'{{ comment }}',
{{ auto_suspend_secs }},
'{{ endpoint }}',
'{{ createMode }}',
'{{ initiallySuspended }}'
RETURNING
status
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: compute_pools
  props:
    - name: endpoint
      value: "{{ endpoint }}"
      description: Required parameter for the compute_pools resource.
    - name: name
      value: "{{ name }}"
      description: |
        A Snowflake object identifier. If the identifier contains spaces or special characters, the entire string must be enclosed in double quotes. Identifiers enclosed in double quotes are also case-sensitive.
    - name: min_nodes
      value: {{ min_nodes }}
      description: |
        Minimum number of nodes for the compute pool.
    - name: max_nodes
      value: {{ max_nodes }}
      description: |
        Maximum number of nodes for the compute pool.
    - name: instance_family
      value: "{{ instance_family }}"
      description: |
        Instance family for the compute pool. Use the /api/v2/compute-pools/instance-families endpoint to retrieve available values.
    - name: auto_resume
      value: {{ auto_resume }}
      description: |
        Whether Snowflake automatically resumes the compute pool when any statement that requires the compute pool is submitted.
    - name: comment
      value: "{{ comment }}"
      description: |
        Comment describing the compute pool.
    - name: auto_suspend_secs
      value: {{ auto_suspend_secs }}
      description: |
        Number of seconds until the compute pool automatically suspends.
    - name: createMode
      value: "{{ createMode }}"
      description: Parameter allowing support for different modes of resource creation. Possible values include: - \`errorIfExists\`: Throws an error if you try to create a resource that already exists. - \`orReplace\`: Automatically replaces the existing resource with the current one. - \`ifNotExists\`: Creates a new resource when an alter is requested for a non-existent resource.
      description: Parameter allowing support for different modes of resource creation. Possible values include: - \`errorIfExists\`: Throws an error if you try to create a resource that already exists. - \`orReplace\`: Automatically replaces the existing resource with the current one. - \`ifNotExists\`: Creates a new resource when an alter is requested for a non-existent resource.
    - name: initiallySuspended
      value: {{ initiallySuspended }}
      description: Specifies whether the compute pool is created initially in the suspended state.
      description: Specifies whether the compute pool is created initially in the suspended state.
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="create_or_alter"
    values={[
        { label: 'create_or_alter', value: 'create_or_alter' }
    ]}
>
<TabItem value="create_or_alter">

Create a (or alter an existing) compute pool. Even if the operation is just an alter, the full property set must be provided.

```sql
REPLACE snowflake.warehouses.compute_pools
SET 
name = '{{ name }}',
min_nodes = {{ min_nodes }},
max_nodes = {{ max_nodes }},
instance_family = '{{ instance_family }}',
auto_resume = {{ auto_resume }},
comment = '{{ comment }}',
auto_suspend_secs = {{ auto_suspend_secs }}
WHERE 
compute_pool_name = '{{ compute_pool_name }}' --required
AND endpoint = '{{ endpoint }}' --required
AND name = '{{ name }}' --required
AND instance_family = '{{ instance_family }}' --required
AND min_nodes = '{{ min_nodes }}' --required
AND max_nodes = '{{ max_nodes }}' --required
RETURNING
status;
```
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

Deletes a compute pool with the given name. If you enable the `ifExists` parameter, the operation succeeds even if the object does not exist. Otherwise, a 404 failure is returned if the object does not exist.

```sql
DELETE FROM snowflake.warehouses.compute_pools
WHERE name = '{{ name }}' --required
AND endpoint = '{{ endpoint }}' --required
AND ifExists = '{{ ifExists }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

<Tabs
    defaultValue="resume"
    values={[
        { label: 'resume', value: 'resume' },
        { label: 'suspend', value: 'suspend' },
        { label: 'stop_all_services', value: 'stop_all_services' }
    ]}
>
<TabItem value="resume">

Resume a compute pool, if suspended. If the specified compute pool is already running, this will cause a 400 Bad Request error.

```sql
EXEC snowflake.warehouses.compute_pools.resume 
@name='{{ name }}' --required, 
@endpoint='{{ endpoint }}' --required
;
```
</TabItem>
<TabItem value="suspend">

Suspend a compute pool, if active. If the specified compute pool is already suspended, no action is taken.

```sql
EXEC snowflake.warehouses.compute_pools.suspend 
@name='{{ name }}' --required, 
@endpoint='{{ endpoint }}' --required
;
```
</TabItem>
<TabItem value="stop_all_services">

Stops all services in the compute pool.

```sql
EXEC snowflake.warehouses.compute_pools.stop_all_services 
@name='{{ name }}' --required, 
@endpoint='{{ endpoint }}' --required
;
```
</TabItem>
</Tabs>
