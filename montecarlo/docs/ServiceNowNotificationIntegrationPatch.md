# ServiceNowNotificationIntegrationPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Names need not be unique. | [optional] 
**InstanceName** | Pointer to **NullableString** | Your ServiceNow instance, as in &#x60;https://&lt;instance_name&gt;.service-now.com&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**AuthType** | Pointer to [**NullableServiceNowAuthType**](ServiceNowAuthType.md) | How Monte Carlo signs in to ServiceNow. Changing it requires sending the secret of the same auth_type. | [optional] 
**Username** | Pointer to **NullableString** | The ServiceNow user Monte Carlo signs in as, with &#x60;USERNAME_PASSWORD&#x60;. Changing it requires sending the secret of the same auth_type. Left out or null, the stored one is kept. | [optional] 
**Password** | Pointer to **NullableString** | The ServiceNow user&#39;s password, with &#x60;USERNAME_PASSWORD&#x60;. Sent, it replaces the stored credentials. Left out or null, the stored one is kept. Stored by Monte Carlo and never returned. | [optional] 
**OauthClientId** | Pointer to **NullableString** | The OAuth client ID, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Changing it requires sending the secret of the same auth_type. Left out or null, the stored one is kept. | [optional] 
**OauthClientSecret** | Pointer to **NullableString** | The OAuth client secret, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Sent, it replaces the stored credentials. Left out or null, the stored one is kept. Stored by Monte Carlo and never returned. | [optional] 
**OauthTokenEndpoint** | Pointer to **NullableString** | Where Monte Carlo exchanges the OAuth client credentials for a token. Null uses the instance&#39;s own &#x60;oauth_token.do&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**ApiBaseUrl** | Pointer to **NullableString** | The base address of the ServiceNow REST API. Null uses the instance&#39;s &#x60;api/now/&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**DefaultIncidentFields** | Pointer to **NullableString** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Null clears them. | [optional] 
**WebhookEnabled** | Pointer to **NullableBool** | Whether Monte Carlo accepts incident updates from ServiceNow&#39;s webhook. | [optional] 
**StateMappings** | Pointer to **NullableString** | How ServiceNow incident states set alert status, as a JSON array of objects with &#x60;servicenow_incident_state&#x60;, a list of state values, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Null clears them. | [optional] 
**StatusMappings** | Pointer to **NullableString** | How alert statuses set the ServiceNow incident state, as a JSON array of objects with &#x60;incident_feedback&#x60;, a list of alert statuses, and &#x60;servicenow_incident_state&#x60;, one state value. Null clears them. | [optional] 
**IncidentLinkUrlPattern** | Pointer to **NullableString** | An address for links to incidents, with &#x60;{incident_sys_id}&#x60; or &#x60;{incident_number}&#x60; in it. Null links to the incident on the instance. Null clears it. | [optional] 
**CreateIncidents** | Pointer to **NullableBool** | Whether Monte Carlo creates incidents. When false, it creates events that ServiceNow can promote to incidents. | [optional] 
**SetDescriptionField** | Pointer to **NullableBool** | Whether Monte Carlo writes the alert to the incident&#39;s &#x60;description&#x60; field, rather than its comments. | [optional] 
**SupportsUserTable** | Pointer to **NullableBool** | Whether the credentials can read the user table. &#x60;USERNAME_PASSWORD&#x60; needs it. | [optional] 
**SupportsFetchFields** | Pointer to **NullableBool** | Whether the credentials can read the incident table&#39;s field definitions. | [optional] 
**SupportsFetchIncident** | Pointer to **NullableBool** | Whether the credentials can read incidents after creating them. | [optional] 

## Methods

### NewServiceNowNotificationIntegrationPatch

`func NewServiceNowNotificationIntegrationPatch() *ServiceNowNotificationIntegrationPatch`

NewServiceNowNotificationIntegrationPatch instantiates a new ServiceNowNotificationIntegrationPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceNowNotificationIntegrationPatchWithDefaults

`func NewServiceNowNotificationIntegrationPatchWithDefaults() *ServiceNowNotificationIntegrationPatch`

NewServiceNowNotificationIntegrationPatchWithDefaults instantiates a new ServiceNowNotificationIntegrationPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ServiceNowNotificationIntegrationPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServiceNowNotificationIntegrationPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServiceNowNotificationIntegrationPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ServiceNowNotificationIntegrationPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *ServiceNowNotificationIntegrationPatch) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *ServiceNowNotificationIntegrationPatch) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetInstanceName

`func (o *ServiceNowNotificationIntegrationPatch) GetInstanceName() string`

GetInstanceName returns the InstanceName field if non-nil, zero value otherwise.

### GetInstanceNameOk

`func (o *ServiceNowNotificationIntegrationPatch) GetInstanceNameOk() (*string, bool)`

GetInstanceNameOk returns a tuple with the InstanceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceName

`func (o *ServiceNowNotificationIntegrationPatch) SetInstanceName(v string)`

SetInstanceName sets InstanceName field to given value.

### HasInstanceName

`func (o *ServiceNowNotificationIntegrationPatch) HasInstanceName() bool`

HasInstanceName returns a boolean if a field has been set.

### SetInstanceNameNil

`func (o *ServiceNowNotificationIntegrationPatch) SetInstanceNameNil(b bool)`

 SetInstanceNameNil sets the value for InstanceName to be an explicit nil

### UnsetInstanceName
`func (o *ServiceNowNotificationIntegrationPatch) UnsetInstanceName()`

UnsetInstanceName ensures that no value is present for InstanceName, not even an explicit nil
### GetAuthType

`func (o *ServiceNowNotificationIntegrationPatch) GetAuthType() ServiceNowAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *ServiceNowNotificationIntegrationPatch) GetAuthTypeOk() (*ServiceNowAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *ServiceNowNotificationIntegrationPatch) SetAuthType(v ServiceNowAuthType)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *ServiceNowNotificationIntegrationPatch) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### SetAuthTypeNil

`func (o *ServiceNowNotificationIntegrationPatch) SetAuthTypeNil(b bool)`

 SetAuthTypeNil sets the value for AuthType to be an explicit nil

### UnsetAuthType
`func (o *ServiceNowNotificationIntegrationPatch) UnsetAuthType()`

UnsetAuthType ensures that no value is present for AuthType, not even an explicit nil
### GetUsername

`func (o *ServiceNowNotificationIntegrationPatch) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *ServiceNowNotificationIntegrationPatch) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *ServiceNowNotificationIntegrationPatch) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *ServiceNowNotificationIntegrationPatch) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### SetUsernameNil

`func (o *ServiceNowNotificationIntegrationPatch) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *ServiceNowNotificationIntegrationPatch) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetPassword

`func (o *ServiceNowNotificationIntegrationPatch) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *ServiceNowNotificationIntegrationPatch) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *ServiceNowNotificationIntegrationPatch) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *ServiceNowNotificationIntegrationPatch) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### SetPasswordNil

`func (o *ServiceNowNotificationIntegrationPatch) SetPasswordNil(b bool)`

 SetPasswordNil sets the value for Password to be an explicit nil

### UnsetPassword
`func (o *ServiceNowNotificationIntegrationPatch) UnsetPassword()`

UnsetPassword ensures that no value is present for Password, not even an explicit nil
### GetOauthClientId

`func (o *ServiceNowNotificationIntegrationPatch) GetOauthClientId() string`

GetOauthClientId returns the OauthClientId field if non-nil, zero value otherwise.

### GetOauthClientIdOk

`func (o *ServiceNowNotificationIntegrationPatch) GetOauthClientIdOk() (*string, bool)`

GetOauthClientIdOk returns a tuple with the OauthClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthClientId

`func (o *ServiceNowNotificationIntegrationPatch) SetOauthClientId(v string)`

SetOauthClientId sets OauthClientId field to given value.

### HasOauthClientId

`func (o *ServiceNowNotificationIntegrationPatch) HasOauthClientId() bool`

HasOauthClientId returns a boolean if a field has been set.

### SetOauthClientIdNil

`func (o *ServiceNowNotificationIntegrationPatch) SetOauthClientIdNil(b bool)`

 SetOauthClientIdNil sets the value for OauthClientId to be an explicit nil

### UnsetOauthClientId
`func (o *ServiceNowNotificationIntegrationPatch) UnsetOauthClientId()`

UnsetOauthClientId ensures that no value is present for OauthClientId, not even an explicit nil
### GetOauthClientSecret

`func (o *ServiceNowNotificationIntegrationPatch) GetOauthClientSecret() string`

GetOauthClientSecret returns the OauthClientSecret field if non-nil, zero value otherwise.

### GetOauthClientSecretOk

`func (o *ServiceNowNotificationIntegrationPatch) GetOauthClientSecretOk() (*string, bool)`

GetOauthClientSecretOk returns a tuple with the OauthClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthClientSecret

`func (o *ServiceNowNotificationIntegrationPatch) SetOauthClientSecret(v string)`

SetOauthClientSecret sets OauthClientSecret field to given value.

### HasOauthClientSecret

`func (o *ServiceNowNotificationIntegrationPatch) HasOauthClientSecret() bool`

HasOauthClientSecret returns a boolean if a field has been set.

### SetOauthClientSecretNil

`func (o *ServiceNowNotificationIntegrationPatch) SetOauthClientSecretNil(b bool)`

 SetOauthClientSecretNil sets the value for OauthClientSecret to be an explicit nil

### UnsetOauthClientSecret
`func (o *ServiceNowNotificationIntegrationPatch) UnsetOauthClientSecret()`

UnsetOauthClientSecret ensures that no value is present for OauthClientSecret, not even an explicit nil
### GetOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationPatch) GetOauthTokenEndpoint() string`

GetOauthTokenEndpoint returns the OauthTokenEndpoint field if non-nil, zero value otherwise.

### GetOauthTokenEndpointOk

`func (o *ServiceNowNotificationIntegrationPatch) GetOauthTokenEndpointOk() (*string, bool)`

GetOauthTokenEndpointOk returns a tuple with the OauthTokenEndpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationPatch) SetOauthTokenEndpoint(v string)`

SetOauthTokenEndpoint sets OauthTokenEndpoint field to given value.

### HasOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationPatch) HasOauthTokenEndpoint() bool`

HasOauthTokenEndpoint returns a boolean if a field has been set.

### SetOauthTokenEndpointNil

`func (o *ServiceNowNotificationIntegrationPatch) SetOauthTokenEndpointNil(b bool)`

 SetOauthTokenEndpointNil sets the value for OauthTokenEndpoint to be an explicit nil

### UnsetOauthTokenEndpoint
`func (o *ServiceNowNotificationIntegrationPatch) UnsetOauthTokenEndpoint()`

UnsetOauthTokenEndpoint ensures that no value is present for OauthTokenEndpoint, not even an explicit nil
### GetApiBaseUrl

`func (o *ServiceNowNotificationIntegrationPatch) GetApiBaseUrl() string`

GetApiBaseUrl returns the ApiBaseUrl field if non-nil, zero value otherwise.

### GetApiBaseUrlOk

`func (o *ServiceNowNotificationIntegrationPatch) GetApiBaseUrlOk() (*string, bool)`

GetApiBaseUrlOk returns a tuple with the ApiBaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiBaseUrl

`func (o *ServiceNowNotificationIntegrationPatch) SetApiBaseUrl(v string)`

SetApiBaseUrl sets ApiBaseUrl field to given value.

### HasApiBaseUrl

`func (o *ServiceNowNotificationIntegrationPatch) HasApiBaseUrl() bool`

HasApiBaseUrl returns a boolean if a field has been set.

### SetApiBaseUrlNil

`func (o *ServiceNowNotificationIntegrationPatch) SetApiBaseUrlNil(b bool)`

 SetApiBaseUrlNil sets the value for ApiBaseUrl to be an explicit nil

### UnsetApiBaseUrl
`func (o *ServiceNowNotificationIntegrationPatch) UnsetApiBaseUrl()`

UnsetApiBaseUrl ensures that no value is present for ApiBaseUrl, not even an explicit nil
### GetDefaultIncidentFields

`func (o *ServiceNowNotificationIntegrationPatch) GetDefaultIncidentFields() string`

GetDefaultIncidentFields returns the DefaultIncidentFields field if non-nil, zero value otherwise.

### GetDefaultIncidentFieldsOk

`func (o *ServiceNowNotificationIntegrationPatch) GetDefaultIncidentFieldsOk() (*string, bool)`

GetDefaultIncidentFieldsOk returns a tuple with the DefaultIncidentFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentFields

`func (o *ServiceNowNotificationIntegrationPatch) SetDefaultIncidentFields(v string)`

SetDefaultIncidentFields sets DefaultIncidentFields field to given value.

### HasDefaultIncidentFields

`func (o *ServiceNowNotificationIntegrationPatch) HasDefaultIncidentFields() bool`

HasDefaultIncidentFields returns a boolean if a field has been set.

### SetDefaultIncidentFieldsNil

`func (o *ServiceNowNotificationIntegrationPatch) SetDefaultIncidentFieldsNil(b bool)`

 SetDefaultIncidentFieldsNil sets the value for DefaultIncidentFields to be an explicit nil

### UnsetDefaultIncidentFields
`func (o *ServiceNowNotificationIntegrationPatch) UnsetDefaultIncidentFields()`

UnsetDefaultIncidentFields ensures that no value is present for DefaultIncidentFields, not even an explicit nil
### GetWebhookEnabled

`func (o *ServiceNowNotificationIntegrationPatch) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *ServiceNowNotificationIntegrationPatch) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *ServiceNowNotificationIntegrationPatch) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.

### HasWebhookEnabled

`func (o *ServiceNowNotificationIntegrationPatch) HasWebhookEnabled() bool`

HasWebhookEnabled returns a boolean if a field has been set.

### SetWebhookEnabledNil

`func (o *ServiceNowNotificationIntegrationPatch) SetWebhookEnabledNil(b bool)`

 SetWebhookEnabledNil sets the value for WebhookEnabled to be an explicit nil

### UnsetWebhookEnabled
`func (o *ServiceNowNotificationIntegrationPatch) UnsetWebhookEnabled()`

UnsetWebhookEnabled ensures that no value is present for WebhookEnabled, not even an explicit nil
### GetStateMappings

`func (o *ServiceNowNotificationIntegrationPatch) GetStateMappings() string`

GetStateMappings returns the StateMappings field if non-nil, zero value otherwise.

### GetStateMappingsOk

`func (o *ServiceNowNotificationIntegrationPatch) GetStateMappingsOk() (*string, bool)`

GetStateMappingsOk returns a tuple with the StateMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStateMappings

`func (o *ServiceNowNotificationIntegrationPatch) SetStateMappings(v string)`

SetStateMappings sets StateMappings field to given value.

### HasStateMappings

`func (o *ServiceNowNotificationIntegrationPatch) HasStateMappings() bool`

HasStateMappings returns a boolean if a field has been set.

### SetStateMappingsNil

`func (o *ServiceNowNotificationIntegrationPatch) SetStateMappingsNil(b bool)`

 SetStateMappingsNil sets the value for StateMappings to be an explicit nil

### UnsetStateMappings
`func (o *ServiceNowNotificationIntegrationPatch) UnsetStateMappings()`

UnsetStateMappings ensures that no value is present for StateMappings, not even an explicit nil
### GetStatusMappings

`func (o *ServiceNowNotificationIntegrationPatch) GetStatusMappings() string`

GetStatusMappings returns the StatusMappings field if non-nil, zero value otherwise.

### GetStatusMappingsOk

`func (o *ServiceNowNotificationIntegrationPatch) GetStatusMappingsOk() (*string, bool)`

GetStatusMappingsOk returns a tuple with the StatusMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMappings

`func (o *ServiceNowNotificationIntegrationPatch) SetStatusMappings(v string)`

SetStatusMappings sets StatusMappings field to given value.

### HasStatusMappings

`func (o *ServiceNowNotificationIntegrationPatch) HasStatusMappings() bool`

HasStatusMappings returns a boolean if a field has been set.

### SetStatusMappingsNil

`func (o *ServiceNowNotificationIntegrationPatch) SetStatusMappingsNil(b bool)`

 SetStatusMappingsNil sets the value for StatusMappings to be an explicit nil

### UnsetStatusMappings
`func (o *ServiceNowNotificationIntegrationPatch) UnsetStatusMappings()`

UnsetStatusMappings ensures that no value is present for StatusMappings, not even an explicit nil
### GetIncidentLinkUrlPattern

`func (o *ServiceNowNotificationIntegrationPatch) GetIncidentLinkUrlPattern() string`

GetIncidentLinkUrlPattern returns the IncidentLinkUrlPattern field if non-nil, zero value otherwise.

### GetIncidentLinkUrlPatternOk

`func (o *ServiceNowNotificationIntegrationPatch) GetIncidentLinkUrlPatternOk() (*string, bool)`

GetIncidentLinkUrlPatternOk returns a tuple with the IncidentLinkUrlPattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncidentLinkUrlPattern

`func (o *ServiceNowNotificationIntegrationPatch) SetIncidentLinkUrlPattern(v string)`

SetIncidentLinkUrlPattern sets IncidentLinkUrlPattern field to given value.

### HasIncidentLinkUrlPattern

`func (o *ServiceNowNotificationIntegrationPatch) HasIncidentLinkUrlPattern() bool`

HasIncidentLinkUrlPattern returns a boolean if a field has been set.

### SetIncidentLinkUrlPatternNil

`func (o *ServiceNowNotificationIntegrationPatch) SetIncidentLinkUrlPatternNil(b bool)`

 SetIncidentLinkUrlPatternNil sets the value for IncidentLinkUrlPattern to be an explicit nil

### UnsetIncidentLinkUrlPattern
`func (o *ServiceNowNotificationIntegrationPatch) UnsetIncidentLinkUrlPattern()`

UnsetIncidentLinkUrlPattern ensures that no value is present for IncidentLinkUrlPattern, not even an explicit nil
### GetCreateIncidents

`func (o *ServiceNowNotificationIntegrationPatch) GetCreateIncidents() bool`

GetCreateIncidents returns the CreateIncidents field if non-nil, zero value otherwise.

### GetCreateIncidentsOk

`func (o *ServiceNowNotificationIntegrationPatch) GetCreateIncidentsOk() (*bool, bool)`

GetCreateIncidentsOk returns a tuple with the CreateIncidents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreateIncidents

`func (o *ServiceNowNotificationIntegrationPatch) SetCreateIncidents(v bool)`

SetCreateIncidents sets CreateIncidents field to given value.

### HasCreateIncidents

`func (o *ServiceNowNotificationIntegrationPatch) HasCreateIncidents() bool`

HasCreateIncidents returns a boolean if a field has been set.

### SetCreateIncidentsNil

`func (o *ServiceNowNotificationIntegrationPatch) SetCreateIncidentsNil(b bool)`

 SetCreateIncidentsNil sets the value for CreateIncidents to be an explicit nil

### UnsetCreateIncidents
`func (o *ServiceNowNotificationIntegrationPatch) UnsetCreateIncidents()`

UnsetCreateIncidents ensures that no value is present for CreateIncidents, not even an explicit nil
### GetSetDescriptionField

`func (o *ServiceNowNotificationIntegrationPatch) GetSetDescriptionField() bool`

GetSetDescriptionField returns the SetDescriptionField field if non-nil, zero value otherwise.

### GetSetDescriptionFieldOk

`func (o *ServiceNowNotificationIntegrationPatch) GetSetDescriptionFieldOk() (*bool, bool)`

GetSetDescriptionFieldOk returns a tuple with the SetDescriptionField field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetDescriptionField

`func (o *ServiceNowNotificationIntegrationPatch) SetSetDescriptionField(v bool)`

SetSetDescriptionField sets SetDescriptionField field to given value.

### HasSetDescriptionField

`func (o *ServiceNowNotificationIntegrationPatch) HasSetDescriptionField() bool`

HasSetDescriptionField returns a boolean if a field has been set.

### SetSetDescriptionFieldNil

`func (o *ServiceNowNotificationIntegrationPatch) SetSetDescriptionFieldNil(b bool)`

 SetSetDescriptionFieldNil sets the value for SetDescriptionField to be an explicit nil

### UnsetSetDescriptionField
`func (o *ServiceNowNotificationIntegrationPatch) UnsetSetDescriptionField()`

UnsetSetDescriptionField ensures that no value is present for SetDescriptionField, not even an explicit nil
### GetSupportsUserTable

`func (o *ServiceNowNotificationIntegrationPatch) GetSupportsUserTable() bool`

GetSupportsUserTable returns the SupportsUserTable field if non-nil, zero value otherwise.

### GetSupportsUserTableOk

`func (o *ServiceNowNotificationIntegrationPatch) GetSupportsUserTableOk() (*bool, bool)`

GetSupportsUserTableOk returns a tuple with the SupportsUserTable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsUserTable

`func (o *ServiceNowNotificationIntegrationPatch) SetSupportsUserTable(v bool)`

SetSupportsUserTable sets SupportsUserTable field to given value.

### HasSupportsUserTable

`func (o *ServiceNowNotificationIntegrationPatch) HasSupportsUserTable() bool`

HasSupportsUserTable returns a boolean if a field has been set.

### SetSupportsUserTableNil

`func (o *ServiceNowNotificationIntegrationPatch) SetSupportsUserTableNil(b bool)`

 SetSupportsUserTableNil sets the value for SupportsUserTable to be an explicit nil

### UnsetSupportsUserTable
`func (o *ServiceNowNotificationIntegrationPatch) UnsetSupportsUserTable()`

UnsetSupportsUserTable ensures that no value is present for SupportsUserTable, not even an explicit nil
### GetSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationPatch) GetSupportsFetchFields() bool`

GetSupportsFetchFields returns the SupportsFetchFields field if non-nil, zero value otherwise.

### GetSupportsFetchFieldsOk

`func (o *ServiceNowNotificationIntegrationPatch) GetSupportsFetchFieldsOk() (*bool, bool)`

GetSupportsFetchFieldsOk returns a tuple with the SupportsFetchFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationPatch) SetSupportsFetchFields(v bool)`

SetSupportsFetchFields sets SupportsFetchFields field to given value.

### HasSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationPatch) HasSupportsFetchFields() bool`

HasSupportsFetchFields returns a boolean if a field has been set.

### SetSupportsFetchFieldsNil

`func (o *ServiceNowNotificationIntegrationPatch) SetSupportsFetchFieldsNil(b bool)`

 SetSupportsFetchFieldsNil sets the value for SupportsFetchFields to be an explicit nil

### UnsetSupportsFetchFields
`func (o *ServiceNowNotificationIntegrationPatch) UnsetSupportsFetchFields()`

UnsetSupportsFetchFields ensures that no value is present for SupportsFetchFields, not even an explicit nil
### GetSupportsFetchIncident

`func (o *ServiceNowNotificationIntegrationPatch) GetSupportsFetchIncident() bool`

GetSupportsFetchIncident returns the SupportsFetchIncident field if non-nil, zero value otherwise.

### GetSupportsFetchIncidentOk

`func (o *ServiceNowNotificationIntegrationPatch) GetSupportsFetchIncidentOk() (*bool, bool)`

GetSupportsFetchIncidentOk returns a tuple with the SupportsFetchIncident field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsFetchIncident

`func (o *ServiceNowNotificationIntegrationPatch) SetSupportsFetchIncident(v bool)`

SetSupportsFetchIncident sets SupportsFetchIncident field to given value.

### HasSupportsFetchIncident

`func (o *ServiceNowNotificationIntegrationPatch) HasSupportsFetchIncident() bool`

HasSupportsFetchIncident returns a boolean if a field has been set.

### SetSupportsFetchIncidentNil

`func (o *ServiceNowNotificationIntegrationPatch) SetSupportsFetchIncidentNil(b bool)`

 SetSupportsFetchIncidentNil sets the value for SupportsFetchIncident to be an explicit nil

### UnsetSupportsFetchIncident
`func (o *ServiceNowNotificationIntegrationPatch) UnsetSupportsFetchIncident()`

UnsetSupportsFetchIncident ensures that no value is present for SupportsFetchIncident, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


