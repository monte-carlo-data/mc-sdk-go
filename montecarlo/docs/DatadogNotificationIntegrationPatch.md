# DatadogNotificationIntegrationPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Names need not be unique. | [optional] 
**Site** | Pointer to **NullableString** | Your Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;datadoghq.eu&#x60; or &#x60;us5.datadoghq.com&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**ApiKey** | Pointer to **NullableString** | A Datadog API key. Send it with &#x60;application_key&#x60; to replace the stored keys. Left out or null, the stored keys are kept. Stored by Monte Carlo and never returned. | [optional] 
**ApplicationKey** | Pointer to **NullableString** | A Datadog application key with the &#x60;user_access_read&#x60;, &#x60;incident_write&#x60;, &#x60;teams_read&#x60; and &#x60;apm_service_catalog_read&#x60; scopes. Send it with &#x60;api_key&#x60; to replace the stored keys. Left out or null, the stored keys are kept. Stored by Monte Carlo and never returned. | [optional] 
**DefaultIncidentFields** | Pointer to **NullableString** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Null clears them. | [optional] 
**DefaultIncidentTypeId** | Pointer to **NullableString** | The id of the Datadog incident type Monte Carlo gives the incidents it creates. Null uses Datadog&#39;s default type. | [optional] 

## Methods

### NewDatadogNotificationIntegrationPatch

`func NewDatadogNotificationIntegrationPatch() *DatadogNotificationIntegrationPatch`

NewDatadogNotificationIntegrationPatch instantiates a new DatadogNotificationIntegrationPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDatadogNotificationIntegrationPatchWithDefaults

`func NewDatadogNotificationIntegrationPatchWithDefaults() *DatadogNotificationIntegrationPatch`

NewDatadogNotificationIntegrationPatchWithDefaults instantiates a new DatadogNotificationIntegrationPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *DatadogNotificationIntegrationPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DatadogNotificationIntegrationPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DatadogNotificationIntegrationPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *DatadogNotificationIntegrationPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *DatadogNotificationIntegrationPatch) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *DatadogNotificationIntegrationPatch) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetSite

`func (o *DatadogNotificationIntegrationPatch) GetSite() string`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *DatadogNotificationIntegrationPatch) GetSiteOk() (*string, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *DatadogNotificationIntegrationPatch) SetSite(v string)`

SetSite sets Site field to given value.

### HasSite

`func (o *DatadogNotificationIntegrationPatch) HasSite() bool`

HasSite returns a boolean if a field has been set.

### SetSiteNil

`func (o *DatadogNotificationIntegrationPatch) SetSiteNil(b bool)`

 SetSiteNil sets the value for Site to be an explicit nil

### UnsetSite
`func (o *DatadogNotificationIntegrationPatch) UnsetSite()`

UnsetSite ensures that no value is present for Site, not even an explicit nil
### GetApiKey

`func (o *DatadogNotificationIntegrationPatch) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *DatadogNotificationIntegrationPatch) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *DatadogNotificationIntegrationPatch) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.

### HasApiKey

`func (o *DatadogNotificationIntegrationPatch) HasApiKey() bool`

HasApiKey returns a boolean if a field has been set.

### SetApiKeyNil

`func (o *DatadogNotificationIntegrationPatch) SetApiKeyNil(b bool)`

 SetApiKeyNil sets the value for ApiKey to be an explicit nil

### UnsetApiKey
`func (o *DatadogNotificationIntegrationPatch) UnsetApiKey()`

UnsetApiKey ensures that no value is present for ApiKey, not even an explicit nil
### GetApplicationKey

`func (o *DatadogNotificationIntegrationPatch) GetApplicationKey() string`

GetApplicationKey returns the ApplicationKey field if non-nil, zero value otherwise.

### GetApplicationKeyOk

`func (o *DatadogNotificationIntegrationPatch) GetApplicationKeyOk() (*string, bool)`

GetApplicationKeyOk returns a tuple with the ApplicationKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationKey

`func (o *DatadogNotificationIntegrationPatch) SetApplicationKey(v string)`

SetApplicationKey sets ApplicationKey field to given value.

### HasApplicationKey

`func (o *DatadogNotificationIntegrationPatch) HasApplicationKey() bool`

HasApplicationKey returns a boolean if a field has been set.

### SetApplicationKeyNil

`func (o *DatadogNotificationIntegrationPatch) SetApplicationKeyNil(b bool)`

 SetApplicationKeyNil sets the value for ApplicationKey to be an explicit nil

### UnsetApplicationKey
`func (o *DatadogNotificationIntegrationPatch) UnsetApplicationKey()`

UnsetApplicationKey ensures that no value is present for ApplicationKey, not even an explicit nil
### GetDefaultIncidentFields

`func (o *DatadogNotificationIntegrationPatch) GetDefaultIncidentFields() string`

GetDefaultIncidentFields returns the DefaultIncidentFields field if non-nil, zero value otherwise.

### GetDefaultIncidentFieldsOk

`func (o *DatadogNotificationIntegrationPatch) GetDefaultIncidentFieldsOk() (*string, bool)`

GetDefaultIncidentFieldsOk returns a tuple with the DefaultIncidentFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentFields

`func (o *DatadogNotificationIntegrationPatch) SetDefaultIncidentFields(v string)`

SetDefaultIncidentFields sets DefaultIncidentFields field to given value.

### HasDefaultIncidentFields

`func (o *DatadogNotificationIntegrationPatch) HasDefaultIncidentFields() bool`

HasDefaultIncidentFields returns a boolean if a field has been set.

### SetDefaultIncidentFieldsNil

`func (o *DatadogNotificationIntegrationPatch) SetDefaultIncidentFieldsNil(b bool)`

 SetDefaultIncidentFieldsNil sets the value for DefaultIncidentFields to be an explicit nil

### UnsetDefaultIncidentFields
`func (o *DatadogNotificationIntegrationPatch) UnsetDefaultIncidentFields()`

UnsetDefaultIncidentFields ensures that no value is present for DefaultIncidentFields, not even an explicit nil
### GetDefaultIncidentTypeId

`func (o *DatadogNotificationIntegrationPatch) GetDefaultIncidentTypeId() string`

GetDefaultIncidentTypeId returns the DefaultIncidentTypeId field if non-nil, zero value otherwise.

### GetDefaultIncidentTypeIdOk

`func (o *DatadogNotificationIntegrationPatch) GetDefaultIncidentTypeIdOk() (*string, bool)`

GetDefaultIncidentTypeIdOk returns a tuple with the DefaultIncidentTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentTypeId

`func (o *DatadogNotificationIntegrationPatch) SetDefaultIncidentTypeId(v string)`

SetDefaultIncidentTypeId sets DefaultIncidentTypeId field to given value.

### HasDefaultIncidentTypeId

`func (o *DatadogNotificationIntegrationPatch) HasDefaultIncidentTypeId() bool`

HasDefaultIncidentTypeId returns a boolean if a field has been set.

### SetDefaultIncidentTypeIdNil

`func (o *DatadogNotificationIntegrationPatch) SetDefaultIncidentTypeIdNil(b bool)`

 SetDefaultIncidentTypeIdNil sets the value for DefaultIncidentTypeId to be an explicit nil

### UnsetDefaultIncidentTypeId
`func (o *DatadogNotificationIntegrationPatch) UnsetDefaultIncidentTypeId()`

UnsetDefaultIncidentTypeId ensures that no value is present for DefaultIncidentTypeId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


