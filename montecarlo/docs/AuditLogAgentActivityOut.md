# AuditLogAgentActivityOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentId** | **NullableString** | The name of the agent: &#x60;operations&#x60;, &#x60;troubleshooting&#x60;, &#x60;monitoring&#x60;, &#x60;triage&#x60;, &#x60;monitor_tuning&#x60;, &#x60;cost&#x60;, &#x60;performance&#x60;, &#x60;pr&#x60;, &#x60;remediation&#x60; or &#x60;health&#x60;. Other values may appear. | 
**ThreadId** | **NullableString** | The ID of the agent run&#39;s conversation thread. | 
**Surface** | **NullableString** | Where the request entered: &#x60;web_ui&#x60;, &#x60;slack&#x60;, &#x60;msteams&#x60;, &#x60;mcp&#x60;, &#x60;api&#x60; or &#x60;in_product&#x60;. | 
**IsAutomated** | **NullableBool** | True for an automated agent run, false for a run a user started. Null when unknown. | 
**ToolName** | **NullableString** | The name of the tool the agent called. | 
**ToolSource** | **NullableString** | Where the tool lives: &#x60;customer_mcp&#x60; for a tool on an MCP server your account defined. | 
**Access** | **NullableString** | &#x60;read&#x60; or &#x60;write&#x60;, from the tool&#39;s read-only hint. Null when the server gives no hint. | 
**Outcome** | **NullableString** | The result of the call: &#x60;success&#x60;, &#x60;error&#x60; or &#x60;cancelled&#x60;. | 
**ServerId** | **NullableString** | The ID of the MCP server. Set only for a tool on an MCP server your account defined. | 

## Methods

### NewAuditLogAgentActivityOut

`func NewAuditLogAgentActivityOut(agentId NullableString, threadId NullableString, surface NullableString, isAutomated NullableBool, toolName NullableString, toolSource NullableString, access NullableString, outcome NullableString, serverId NullableString, ) *AuditLogAgentActivityOut`

NewAuditLogAgentActivityOut instantiates a new AuditLogAgentActivityOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuditLogAgentActivityOutWithDefaults

`func NewAuditLogAgentActivityOutWithDefaults() *AuditLogAgentActivityOut`

NewAuditLogAgentActivityOutWithDefaults instantiates a new AuditLogAgentActivityOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAgentId

`func (o *AuditLogAgentActivityOut) GetAgentId() string`

GetAgentId returns the AgentId field if non-nil, zero value otherwise.

### GetAgentIdOk

`func (o *AuditLogAgentActivityOut) GetAgentIdOk() (*string, bool)`

GetAgentIdOk returns a tuple with the AgentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentId

`func (o *AuditLogAgentActivityOut) SetAgentId(v string)`

SetAgentId sets AgentId field to given value.


### SetAgentIdNil

`func (o *AuditLogAgentActivityOut) SetAgentIdNil(b bool)`

 SetAgentIdNil sets the value for AgentId to be an explicit nil

### UnsetAgentId
`func (o *AuditLogAgentActivityOut) UnsetAgentId()`

UnsetAgentId ensures that no value is present for AgentId, not even an explicit nil
### GetThreadId

`func (o *AuditLogAgentActivityOut) GetThreadId() string`

GetThreadId returns the ThreadId field if non-nil, zero value otherwise.

### GetThreadIdOk

`func (o *AuditLogAgentActivityOut) GetThreadIdOk() (*string, bool)`

GetThreadIdOk returns a tuple with the ThreadId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreadId

`func (o *AuditLogAgentActivityOut) SetThreadId(v string)`

SetThreadId sets ThreadId field to given value.


### SetThreadIdNil

`func (o *AuditLogAgentActivityOut) SetThreadIdNil(b bool)`

 SetThreadIdNil sets the value for ThreadId to be an explicit nil

### UnsetThreadId
`func (o *AuditLogAgentActivityOut) UnsetThreadId()`

UnsetThreadId ensures that no value is present for ThreadId, not even an explicit nil
### GetSurface

`func (o *AuditLogAgentActivityOut) GetSurface() string`

GetSurface returns the Surface field if non-nil, zero value otherwise.

### GetSurfaceOk

`func (o *AuditLogAgentActivityOut) GetSurfaceOk() (*string, bool)`

GetSurfaceOk returns a tuple with the Surface field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSurface

`func (o *AuditLogAgentActivityOut) SetSurface(v string)`

SetSurface sets Surface field to given value.


### SetSurfaceNil

`func (o *AuditLogAgentActivityOut) SetSurfaceNil(b bool)`

 SetSurfaceNil sets the value for Surface to be an explicit nil

### UnsetSurface
`func (o *AuditLogAgentActivityOut) UnsetSurface()`

UnsetSurface ensures that no value is present for Surface, not even an explicit nil
### GetIsAutomated

`func (o *AuditLogAgentActivityOut) GetIsAutomated() bool`

GetIsAutomated returns the IsAutomated field if non-nil, zero value otherwise.

### GetIsAutomatedOk

`func (o *AuditLogAgentActivityOut) GetIsAutomatedOk() (*bool, bool)`

GetIsAutomatedOk returns a tuple with the IsAutomated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAutomated

`func (o *AuditLogAgentActivityOut) SetIsAutomated(v bool)`

SetIsAutomated sets IsAutomated field to given value.


### SetIsAutomatedNil

`func (o *AuditLogAgentActivityOut) SetIsAutomatedNil(b bool)`

 SetIsAutomatedNil sets the value for IsAutomated to be an explicit nil

### UnsetIsAutomated
`func (o *AuditLogAgentActivityOut) UnsetIsAutomated()`

UnsetIsAutomated ensures that no value is present for IsAutomated, not even an explicit nil
### GetToolName

`func (o *AuditLogAgentActivityOut) GetToolName() string`

GetToolName returns the ToolName field if non-nil, zero value otherwise.

### GetToolNameOk

`func (o *AuditLogAgentActivityOut) GetToolNameOk() (*string, bool)`

GetToolNameOk returns a tuple with the ToolName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolName

`func (o *AuditLogAgentActivityOut) SetToolName(v string)`

SetToolName sets ToolName field to given value.


### SetToolNameNil

`func (o *AuditLogAgentActivityOut) SetToolNameNil(b bool)`

 SetToolNameNil sets the value for ToolName to be an explicit nil

### UnsetToolName
`func (o *AuditLogAgentActivityOut) UnsetToolName()`

UnsetToolName ensures that no value is present for ToolName, not even an explicit nil
### GetToolSource

`func (o *AuditLogAgentActivityOut) GetToolSource() string`

GetToolSource returns the ToolSource field if non-nil, zero value otherwise.

### GetToolSourceOk

`func (o *AuditLogAgentActivityOut) GetToolSourceOk() (*string, bool)`

GetToolSourceOk returns a tuple with the ToolSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolSource

`func (o *AuditLogAgentActivityOut) SetToolSource(v string)`

SetToolSource sets ToolSource field to given value.


### SetToolSourceNil

`func (o *AuditLogAgentActivityOut) SetToolSourceNil(b bool)`

 SetToolSourceNil sets the value for ToolSource to be an explicit nil

### UnsetToolSource
`func (o *AuditLogAgentActivityOut) UnsetToolSource()`

UnsetToolSource ensures that no value is present for ToolSource, not even an explicit nil
### GetAccess

`func (o *AuditLogAgentActivityOut) GetAccess() string`

GetAccess returns the Access field if non-nil, zero value otherwise.

### GetAccessOk

`func (o *AuditLogAgentActivityOut) GetAccessOk() (*string, bool)`

GetAccessOk returns a tuple with the Access field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccess

`func (o *AuditLogAgentActivityOut) SetAccess(v string)`

SetAccess sets Access field to given value.


### SetAccessNil

`func (o *AuditLogAgentActivityOut) SetAccessNil(b bool)`

 SetAccessNil sets the value for Access to be an explicit nil

### UnsetAccess
`func (o *AuditLogAgentActivityOut) UnsetAccess()`

UnsetAccess ensures that no value is present for Access, not even an explicit nil
### GetOutcome

`func (o *AuditLogAgentActivityOut) GetOutcome() string`

GetOutcome returns the Outcome field if non-nil, zero value otherwise.

### GetOutcomeOk

`func (o *AuditLogAgentActivityOut) GetOutcomeOk() (*string, bool)`

GetOutcomeOk returns a tuple with the Outcome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcome

`func (o *AuditLogAgentActivityOut) SetOutcome(v string)`

SetOutcome sets Outcome field to given value.


### SetOutcomeNil

`func (o *AuditLogAgentActivityOut) SetOutcomeNil(b bool)`

 SetOutcomeNil sets the value for Outcome to be an explicit nil

### UnsetOutcome
`func (o *AuditLogAgentActivityOut) UnsetOutcome()`

UnsetOutcome ensures that no value is present for Outcome, not even an explicit nil
### GetServerId

`func (o *AuditLogAgentActivityOut) GetServerId() string`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *AuditLogAgentActivityOut) GetServerIdOk() (*string, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *AuditLogAgentActivityOut) SetServerId(v string)`

SetServerId sets ServerId field to given value.


### SetServerIdNil

`func (o *AuditLogAgentActivityOut) SetServerIdNil(b bool)`

 SetServerIdNil sets the value for ServerId to be an explicit nil

### UnsetServerId
`func (o *AuditLogAgentActivityOut) UnsetServerId()`

UnsetServerId ensures that no value is present for ServerId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


