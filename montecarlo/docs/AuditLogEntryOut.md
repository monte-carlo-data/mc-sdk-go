# AuditLogEntryOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the event. | 
**EventTime** | **time.Time** | When the call started. | 
**EventType** | [**AuditLogEventType**](AuditLogEventType.md) | The kind of event. | 
**ActorType** | [**AuditLogActorType**](AuditLogActorType.md) | The kind of identity that acted. | 
**ActorEmail** | **string** | The email of the identity that acted. Every Monte Carlo AI agent is reported under one shared address. | 
**ActorFirstName** | **NullableString** | The first name of the identity that acted, at the time of the event. | 
**ActorLastName** | **NullableString** | The last name of the identity that acted, at the time of the event. | 
**Outcome** | [**AuditLogOutcome**](AuditLogOutcome.md) | The result of the call. | 
**StatusCode** | **NullableInt32** | The HTTP status code of the response. Null when none was recorded. | 
**ClientIp** | **NullableString** | The IP address the call came from. | 
**RequestId** | **NullableString** | The ID of the request. | 
**RequestSource** | **NullableString** | Where the call came from, such as &#x60;Web&#x60;, &#x60;MCP&#x60; or &#x60;Programmatic&#x60;. | 
**ApiProtocol** | [**NullableAuditLogApiProtocol**](AuditLogApiProtocol.md) | The protocol of the call. Null for sign-ins and sign-outs. | 
**ApiName** | **NullableString** | The GraphQL field, REST operation ID or MCP tool name that was called. | 
**ApiIsQuery** | **NullableBool** | True for a read-only call. | 
**Url** | **NullableString** | The REST path, or the page a GraphQL call was made from. | 
**ObjectRefs** | [**[]AuditLogObjectRefOut**](AuditLogObjectRefOut.md) | The IDs the call received. Empty when it received none. | 
**AgentActivity** | [**NullableAuditLogAgentActivityOut**](AuditLogAgentActivityOut.md) | Details of an agent&#39;s tool call. Null for other events. | 
**IsLegacy** | **bool** | True for an entry recorded before server-side audit logging, copied from the earlier audit log. | 

## Methods

### NewAuditLogEntryOut

`func NewAuditLogEntryOut(id string, eventTime time.Time, eventType AuditLogEventType, actorType AuditLogActorType, actorEmail string, actorFirstName NullableString, actorLastName NullableString, outcome AuditLogOutcome, statusCode NullableInt32, clientIp NullableString, requestId NullableString, requestSource NullableString, apiProtocol NullableAuditLogApiProtocol, apiName NullableString, apiIsQuery NullableBool, url NullableString, objectRefs []AuditLogObjectRefOut, agentActivity NullableAuditLogAgentActivityOut, isLegacy bool, ) *AuditLogEntryOut`

NewAuditLogEntryOut instantiates a new AuditLogEntryOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuditLogEntryOutWithDefaults

`func NewAuditLogEntryOutWithDefaults() *AuditLogEntryOut`

NewAuditLogEntryOutWithDefaults instantiates a new AuditLogEntryOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AuditLogEntryOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AuditLogEntryOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AuditLogEntryOut) SetId(v string)`

SetId sets Id field to given value.


### GetEventTime

`func (o *AuditLogEntryOut) GetEventTime() time.Time`

GetEventTime returns the EventTime field if non-nil, zero value otherwise.

### GetEventTimeOk

`func (o *AuditLogEntryOut) GetEventTimeOk() (*time.Time, bool)`

GetEventTimeOk returns a tuple with the EventTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventTime

`func (o *AuditLogEntryOut) SetEventTime(v time.Time)`

SetEventTime sets EventTime field to given value.


### GetEventType

`func (o *AuditLogEntryOut) GetEventType() AuditLogEventType`

GetEventType returns the EventType field if non-nil, zero value otherwise.

### GetEventTypeOk

`func (o *AuditLogEntryOut) GetEventTypeOk() (*AuditLogEventType, bool)`

GetEventTypeOk returns a tuple with the EventType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventType

`func (o *AuditLogEntryOut) SetEventType(v AuditLogEventType)`

SetEventType sets EventType field to given value.


### GetActorType

`func (o *AuditLogEntryOut) GetActorType() AuditLogActorType`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *AuditLogEntryOut) GetActorTypeOk() (*AuditLogActorType, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *AuditLogEntryOut) SetActorType(v AuditLogActorType)`

SetActorType sets ActorType field to given value.


### GetActorEmail

`func (o *AuditLogEntryOut) GetActorEmail() string`

GetActorEmail returns the ActorEmail field if non-nil, zero value otherwise.

### GetActorEmailOk

`func (o *AuditLogEntryOut) GetActorEmailOk() (*string, bool)`

GetActorEmailOk returns a tuple with the ActorEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorEmail

`func (o *AuditLogEntryOut) SetActorEmail(v string)`

SetActorEmail sets ActorEmail field to given value.


### GetActorFirstName

`func (o *AuditLogEntryOut) GetActorFirstName() string`

GetActorFirstName returns the ActorFirstName field if non-nil, zero value otherwise.

### GetActorFirstNameOk

`func (o *AuditLogEntryOut) GetActorFirstNameOk() (*string, bool)`

GetActorFirstNameOk returns a tuple with the ActorFirstName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorFirstName

`func (o *AuditLogEntryOut) SetActorFirstName(v string)`

SetActorFirstName sets ActorFirstName field to given value.


### SetActorFirstNameNil

`func (o *AuditLogEntryOut) SetActorFirstNameNil(b bool)`

 SetActorFirstNameNil sets the value for ActorFirstName to be an explicit nil

### UnsetActorFirstName
`func (o *AuditLogEntryOut) UnsetActorFirstName()`

UnsetActorFirstName ensures that no value is present for ActorFirstName, not even an explicit nil
### GetActorLastName

`func (o *AuditLogEntryOut) GetActorLastName() string`

GetActorLastName returns the ActorLastName field if non-nil, zero value otherwise.

### GetActorLastNameOk

`func (o *AuditLogEntryOut) GetActorLastNameOk() (*string, bool)`

GetActorLastNameOk returns a tuple with the ActorLastName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorLastName

`func (o *AuditLogEntryOut) SetActorLastName(v string)`

SetActorLastName sets ActorLastName field to given value.


### SetActorLastNameNil

`func (o *AuditLogEntryOut) SetActorLastNameNil(b bool)`

 SetActorLastNameNil sets the value for ActorLastName to be an explicit nil

### UnsetActorLastName
`func (o *AuditLogEntryOut) UnsetActorLastName()`

UnsetActorLastName ensures that no value is present for ActorLastName, not even an explicit nil
### GetOutcome

`func (o *AuditLogEntryOut) GetOutcome() AuditLogOutcome`

GetOutcome returns the Outcome field if non-nil, zero value otherwise.

### GetOutcomeOk

`func (o *AuditLogEntryOut) GetOutcomeOk() (*AuditLogOutcome, bool)`

GetOutcomeOk returns a tuple with the Outcome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcome

`func (o *AuditLogEntryOut) SetOutcome(v AuditLogOutcome)`

SetOutcome sets Outcome field to given value.


### GetStatusCode

`func (o *AuditLogEntryOut) GetStatusCode() int32`

GetStatusCode returns the StatusCode field if non-nil, zero value otherwise.

### GetStatusCodeOk

`func (o *AuditLogEntryOut) GetStatusCodeOk() (*int32, bool)`

GetStatusCodeOk returns a tuple with the StatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusCode

`func (o *AuditLogEntryOut) SetStatusCode(v int32)`

SetStatusCode sets StatusCode field to given value.


### SetStatusCodeNil

`func (o *AuditLogEntryOut) SetStatusCodeNil(b bool)`

 SetStatusCodeNil sets the value for StatusCode to be an explicit nil

### UnsetStatusCode
`func (o *AuditLogEntryOut) UnsetStatusCode()`

UnsetStatusCode ensures that no value is present for StatusCode, not even an explicit nil
### GetClientIp

`func (o *AuditLogEntryOut) GetClientIp() string`

GetClientIp returns the ClientIp field if non-nil, zero value otherwise.

### GetClientIpOk

`func (o *AuditLogEntryOut) GetClientIpOk() (*string, bool)`

GetClientIpOk returns a tuple with the ClientIp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientIp

`func (o *AuditLogEntryOut) SetClientIp(v string)`

SetClientIp sets ClientIp field to given value.


### SetClientIpNil

`func (o *AuditLogEntryOut) SetClientIpNil(b bool)`

 SetClientIpNil sets the value for ClientIp to be an explicit nil

### UnsetClientIp
`func (o *AuditLogEntryOut) UnsetClientIp()`

UnsetClientIp ensures that no value is present for ClientIp, not even an explicit nil
### GetRequestId

`func (o *AuditLogEntryOut) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *AuditLogEntryOut) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *AuditLogEntryOut) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.


### SetRequestIdNil

`func (o *AuditLogEntryOut) SetRequestIdNil(b bool)`

 SetRequestIdNil sets the value for RequestId to be an explicit nil

### UnsetRequestId
`func (o *AuditLogEntryOut) UnsetRequestId()`

UnsetRequestId ensures that no value is present for RequestId, not even an explicit nil
### GetRequestSource

`func (o *AuditLogEntryOut) GetRequestSource() string`

GetRequestSource returns the RequestSource field if non-nil, zero value otherwise.

### GetRequestSourceOk

`func (o *AuditLogEntryOut) GetRequestSourceOk() (*string, bool)`

GetRequestSourceOk returns a tuple with the RequestSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestSource

`func (o *AuditLogEntryOut) SetRequestSource(v string)`

SetRequestSource sets RequestSource field to given value.


### SetRequestSourceNil

`func (o *AuditLogEntryOut) SetRequestSourceNil(b bool)`

 SetRequestSourceNil sets the value for RequestSource to be an explicit nil

### UnsetRequestSource
`func (o *AuditLogEntryOut) UnsetRequestSource()`

UnsetRequestSource ensures that no value is present for RequestSource, not even an explicit nil
### GetApiProtocol

`func (o *AuditLogEntryOut) GetApiProtocol() AuditLogApiProtocol`

GetApiProtocol returns the ApiProtocol field if non-nil, zero value otherwise.

### GetApiProtocolOk

`func (o *AuditLogEntryOut) GetApiProtocolOk() (*AuditLogApiProtocol, bool)`

GetApiProtocolOk returns a tuple with the ApiProtocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiProtocol

`func (o *AuditLogEntryOut) SetApiProtocol(v AuditLogApiProtocol)`

SetApiProtocol sets ApiProtocol field to given value.


### SetApiProtocolNil

`func (o *AuditLogEntryOut) SetApiProtocolNil(b bool)`

 SetApiProtocolNil sets the value for ApiProtocol to be an explicit nil

### UnsetApiProtocol
`func (o *AuditLogEntryOut) UnsetApiProtocol()`

UnsetApiProtocol ensures that no value is present for ApiProtocol, not even an explicit nil
### GetApiName

`func (o *AuditLogEntryOut) GetApiName() string`

GetApiName returns the ApiName field if non-nil, zero value otherwise.

### GetApiNameOk

`func (o *AuditLogEntryOut) GetApiNameOk() (*string, bool)`

GetApiNameOk returns a tuple with the ApiName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiName

`func (o *AuditLogEntryOut) SetApiName(v string)`

SetApiName sets ApiName field to given value.


### SetApiNameNil

`func (o *AuditLogEntryOut) SetApiNameNil(b bool)`

 SetApiNameNil sets the value for ApiName to be an explicit nil

### UnsetApiName
`func (o *AuditLogEntryOut) UnsetApiName()`

UnsetApiName ensures that no value is present for ApiName, not even an explicit nil
### GetApiIsQuery

`func (o *AuditLogEntryOut) GetApiIsQuery() bool`

GetApiIsQuery returns the ApiIsQuery field if non-nil, zero value otherwise.

### GetApiIsQueryOk

`func (o *AuditLogEntryOut) GetApiIsQueryOk() (*bool, bool)`

GetApiIsQueryOk returns a tuple with the ApiIsQuery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiIsQuery

`func (o *AuditLogEntryOut) SetApiIsQuery(v bool)`

SetApiIsQuery sets ApiIsQuery field to given value.


### SetApiIsQueryNil

`func (o *AuditLogEntryOut) SetApiIsQueryNil(b bool)`

 SetApiIsQueryNil sets the value for ApiIsQuery to be an explicit nil

### UnsetApiIsQuery
`func (o *AuditLogEntryOut) UnsetApiIsQuery()`

UnsetApiIsQuery ensures that no value is present for ApiIsQuery, not even an explicit nil
### GetUrl

`func (o *AuditLogEntryOut) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *AuditLogEntryOut) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *AuditLogEntryOut) SetUrl(v string)`

SetUrl sets Url field to given value.


### SetUrlNil

`func (o *AuditLogEntryOut) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *AuditLogEntryOut) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetObjectRefs

`func (o *AuditLogEntryOut) GetObjectRefs() []AuditLogObjectRefOut`

GetObjectRefs returns the ObjectRefs field if non-nil, zero value otherwise.

### GetObjectRefsOk

`func (o *AuditLogEntryOut) GetObjectRefsOk() (*[]AuditLogObjectRefOut, bool)`

GetObjectRefsOk returns a tuple with the ObjectRefs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectRefs

`func (o *AuditLogEntryOut) SetObjectRefs(v []AuditLogObjectRefOut)`

SetObjectRefs sets ObjectRefs field to given value.


### GetAgentActivity

`func (o *AuditLogEntryOut) GetAgentActivity() AuditLogAgentActivityOut`

GetAgentActivity returns the AgentActivity field if non-nil, zero value otherwise.

### GetAgentActivityOk

`func (o *AuditLogEntryOut) GetAgentActivityOk() (*AuditLogAgentActivityOut, bool)`

GetAgentActivityOk returns a tuple with the AgentActivity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentActivity

`func (o *AuditLogEntryOut) SetAgentActivity(v AuditLogAgentActivityOut)`

SetAgentActivity sets AgentActivity field to given value.


### SetAgentActivityNil

`func (o *AuditLogEntryOut) SetAgentActivityNil(b bool)`

 SetAgentActivityNil sets the value for AgentActivity to be an explicit nil

### UnsetAgentActivity
`func (o *AuditLogEntryOut) UnsetAgentActivity()`

UnsetAgentActivity ensures that no value is present for AgentActivity, not even an explicit nil
### GetIsLegacy

`func (o *AuditLogEntryOut) GetIsLegacy() bool`

GetIsLegacy returns the IsLegacy field if non-nil, zero value otherwise.

### GetIsLegacyOk

`func (o *AuditLogEntryOut) GetIsLegacyOk() (*bool, bool)`

GetIsLegacyOk returns a tuple with the IsLegacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsLegacy

`func (o *AuditLogEntryOut) SetIsLegacy(v bool)`

SetIsLegacy sets IsLegacy field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


