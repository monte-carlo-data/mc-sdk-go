# DatadogNotificationIntegrationValidateIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Site** | **string** | Your Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;datadoghq.eu&#x60; or &#x60;us5.datadoghq.com&#x60;. | 
**ApiKey** | **string** | A Datadog API key. Used for this check and not kept. | 
**ApplicationKey** | **string** | A Datadog application key with the &#x60;user_access_read&#x60;, &#x60;incident_write&#x60;, &#x60;teams_read&#x60; and &#x60;apm_service_catalog_read&#x60; scopes. Used for this check and not kept. | 

## Methods

### NewDatadogNotificationIntegrationValidateIn

`func NewDatadogNotificationIntegrationValidateIn(site string, apiKey string, applicationKey string, ) *DatadogNotificationIntegrationValidateIn`

NewDatadogNotificationIntegrationValidateIn instantiates a new DatadogNotificationIntegrationValidateIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDatadogNotificationIntegrationValidateInWithDefaults

`func NewDatadogNotificationIntegrationValidateInWithDefaults() *DatadogNotificationIntegrationValidateIn`

NewDatadogNotificationIntegrationValidateInWithDefaults instantiates a new DatadogNotificationIntegrationValidateIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSite

`func (o *DatadogNotificationIntegrationValidateIn) GetSite() string`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *DatadogNotificationIntegrationValidateIn) GetSiteOk() (*string, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *DatadogNotificationIntegrationValidateIn) SetSite(v string)`

SetSite sets Site field to given value.


### GetApiKey

`func (o *DatadogNotificationIntegrationValidateIn) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *DatadogNotificationIntegrationValidateIn) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *DatadogNotificationIntegrationValidateIn) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.


### GetApplicationKey

`func (o *DatadogNotificationIntegrationValidateIn) GetApplicationKey() string`

GetApplicationKey returns the ApplicationKey field if non-nil, zero value otherwise.

### GetApplicationKeyOk

`func (o *DatadogNotificationIntegrationValidateIn) GetApplicationKeyOk() (*string, bool)`

GetApplicationKeyOk returns a tuple with the ApplicationKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationKey

`func (o *DatadogNotificationIntegrationValidateIn) SetApplicationKey(v string)`

SetApplicationKey sets ApplicationKey field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


