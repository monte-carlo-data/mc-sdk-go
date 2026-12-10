# ServiceNowNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**InstanceName** | **string** | Your ServiceNow instance, as in &#x60;https://&lt;instance_name&gt;.service-now.com&#x60;. | 
**AuthType** | [**ServiceNowAuthType**](ServiceNowAuthType.md) | How Monte Carlo signs in to ServiceNow. | 
**Username** | **NullableString** | The ServiceNow user Monte Carlo signs in as, with &#x60;USERNAME_PASSWORD&#x60;. Null otherwise. | 
**OauthClientId** | **NullableString** | The OAuth client ID, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Null otherwise. | 
**OauthTokenEndpoint** | **NullableString** | Where Monte Carlo exchanges the OAuth client credentials for a token. Null uses the instance&#39;s own &#x60;oauth_token.do&#x60;. | 
**ApiBaseUrl** | **NullableString** | The base address of the ServiceNow REST API. Null uses the instance&#39;s &#x60;api/now/&#x60;. | 
**DefaultIncidentFields** | **NullableString** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Null when none are set. | 
**WebhookEnabled** | **bool** | Whether Monte Carlo accepts incident updates from ServiceNow&#39;s webhook. | 
**StateMappings** | **NullableString** | How ServiceNow incident states set alert status, as a JSON array of objects with &#x60;servicenow_incident_state&#x60;, a list of state values, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Null when none are set. | 
**StatusMappings** | **NullableString** | How alert statuses set the ServiceNow incident state, as a JSON array of objects with &#x60;incident_feedback&#x60;, a list of alert statuses, and &#x60;servicenow_incident_state&#x60;, one state value. Null when none are set. | 
**IncidentLinkUrlPattern** | **NullableString** | An address for links to incidents, with &#x60;{incident_sys_id}&#x60; or &#x60;{incident_number}&#x60; in it. Null links to the incident on the instance. | 
**CreateIncidents** | **bool** | Whether Monte Carlo creates incidents. When false, it creates events that ServiceNow can promote to incidents. | 
**SetDescriptionField** | **bool** | Whether Monte Carlo writes the alert to the incident&#39;s &#x60;description&#x60; field, rather than its comments. | 
**SupportsUserTable** | **bool** | Whether the credentials can read the user table. &#x60;USERNAME_PASSWORD&#x60; needs it. | 
**SupportsFetchFields** | **bool** | Whether the credentials can read the incident table&#39;s field definitions. | 
**SupportsFetchIncident** | **bool** | Whether the credentials can read incidents after creating them. | 
**WebhookUrl** | **NullableString** | The address to configure as the target of a ServiceNow webhook, so incident updates reach Monte Carlo. Keep it private. | 
**CreatedBy** | **NullableString** | Email of the person who added the integration. Null when unknown. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedBy** | **NullableString** | Email of the person who last changed the integration. Null when unknown. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewServiceNowNotificationIntegrationOut

`func NewServiceNowNotificationIntegrationOut(id string, name string, instanceName string, authType ServiceNowAuthType, username NullableString, oauthClientId NullableString, oauthTokenEndpoint NullableString, apiBaseUrl NullableString, defaultIncidentFields NullableString, webhookEnabled bool, stateMappings NullableString, statusMappings NullableString, incidentLinkUrlPattern NullableString, createIncidents bool, setDescriptionField bool, supportsUserTable bool, supportsFetchFields bool, supportsFetchIncident bool, webhookUrl NullableString, createdBy NullableString, createdTime time.Time, updatedBy NullableString, updatedTime time.Time, ) *ServiceNowNotificationIntegrationOut`

NewServiceNowNotificationIntegrationOut instantiates a new ServiceNowNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceNowNotificationIntegrationOutWithDefaults

`func NewServiceNowNotificationIntegrationOutWithDefaults() *ServiceNowNotificationIntegrationOut`

NewServiceNowNotificationIntegrationOutWithDefaults instantiates a new ServiceNowNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ServiceNowNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ServiceNowNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ServiceNowNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *ServiceNowNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServiceNowNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServiceNowNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### GetInstanceName

`func (o *ServiceNowNotificationIntegrationOut) GetInstanceName() string`

GetInstanceName returns the InstanceName field if non-nil, zero value otherwise.

### GetInstanceNameOk

`func (o *ServiceNowNotificationIntegrationOut) GetInstanceNameOk() (*string, bool)`

GetInstanceNameOk returns a tuple with the InstanceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceName

`func (o *ServiceNowNotificationIntegrationOut) SetInstanceName(v string)`

SetInstanceName sets InstanceName field to given value.


### GetAuthType

`func (o *ServiceNowNotificationIntegrationOut) GetAuthType() ServiceNowAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *ServiceNowNotificationIntegrationOut) GetAuthTypeOk() (*ServiceNowAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *ServiceNowNotificationIntegrationOut) SetAuthType(v ServiceNowAuthType)`

SetAuthType sets AuthType field to given value.


### GetUsername

`func (o *ServiceNowNotificationIntegrationOut) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *ServiceNowNotificationIntegrationOut) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *ServiceNowNotificationIntegrationOut) SetUsername(v string)`

SetUsername sets Username field to given value.


### SetUsernameNil

`func (o *ServiceNowNotificationIntegrationOut) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *ServiceNowNotificationIntegrationOut) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetOauthClientId

`func (o *ServiceNowNotificationIntegrationOut) GetOauthClientId() string`

GetOauthClientId returns the OauthClientId field if non-nil, zero value otherwise.

### GetOauthClientIdOk

`func (o *ServiceNowNotificationIntegrationOut) GetOauthClientIdOk() (*string, bool)`

GetOauthClientIdOk returns a tuple with the OauthClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthClientId

`func (o *ServiceNowNotificationIntegrationOut) SetOauthClientId(v string)`

SetOauthClientId sets OauthClientId field to given value.


### SetOauthClientIdNil

`func (o *ServiceNowNotificationIntegrationOut) SetOauthClientIdNil(b bool)`

 SetOauthClientIdNil sets the value for OauthClientId to be an explicit nil

### UnsetOauthClientId
`func (o *ServiceNowNotificationIntegrationOut) UnsetOauthClientId()`

UnsetOauthClientId ensures that no value is present for OauthClientId, not even an explicit nil
### GetOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationOut) GetOauthTokenEndpoint() string`

GetOauthTokenEndpoint returns the OauthTokenEndpoint field if non-nil, zero value otherwise.

### GetOauthTokenEndpointOk

`func (o *ServiceNowNotificationIntegrationOut) GetOauthTokenEndpointOk() (*string, bool)`

GetOauthTokenEndpointOk returns a tuple with the OauthTokenEndpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationOut) SetOauthTokenEndpoint(v string)`

SetOauthTokenEndpoint sets OauthTokenEndpoint field to given value.


### SetOauthTokenEndpointNil

`func (o *ServiceNowNotificationIntegrationOut) SetOauthTokenEndpointNil(b bool)`

 SetOauthTokenEndpointNil sets the value for OauthTokenEndpoint to be an explicit nil

### UnsetOauthTokenEndpoint
`func (o *ServiceNowNotificationIntegrationOut) UnsetOauthTokenEndpoint()`

UnsetOauthTokenEndpoint ensures that no value is present for OauthTokenEndpoint, not even an explicit nil
### GetApiBaseUrl

`func (o *ServiceNowNotificationIntegrationOut) GetApiBaseUrl() string`

GetApiBaseUrl returns the ApiBaseUrl field if non-nil, zero value otherwise.

### GetApiBaseUrlOk

`func (o *ServiceNowNotificationIntegrationOut) GetApiBaseUrlOk() (*string, bool)`

GetApiBaseUrlOk returns a tuple with the ApiBaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiBaseUrl

`func (o *ServiceNowNotificationIntegrationOut) SetApiBaseUrl(v string)`

SetApiBaseUrl sets ApiBaseUrl field to given value.


### SetApiBaseUrlNil

`func (o *ServiceNowNotificationIntegrationOut) SetApiBaseUrlNil(b bool)`

 SetApiBaseUrlNil sets the value for ApiBaseUrl to be an explicit nil

### UnsetApiBaseUrl
`func (o *ServiceNowNotificationIntegrationOut) UnsetApiBaseUrl()`

UnsetApiBaseUrl ensures that no value is present for ApiBaseUrl, not even an explicit nil
### GetDefaultIncidentFields

`func (o *ServiceNowNotificationIntegrationOut) GetDefaultIncidentFields() string`

GetDefaultIncidentFields returns the DefaultIncidentFields field if non-nil, zero value otherwise.

### GetDefaultIncidentFieldsOk

`func (o *ServiceNowNotificationIntegrationOut) GetDefaultIncidentFieldsOk() (*string, bool)`

GetDefaultIncidentFieldsOk returns a tuple with the DefaultIncidentFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentFields

`func (o *ServiceNowNotificationIntegrationOut) SetDefaultIncidentFields(v string)`

SetDefaultIncidentFields sets DefaultIncidentFields field to given value.


### SetDefaultIncidentFieldsNil

`func (o *ServiceNowNotificationIntegrationOut) SetDefaultIncidentFieldsNil(b bool)`

 SetDefaultIncidentFieldsNil sets the value for DefaultIncidentFields to be an explicit nil

### UnsetDefaultIncidentFields
`func (o *ServiceNowNotificationIntegrationOut) UnsetDefaultIncidentFields()`

UnsetDefaultIncidentFields ensures that no value is present for DefaultIncidentFields, not even an explicit nil
### GetWebhookEnabled

`func (o *ServiceNowNotificationIntegrationOut) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *ServiceNowNotificationIntegrationOut) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *ServiceNowNotificationIntegrationOut) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.


### GetStateMappings

`func (o *ServiceNowNotificationIntegrationOut) GetStateMappings() string`

GetStateMappings returns the StateMappings field if non-nil, zero value otherwise.

### GetStateMappingsOk

`func (o *ServiceNowNotificationIntegrationOut) GetStateMappingsOk() (*string, bool)`

GetStateMappingsOk returns a tuple with the StateMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStateMappings

`func (o *ServiceNowNotificationIntegrationOut) SetStateMappings(v string)`

SetStateMappings sets StateMappings field to given value.


### SetStateMappingsNil

`func (o *ServiceNowNotificationIntegrationOut) SetStateMappingsNil(b bool)`

 SetStateMappingsNil sets the value for StateMappings to be an explicit nil

### UnsetStateMappings
`func (o *ServiceNowNotificationIntegrationOut) UnsetStateMappings()`

UnsetStateMappings ensures that no value is present for StateMappings, not even an explicit nil
### GetStatusMappings

`func (o *ServiceNowNotificationIntegrationOut) GetStatusMappings() string`

GetStatusMappings returns the StatusMappings field if non-nil, zero value otherwise.

### GetStatusMappingsOk

`func (o *ServiceNowNotificationIntegrationOut) GetStatusMappingsOk() (*string, bool)`

GetStatusMappingsOk returns a tuple with the StatusMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMappings

`func (o *ServiceNowNotificationIntegrationOut) SetStatusMappings(v string)`

SetStatusMappings sets StatusMappings field to given value.


### SetStatusMappingsNil

`func (o *ServiceNowNotificationIntegrationOut) SetStatusMappingsNil(b bool)`

 SetStatusMappingsNil sets the value for StatusMappings to be an explicit nil

### UnsetStatusMappings
`func (o *ServiceNowNotificationIntegrationOut) UnsetStatusMappings()`

UnsetStatusMappings ensures that no value is present for StatusMappings, not even an explicit nil
### GetIncidentLinkUrlPattern

`func (o *ServiceNowNotificationIntegrationOut) GetIncidentLinkUrlPattern() string`

GetIncidentLinkUrlPattern returns the IncidentLinkUrlPattern field if non-nil, zero value otherwise.

### GetIncidentLinkUrlPatternOk

`func (o *ServiceNowNotificationIntegrationOut) GetIncidentLinkUrlPatternOk() (*string, bool)`

GetIncidentLinkUrlPatternOk returns a tuple with the IncidentLinkUrlPattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncidentLinkUrlPattern

`func (o *ServiceNowNotificationIntegrationOut) SetIncidentLinkUrlPattern(v string)`

SetIncidentLinkUrlPattern sets IncidentLinkUrlPattern field to given value.


### SetIncidentLinkUrlPatternNil

`func (o *ServiceNowNotificationIntegrationOut) SetIncidentLinkUrlPatternNil(b bool)`

 SetIncidentLinkUrlPatternNil sets the value for IncidentLinkUrlPattern to be an explicit nil

### UnsetIncidentLinkUrlPattern
`func (o *ServiceNowNotificationIntegrationOut) UnsetIncidentLinkUrlPattern()`

UnsetIncidentLinkUrlPattern ensures that no value is present for IncidentLinkUrlPattern, not even an explicit nil
### GetCreateIncidents

`func (o *ServiceNowNotificationIntegrationOut) GetCreateIncidents() bool`

GetCreateIncidents returns the CreateIncidents field if non-nil, zero value otherwise.

### GetCreateIncidentsOk

`func (o *ServiceNowNotificationIntegrationOut) GetCreateIncidentsOk() (*bool, bool)`

GetCreateIncidentsOk returns a tuple with the CreateIncidents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreateIncidents

`func (o *ServiceNowNotificationIntegrationOut) SetCreateIncidents(v bool)`

SetCreateIncidents sets CreateIncidents field to given value.


### GetSetDescriptionField

`func (o *ServiceNowNotificationIntegrationOut) GetSetDescriptionField() bool`

GetSetDescriptionField returns the SetDescriptionField field if non-nil, zero value otherwise.

### GetSetDescriptionFieldOk

`func (o *ServiceNowNotificationIntegrationOut) GetSetDescriptionFieldOk() (*bool, bool)`

GetSetDescriptionFieldOk returns a tuple with the SetDescriptionField field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetDescriptionField

`func (o *ServiceNowNotificationIntegrationOut) SetSetDescriptionField(v bool)`

SetSetDescriptionField sets SetDescriptionField field to given value.


### GetSupportsUserTable

`func (o *ServiceNowNotificationIntegrationOut) GetSupportsUserTable() bool`

GetSupportsUserTable returns the SupportsUserTable field if non-nil, zero value otherwise.

### GetSupportsUserTableOk

`func (o *ServiceNowNotificationIntegrationOut) GetSupportsUserTableOk() (*bool, bool)`

GetSupportsUserTableOk returns a tuple with the SupportsUserTable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsUserTable

`func (o *ServiceNowNotificationIntegrationOut) SetSupportsUserTable(v bool)`

SetSupportsUserTable sets SupportsUserTable field to given value.


### GetSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationOut) GetSupportsFetchFields() bool`

GetSupportsFetchFields returns the SupportsFetchFields field if non-nil, zero value otherwise.

### GetSupportsFetchFieldsOk

`func (o *ServiceNowNotificationIntegrationOut) GetSupportsFetchFieldsOk() (*bool, bool)`

GetSupportsFetchFieldsOk returns a tuple with the SupportsFetchFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationOut) SetSupportsFetchFields(v bool)`

SetSupportsFetchFields sets SupportsFetchFields field to given value.


### GetSupportsFetchIncident

`func (o *ServiceNowNotificationIntegrationOut) GetSupportsFetchIncident() bool`

GetSupportsFetchIncident returns the SupportsFetchIncident field if non-nil, zero value otherwise.

### GetSupportsFetchIncidentOk

`func (o *ServiceNowNotificationIntegrationOut) GetSupportsFetchIncidentOk() (*bool, bool)`

GetSupportsFetchIncidentOk returns a tuple with the SupportsFetchIncident field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsFetchIncident

`func (o *ServiceNowNotificationIntegrationOut) SetSupportsFetchIncident(v bool)`

SetSupportsFetchIncident sets SupportsFetchIncident field to given value.


### GetWebhookUrl

`func (o *ServiceNowNotificationIntegrationOut) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *ServiceNowNotificationIntegrationOut) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *ServiceNowNotificationIntegrationOut) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.


### SetWebhookUrlNil

`func (o *ServiceNowNotificationIntegrationOut) SetWebhookUrlNil(b bool)`

 SetWebhookUrlNil sets the value for WebhookUrl to be an explicit nil

### UnsetWebhookUrl
`func (o *ServiceNowNotificationIntegrationOut) UnsetWebhookUrl()`

UnsetWebhookUrl ensures that no value is present for WebhookUrl, not even an explicit nil
### GetCreatedBy

`func (o *ServiceNowNotificationIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *ServiceNowNotificationIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *ServiceNowNotificationIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *ServiceNowNotificationIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *ServiceNowNotificationIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *ServiceNowNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *ServiceNowNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *ServiceNowNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedBy

`func (o *ServiceNowNotificationIntegrationOut) GetUpdatedBy() string`

GetUpdatedBy returns the UpdatedBy field if non-nil, zero value otherwise.

### GetUpdatedByOk

`func (o *ServiceNowNotificationIntegrationOut) GetUpdatedByOk() (*string, bool)`

GetUpdatedByOk returns a tuple with the UpdatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedBy

`func (o *ServiceNowNotificationIntegrationOut) SetUpdatedBy(v string)`

SetUpdatedBy sets UpdatedBy field to given value.


### SetUpdatedByNil

`func (o *ServiceNowNotificationIntegrationOut) SetUpdatedByNil(b bool)`

 SetUpdatedByNil sets the value for UpdatedBy to be an explicit nil

### UnsetUpdatedBy
`func (o *ServiceNowNotificationIntegrationOut) UnsetUpdatedBy()`

UnsetUpdatedBy ensures that no value is present for UpdatedBy, not even an explicit nil
### GetUpdatedTime

`func (o *ServiceNowNotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *ServiceNowNotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *ServiceNowNotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


