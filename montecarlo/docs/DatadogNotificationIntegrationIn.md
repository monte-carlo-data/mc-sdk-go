# DatadogNotificationIntegrationIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Site** | **string** | Your Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;datadoghq.eu&#x60; or &#x60;us5.datadoghq.com&#x60;. | 
**ApiKey** | **string** | A Datadog API key. Stored by Monte Carlo and never returned. | 
**ApplicationKey** | **string** | A Datadog application key with the &#x60;user_access_read&#x60;, &#x60;incident_write&#x60;, &#x60;teams_read&#x60; and &#x60;apm_service_catalog_read&#x60; scopes. Stored by Monte Carlo and never returned. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**DefaultIncidentFields** | Pointer to **NullableString** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Left out, none are set. | [optional] 
**DefaultIncidentTypeId** | Pointer to **NullableString** | The id of the Datadog incident type Monte Carlo gives the incidents it creates. Left out, Datadog&#39;s default type is used. | [optional] 

## Methods

### NewDatadogNotificationIntegrationIn

`func NewDatadogNotificationIntegrationIn(site string, apiKey string, applicationKey string, name string, ) *DatadogNotificationIntegrationIn`

NewDatadogNotificationIntegrationIn instantiates a new DatadogNotificationIntegrationIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDatadogNotificationIntegrationInWithDefaults

`func NewDatadogNotificationIntegrationInWithDefaults() *DatadogNotificationIntegrationIn`

NewDatadogNotificationIntegrationInWithDefaults instantiates a new DatadogNotificationIntegrationIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSite

`func (o *DatadogNotificationIntegrationIn) GetSite() string`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *DatadogNotificationIntegrationIn) GetSiteOk() (*string, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *DatadogNotificationIntegrationIn) SetSite(v string)`

SetSite sets Site field to given value.


### GetApiKey

`func (o *DatadogNotificationIntegrationIn) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *DatadogNotificationIntegrationIn) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *DatadogNotificationIntegrationIn) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.


### GetApplicationKey

`func (o *DatadogNotificationIntegrationIn) GetApplicationKey() string`

GetApplicationKey returns the ApplicationKey field if non-nil, zero value otherwise.

### GetApplicationKeyOk

`func (o *DatadogNotificationIntegrationIn) GetApplicationKeyOk() (*string, bool)`

GetApplicationKeyOk returns a tuple with the ApplicationKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationKey

`func (o *DatadogNotificationIntegrationIn) SetApplicationKey(v string)`

SetApplicationKey sets ApplicationKey field to given value.


### GetName

`func (o *DatadogNotificationIntegrationIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DatadogNotificationIntegrationIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DatadogNotificationIntegrationIn) SetName(v string)`

SetName sets Name field to given value.


### GetDefaultIncidentFields

`func (o *DatadogNotificationIntegrationIn) GetDefaultIncidentFields() string`

GetDefaultIncidentFields returns the DefaultIncidentFields field if non-nil, zero value otherwise.

### GetDefaultIncidentFieldsOk

`func (o *DatadogNotificationIntegrationIn) GetDefaultIncidentFieldsOk() (*string, bool)`

GetDefaultIncidentFieldsOk returns a tuple with the DefaultIncidentFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentFields

`func (o *DatadogNotificationIntegrationIn) SetDefaultIncidentFields(v string)`

SetDefaultIncidentFields sets DefaultIncidentFields field to given value.

### HasDefaultIncidentFields

`func (o *DatadogNotificationIntegrationIn) HasDefaultIncidentFields() bool`

HasDefaultIncidentFields returns a boolean if a field has been set.

### SetDefaultIncidentFieldsNil

`func (o *DatadogNotificationIntegrationIn) SetDefaultIncidentFieldsNil(b bool)`

 SetDefaultIncidentFieldsNil sets the value for DefaultIncidentFields to be an explicit nil

### UnsetDefaultIncidentFields
`func (o *DatadogNotificationIntegrationIn) UnsetDefaultIncidentFields()`

UnsetDefaultIncidentFields ensures that no value is present for DefaultIncidentFields, not even an explicit nil
### GetDefaultIncidentTypeId

`func (o *DatadogNotificationIntegrationIn) GetDefaultIncidentTypeId() string`

GetDefaultIncidentTypeId returns the DefaultIncidentTypeId field if non-nil, zero value otherwise.

### GetDefaultIncidentTypeIdOk

`func (o *DatadogNotificationIntegrationIn) GetDefaultIncidentTypeIdOk() (*string, bool)`

GetDefaultIncidentTypeIdOk returns a tuple with the DefaultIncidentTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentTypeId

`func (o *DatadogNotificationIntegrationIn) SetDefaultIncidentTypeId(v string)`

SetDefaultIncidentTypeId sets DefaultIncidentTypeId field to given value.

### HasDefaultIncidentTypeId

`func (o *DatadogNotificationIntegrationIn) HasDefaultIncidentTypeId() bool`

HasDefaultIncidentTypeId returns a boolean if a field has been set.

### SetDefaultIncidentTypeIdNil

`func (o *DatadogNotificationIntegrationIn) SetDefaultIncidentTypeIdNil(b bool)`

 SetDefaultIncidentTypeIdNil sets the value for DefaultIncidentTypeId to be an explicit nil

### UnsetDefaultIncidentTypeId
`func (o *DatadogNotificationIntegrationIn) UnsetDefaultIncidentTypeId()`

UnsetDefaultIncidentTypeId ensures that no value is present for DefaultIncidentTypeId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


