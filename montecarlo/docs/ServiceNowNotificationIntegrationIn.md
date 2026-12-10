# ServiceNowNotificationIntegrationIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceName** | **string** | Your ServiceNow instance, as in &#x60;https://&lt;instance_name&gt;.service-now.com&#x60;. | 
**AuthType** | Pointer to [**ServiceNowAuthType**](ServiceNowAuthType.md) | How Monte Carlo signs in to ServiceNow. Defaults to &#x60;USERNAME_PASSWORD&#x60;. | [optional] [default to SERVICENOWAUTHTYPE_USERNAME_PASSWORD]
**Username** | Pointer to **NullableString** | The ServiceNow user Monte Carlo signs in as, with &#x60;USERNAME_PASSWORD&#x60;. | [optional] 
**Password** | Pointer to **NullableString** | The ServiceNow user&#39;s password, with &#x60;USERNAME_PASSWORD&#x60;. Stored by Monte Carlo and never returned. | [optional] 
**OauthClientId** | Pointer to **NullableString** | The OAuth client ID, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. | [optional] 
**OauthClientSecret** | Pointer to **NullableString** | The OAuth client secret, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Stored by Monte Carlo and never returned. | [optional] 
**OauthTokenEndpoint** | Pointer to **NullableString** | Where Monte Carlo exchanges the OAuth client credentials for a token. Null uses the instance&#39;s own &#x60;oauth_token.do&#x60;. | [optional] 
**ApiBaseUrl** | Pointer to **NullableString** | The base address of the ServiceNow REST API. Null uses the instance&#39;s &#x60;api/now/&#x60;. | [optional] 
**SupportsUserTable** | Pointer to **bool** | Whether the credentials can read the user table. &#x60;USERNAME_PASSWORD&#x60; needs it. Defaults to true. | [optional] [default to true]
**SupportsFetchFields** | Pointer to **bool** | Whether the credentials can read the incident table&#39;s field definitions. Defaults to true. | [optional] [default to true]
**Name** | **string** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**DefaultIncidentFields** | Pointer to **NullableString** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Left out, none are set. | [optional] 
**WebhookEnabled** | Pointer to **bool** | Whether Monte Carlo accepts incident updates from ServiceNow&#39;s webhook. Defaults to false. | [optional] [default to false]
**StateMappings** | Pointer to **NullableString** | How ServiceNow incident states set alert status, as a JSON array of objects with &#x60;servicenow_incident_state&#x60;, a list of state values, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Left out, none are set. | [optional] 
**StatusMappings** | Pointer to **NullableString** | How alert statuses set the ServiceNow incident state, as a JSON array of objects with &#x60;incident_feedback&#x60;, a list of alert statuses, and &#x60;servicenow_incident_state&#x60;, one state value. Left out, none are set. | [optional] 
**IncidentLinkUrlPattern** | Pointer to **NullableString** | An address for links to incidents, with &#x60;{incident_sys_id}&#x60; or &#x60;{incident_number}&#x60; in it. Null links to the incident on the instance. | [optional] 
**CreateIncidents** | Pointer to **bool** | Whether Monte Carlo creates incidents. When false, it creates events that ServiceNow can promote to incidents. Defaults to true. | [optional] [default to true]
**SetDescriptionField** | Pointer to **bool** | Whether Monte Carlo writes the alert to the incident&#39;s &#x60;description&#x60; field, rather than its comments. Defaults to false. | [optional] [default to false]
**SupportsFetchIncident** | Pointer to **bool** | Whether the credentials can read incidents after creating them. Defaults to true. | [optional] [default to true]

## Methods

### NewServiceNowNotificationIntegrationIn

`func NewServiceNowNotificationIntegrationIn(instanceName string, name string, ) *ServiceNowNotificationIntegrationIn`

NewServiceNowNotificationIntegrationIn instantiates a new ServiceNowNotificationIntegrationIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceNowNotificationIntegrationInWithDefaults

`func NewServiceNowNotificationIntegrationInWithDefaults() *ServiceNowNotificationIntegrationIn`

NewServiceNowNotificationIntegrationInWithDefaults instantiates a new ServiceNowNotificationIntegrationIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceName

`func (o *ServiceNowNotificationIntegrationIn) GetInstanceName() string`

GetInstanceName returns the InstanceName field if non-nil, zero value otherwise.

### GetInstanceNameOk

`func (o *ServiceNowNotificationIntegrationIn) GetInstanceNameOk() (*string, bool)`

GetInstanceNameOk returns a tuple with the InstanceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceName

`func (o *ServiceNowNotificationIntegrationIn) SetInstanceName(v string)`

SetInstanceName sets InstanceName field to given value.


### GetAuthType

`func (o *ServiceNowNotificationIntegrationIn) GetAuthType() ServiceNowAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *ServiceNowNotificationIntegrationIn) GetAuthTypeOk() (*ServiceNowAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *ServiceNowNotificationIntegrationIn) SetAuthType(v ServiceNowAuthType)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *ServiceNowNotificationIntegrationIn) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### GetUsername

`func (o *ServiceNowNotificationIntegrationIn) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *ServiceNowNotificationIntegrationIn) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *ServiceNowNotificationIntegrationIn) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *ServiceNowNotificationIntegrationIn) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### SetUsernameNil

`func (o *ServiceNowNotificationIntegrationIn) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *ServiceNowNotificationIntegrationIn) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetPassword

`func (o *ServiceNowNotificationIntegrationIn) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *ServiceNowNotificationIntegrationIn) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *ServiceNowNotificationIntegrationIn) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *ServiceNowNotificationIntegrationIn) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### SetPasswordNil

`func (o *ServiceNowNotificationIntegrationIn) SetPasswordNil(b bool)`

 SetPasswordNil sets the value for Password to be an explicit nil

### UnsetPassword
`func (o *ServiceNowNotificationIntegrationIn) UnsetPassword()`

UnsetPassword ensures that no value is present for Password, not even an explicit nil
### GetOauthClientId

`func (o *ServiceNowNotificationIntegrationIn) GetOauthClientId() string`

GetOauthClientId returns the OauthClientId field if non-nil, zero value otherwise.

### GetOauthClientIdOk

`func (o *ServiceNowNotificationIntegrationIn) GetOauthClientIdOk() (*string, bool)`

GetOauthClientIdOk returns a tuple with the OauthClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthClientId

`func (o *ServiceNowNotificationIntegrationIn) SetOauthClientId(v string)`

SetOauthClientId sets OauthClientId field to given value.

### HasOauthClientId

`func (o *ServiceNowNotificationIntegrationIn) HasOauthClientId() bool`

HasOauthClientId returns a boolean if a field has been set.

### SetOauthClientIdNil

`func (o *ServiceNowNotificationIntegrationIn) SetOauthClientIdNil(b bool)`

 SetOauthClientIdNil sets the value for OauthClientId to be an explicit nil

### UnsetOauthClientId
`func (o *ServiceNowNotificationIntegrationIn) UnsetOauthClientId()`

UnsetOauthClientId ensures that no value is present for OauthClientId, not even an explicit nil
### GetOauthClientSecret

`func (o *ServiceNowNotificationIntegrationIn) GetOauthClientSecret() string`

GetOauthClientSecret returns the OauthClientSecret field if non-nil, zero value otherwise.

### GetOauthClientSecretOk

`func (o *ServiceNowNotificationIntegrationIn) GetOauthClientSecretOk() (*string, bool)`

GetOauthClientSecretOk returns a tuple with the OauthClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthClientSecret

`func (o *ServiceNowNotificationIntegrationIn) SetOauthClientSecret(v string)`

SetOauthClientSecret sets OauthClientSecret field to given value.

### HasOauthClientSecret

`func (o *ServiceNowNotificationIntegrationIn) HasOauthClientSecret() bool`

HasOauthClientSecret returns a boolean if a field has been set.

### SetOauthClientSecretNil

`func (o *ServiceNowNotificationIntegrationIn) SetOauthClientSecretNil(b bool)`

 SetOauthClientSecretNil sets the value for OauthClientSecret to be an explicit nil

### UnsetOauthClientSecret
`func (o *ServiceNowNotificationIntegrationIn) UnsetOauthClientSecret()`

UnsetOauthClientSecret ensures that no value is present for OauthClientSecret, not even an explicit nil
### GetOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationIn) GetOauthTokenEndpoint() string`

GetOauthTokenEndpoint returns the OauthTokenEndpoint field if non-nil, zero value otherwise.

### GetOauthTokenEndpointOk

`func (o *ServiceNowNotificationIntegrationIn) GetOauthTokenEndpointOk() (*string, bool)`

GetOauthTokenEndpointOk returns a tuple with the OauthTokenEndpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationIn) SetOauthTokenEndpoint(v string)`

SetOauthTokenEndpoint sets OauthTokenEndpoint field to given value.

### HasOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationIn) HasOauthTokenEndpoint() bool`

HasOauthTokenEndpoint returns a boolean if a field has been set.

### SetOauthTokenEndpointNil

`func (o *ServiceNowNotificationIntegrationIn) SetOauthTokenEndpointNil(b bool)`

 SetOauthTokenEndpointNil sets the value for OauthTokenEndpoint to be an explicit nil

### UnsetOauthTokenEndpoint
`func (o *ServiceNowNotificationIntegrationIn) UnsetOauthTokenEndpoint()`

UnsetOauthTokenEndpoint ensures that no value is present for OauthTokenEndpoint, not even an explicit nil
### GetApiBaseUrl

`func (o *ServiceNowNotificationIntegrationIn) GetApiBaseUrl() string`

GetApiBaseUrl returns the ApiBaseUrl field if non-nil, zero value otherwise.

### GetApiBaseUrlOk

`func (o *ServiceNowNotificationIntegrationIn) GetApiBaseUrlOk() (*string, bool)`

GetApiBaseUrlOk returns a tuple with the ApiBaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiBaseUrl

`func (o *ServiceNowNotificationIntegrationIn) SetApiBaseUrl(v string)`

SetApiBaseUrl sets ApiBaseUrl field to given value.

### HasApiBaseUrl

`func (o *ServiceNowNotificationIntegrationIn) HasApiBaseUrl() bool`

HasApiBaseUrl returns a boolean if a field has been set.

### SetApiBaseUrlNil

`func (o *ServiceNowNotificationIntegrationIn) SetApiBaseUrlNil(b bool)`

 SetApiBaseUrlNil sets the value for ApiBaseUrl to be an explicit nil

### UnsetApiBaseUrl
`func (o *ServiceNowNotificationIntegrationIn) UnsetApiBaseUrl()`

UnsetApiBaseUrl ensures that no value is present for ApiBaseUrl, not even an explicit nil
### GetSupportsUserTable

`func (o *ServiceNowNotificationIntegrationIn) GetSupportsUserTable() bool`

GetSupportsUserTable returns the SupportsUserTable field if non-nil, zero value otherwise.

### GetSupportsUserTableOk

`func (o *ServiceNowNotificationIntegrationIn) GetSupportsUserTableOk() (*bool, bool)`

GetSupportsUserTableOk returns a tuple with the SupportsUserTable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsUserTable

`func (o *ServiceNowNotificationIntegrationIn) SetSupportsUserTable(v bool)`

SetSupportsUserTable sets SupportsUserTable field to given value.

### HasSupportsUserTable

`func (o *ServiceNowNotificationIntegrationIn) HasSupportsUserTable() bool`

HasSupportsUserTable returns a boolean if a field has been set.

### GetSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationIn) GetSupportsFetchFields() bool`

GetSupportsFetchFields returns the SupportsFetchFields field if non-nil, zero value otherwise.

### GetSupportsFetchFieldsOk

`func (o *ServiceNowNotificationIntegrationIn) GetSupportsFetchFieldsOk() (*bool, bool)`

GetSupportsFetchFieldsOk returns a tuple with the SupportsFetchFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationIn) SetSupportsFetchFields(v bool)`

SetSupportsFetchFields sets SupportsFetchFields field to given value.

### HasSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationIn) HasSupportsFetchFields() bool`

HasSupportsFetchFields returns a boolean if a field has been set.

### GetName

`func (o *ServiceNowNotificationIntegrationIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServiceNowNotificationIntegrationIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServiceNowNotificationIntegrationIn) SetName(v string)`

SetName sets Name field to given value.


### GetDefaultIncidentFields

`func (o *ServiceNowNotificationIntegrationIn) GetDefaultIncidentFields() string`

GetDefaultIncidentFields returns the DefaultIncidentFields field if non-nil, zero value otherwise.

### GetDefaultIncidentFieldsOk

`func (o *ServiceNowNotificationIntegrationIn) GetDefaultIncidentFieldsOk() (*string, bool)`

GetDefaultIncidentFieldsOk returns a tuple with the DefaultIncidentFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentFields

`func (o *ServiceNowNotificationIntegrationIn) SetDefaultIncidentFields(v string)`

SetDefaultIncidentFields sets DefaultIncidentFields field to given value.

### HasDefaultIncidentFields

`func (o *ServiceNowNotificationIntegrationIn) HasDefaultIncidentFields() bool`

HasDefaultIncidentFields returns a boolean if a field has been set.

### SetDefaultIncidentFieldsNil

`func (o *ServiceNowNotificationIntegrationIn) SetDefaultIncidentFieldsNil(b bool)`

 SetDefaultIncidentFieldsNil sets the value for DefaultIncidentFields to be an explicit nil

### UnsetDefaultIncidentFields
`func (o *ServiceNowNotificationIntegrationIn) UnsetDefaultIncidentFields()`

UnsetDefaultIncidentFields ensures that no value is present for DefaultIncidentFields, not even an explicit nil
### GetWebhookEnabled

`func (o *ServiceNowNotificationIntegrationIn) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *ServiceNowNotificationIntegrationIn) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *ServiceNowNotificationIntegrationIn) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.

### HasWebhookEnabled

`func (o *ServiceNowNotificationIntegrationIn) HasWebhookEnabled() bool`

HasWebhookEnabled returns a boolean if a field has been set.

### GetStateMappings

`func (o *ServiceNowNotificationIntegrationIn) GetStateMappings() string`

GetStateMappings returns the StateMappings field if non-nil, zero value otherwise.

### GetStateMappingsOk

`func (o *ServiceNowNotificationIntegrationIn) GetStateMappingsOk() (*string, bool)`

GetStateMappingsOk returns a tuple with the StateMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStateMappings

`func (o *ServiceNowNotificationIntegrationIn) SetStateMappings(v string)`

SetStateMappings sets StateMappings field to given value.

### HasStateMappings

`func (o *ServiceNowNotificationIntegrationIn) HasStateMappings() bool`

HasStateMappings returns a boolean if a field has been set.

### SetStateMappingsNil

`func (o *ServiceNowNotificationIntegrationIn) SetStateMappingsNil(b bool)`

 SetStateMappingsNil sets the value for StateMappings to be an explicit nil

### UnsetStateMappings
`func (o *ServiceNowNotificationIntegrationIn) UnsetStateMappings()`

UnsetStateMappings ensures that no value is present for StateMappings, not even an explicit nil
### GetStatusMappings

`func (o *ServiceNowNotificationIntegrationIn) GetStatusMappings() string`

GetStatusMappings returns the StatusMappings field if non-nil, zero value otherwise.

### GetStatusMappingsOk

`func (o *ServiceNowNotificationIntegrationIn) GetStatusMappingsOk() (*string, bool)`

GetStatusMappingsOk returns a tuple with the StatusMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMappings

`func (o *ServiceNowNotificationIntegrationIn) SetStatusMappings(v string)`

SetStatusMappings sets StatusMappings field to given value.

### HasStatusMappings

`func (o *ServiceNowNotificationIntegrationIn) HasStatusMappings() bool`

HasStatusMappings returns a boolean if a field has been set.

### SetStatusMappingsNil

`func (o *ServiceNowNotificationIntegrationIn) SetStatusMappingsNil(b bool)`

 SetStatusMappingsNil sets the value for StatusMappings to be an explicit nil

### UnsetStatusMappings
`func (o *ServiceNowNotificationIntegrationIn) UnsetStatusMappings()`

UnsetStatusMappings ensures that no value is present for StatusMappings, not even an explicit nil
### GetIncidentLinkUrlPattern

`func (o *ServiceNowNotificationIntegrationIn) GetIncidentLinkUrlPattern() string`

GetIncidentLinkUrlPattern returns the IncidentLinkUrlPattern field if non-nil, zero value otherwise.

### GetIncidentLinkUrlPatternOk

`func (o *ServiceNowNotificationIntegrationIn) GetIncidentLinkUrlPatternOk() (*string, bool)`

GetIncidentLinkUrlPatternOk returns a tuple with the IncidentLinkUrlPattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncidentLinkUrlPattern

`func (o *ServiceNowNotificationIntegrationIn) SetIncidentLinkUrlPattern(v string)`

SetIncidentLinkUrlPattern sets IncidentLinkUrlPattern field to given value.

### HasIncidentLinkUrlPattern

`func (o *ServiceNowNotificationIntegrationIn) HasIncidentLinkUrlPattern() bool`

HasIncidentLinkUrlPattern returns a boolean if a field has been set.

### SetIncidentLinkUrlPatternNil

`func (o *ServiceNowNotificationIntegrationIn) SetIncidentLinkUrlPatternNil(b bool)`

 SetIncidentLinkUrlPatternNil sets the value for IncidentLinkUrlPattern to be an explicit nil

### UnsetIncidentLinkUrlPattern
`func (o *ServiceNowNotificationIntegrationIn) UnsetIncidentLinkUrlPattern()`

UnsetIncidentLinkUrlPattern ensures that no value is present for IncidentLinkUrlPattern, not even an explicit nil
### GetCreateIncidents

`func (o *ServiceNowNotificationIntegrationIn) GetCreateIncidents() bool`

GetCreateIncidents returns the CreateIncidents field if non-nil, zero value otherwise.

### GetCreateIncidentsOk

`func (o *ServiceNowNotificationIntegrationIn) GetCreateIncidentsOk() (*bool, bool)`

GetCreateIncidentsOk returns a tuple with the CreateIncidents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreateIncidents

`func (o *ServiceNowNotificationIntegrationIn) SetCreateIncidents(v bool)`

SetCreateIncidents sets CreateIncidents field to given value.

### HasCreateIncidents

`func (o *ServiceNowNotificationIntegrationIn) HasCreateIncidents() bool`

HasCreateIncidents returns a boolean if a field has been set.

### GetSetDescriptionField

`func (o *ServiceNowNotificationIntegrationIn) GetSetDescriptionField() bool`

GetSetDescriptionField returns the SetDescriptionField field if non-nil, zero value otherwise.

### GetSetDescriptionFieldOk

`func (o *ServiceNowNotificationIntegrationIn) GetSetDescriptionFieldOk() (*bool, bool)`

GetSetDescriptionFieldOk returns a tuple with the SetDescriptionField field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetDescriptionField

`func (o *ServiceNowNotificationIntegrationIn) SetSetDescriptionField(v bool)`

SetSetDescriptionField sets SetDescriptionField field to given value.

### HasSetDescriptionField

`func (o *ServiceNowNotificationIntegrationIn) HasSetDescriptionField() bool`

HasSetDescriptionField returns a boolean if a field has been set.

### GetSupportsFetchIncident

`func (o *ServiceNowNotificationIntegrationIn) GetSupportsFetchIncident() bool`

GetSupportsFetchIncident returns the SupportsFetchIncident field if non-nil, zero value otherwise.

### GetSupportsFetchIncidentOk

`func (o *ServiceNowNotificationIntegrationIn) GetSupportsFetchIncidentOk() (*bool, bool)`

GetSupportsFetchIncidentOk returns a tuple with the SupportsFetchIncident field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsFetchIncident

`func (o *ServiceNowNotificationIntegrationIn) SetSupportsFetchIncident(v bool)`

SetSupportsFetchIncident sets SupportsFetchIncident field to given value.

### HasSupportsFetchIncident

`func (o *ServiceNowNotificationIntegrationIn) HasSupportsFetchIncident() bool`

HasSupportsFetchIncident returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


