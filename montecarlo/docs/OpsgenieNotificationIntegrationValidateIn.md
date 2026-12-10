# OpsgenieNotificationIntegrationValidateIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | **string** | The API key to check, shaped like a UUID. Not stored. | 
**Region** | [**OpsgenieRegion**](OpsgenieRegion.md) | The Opsgenie region to check the key in. | 

## Methods

### NewOpsgenieNotificationIntegrationValidateIn

`func NewOpsgenieNotificationIntegrationValidateIn(apiKey string, region OpsgenieRegion, ) *OpsgenieNotificationIntegrationValidateIn`

NewOpsgenieNotificationIntegrationValidateIn instantiates a new OpsgenieNotificationIntegrationValidateIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOpsgenieNotificationIntegrationValidateInWithDefaults

`func NewOpsgenieNotificationIntegrationValidateInWithDefaults() *OpsgenieNotificationIntegrationValidateIn`

NewOpsgenieNotificationIntegrationValidateInWithDefaults instantiates a new OpsgenieNotificationIntegrationValidateIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *OpsgenieNotificationIntegrationValidateIn) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *OpsgenieNotificationIntegrationValidateIn) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *OpsgenieNotificationIntegrationValidateIn) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.


### GetRegion

`func (o *OpsgenieNotificationIntegrationValidateIn) GetRegion() OpsgenieRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *OpsgenieNotificationIntegrationValidateIn) GetRegionOk() (*OpsgenieRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *OpsgenieNotificationIntegrationValidateIn) SetRegion(v OpsgenieRegion)`

SetRegion sets Region field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


