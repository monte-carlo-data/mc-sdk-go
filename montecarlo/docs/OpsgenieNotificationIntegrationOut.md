# OpsgenieNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. | 
**Region** | [**NullableOpsgenieRegion**](OpsgenieRegion.md) | The Opsgenie region alerts are sent to. Null for an integration that sends to another Opsgenie address, set up before regions were offered. | 
**WebhookEnabled** | **bool** | Whether Monte Carlo applies alert updates that Opsgenie sends to &#x60;webhook_url&#x60;. | 
**WebhookUrl** | **NullableString** | The address to set as the target of an Opsgenie webhook integration. Anyone who has it can send events to the integration, so share it only with Opsgenie. | 
**WebhookSecretName** | **NullableString** | The header the Opsgenie webhook sends its secret in. Null when none is set. | 
**WebhookSecretDefined** | **bool** | Whether a secret is stored for checking webhook events. | 
**WebhookSecretMismatch** | **bool** | Whether the latest webhook event had a missing secret, or one that did not match the stored secret. Setting a new &#x60;webhook_secret&#x60; or &#x60;webhook_secret_name&#x60; clears it. | 
**CreatedBy** | **NullableString** | Email of the person who added the integration. Null when that is not recorded, or the user no longer exists. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedBy** | **NullableString** | Email of the person who last changed the integration. Null when that is not recorded, or the user no longer exists. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewOpsgenieNotificationIntegrationOut

`func NewOpsgenieNotificationIntegrationOut(id string, name string, region NullableOpsgenieRegion, webhookEnabled bool, webhookUrl NullableString, webhookSecretName NullableString, webhookSecretDefined bool, webhookSecretMismatch bool, createdBy NullableString, createdTime time.Time, updatedBy NullableString, updatedTime time.Time, ) *OpsgenieNotificationIntegrationOut`

NewOpsgenieNotificationIntegrationOut instantiates a new OpsgenieNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOpsgenieNotificationIntegrationOutWithDefaults

`func NewOpsgenieNotificationIntegrationOutWithDefaults() *OpsgenieNotificationIntegrationOut`

NewOpsgenieNotificationIntegrationOutWithDefaults instantiates a new OpsgenieNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *OpsgenieNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OpsgenieNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OpsgenieNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *OpsgenieNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OpsgenieNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OpsgenieNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### GetRegion

`func (o *OpsgenieNotificationIntegrationOut) GetRegion() OpsgenieRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *OpsgenieNotificationIntegrationOut) GetRegionOk() (*OpsgenieRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *OpsgenieNotificationIntegrationOut) SetRegion(v OpsgenieRegion)`

SetRegion sets Region field to given value.


### SetRegionNil

`func (o *OpsgenieNotificationIntegrationOut) SetRegionNil(b bool)`

 SetRegionNil sets the value for Region to be an explicit nil

### UnsetRegion
`func (o *OpsgenieNotificationIntegrationOut) UnsetRegion()`

UnsetRegion ensures that no value is present for Region, not even an explicit nil
### GetWebhookEnabled

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *OpsgenieNotificationIntegrationOut) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.


### GetWebhookUrl

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *OpsgenieNotificationIntegrationOut) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.


### SetWebhookUrlNil

`func (o *OpsgenieNotificationIntegrationOut) SetWebhookUrlNil(b bool)`

 SetWebhookUrlNil sets the value for WebhookUrl to be an explicit nil

### UnsetWebhookUrl
`func (o *OpsgenieNotificationIntegrationOut) UnsetWebhookUrl()`

UnsetWebhookUrl ensures that no value is present for WebhookUrl, not even an explicit nil
### GetWebhookSecretName

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookSecretName() string`

GetWebhookSecretName returns the WebhookSecretName field if non-nil, zero value otherwise.

### GetWebhookSecretNameOk

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookSecretNameOk() (*string, bool)`

GetWebhookSecretNameOk returns a tuple with the WebhookSecretName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretName

`func (o *OpsgenieNotificationIntegrationOut) SetWebhookSecretName(v string)`

SetWebhookSecretName sets WebhookSecretName field to given value.


### SetWebhookSecretNameNil

`func (o *OpsgenieNotificationIntegrationOut) SetWebhookSecretNameNil(b bool)`

 SetWebhookSecretNameNil sets the value for WebhookSecretName to be an explicit nil

### UnsetWebhookSecretName
`func (o *OpsgenieNotificationIntegrationOut) UnsetWebhookSecretName()`

UnsetWebhookSecretName ensures that no value is present for WebhookSecretName, not even an explicit nil
### GetWebhookSecretDefined

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookSecretDefined() bool`

GetWebhookSecretDefined returns the WebhookSecretDefined field if non-nil, zero value otherwise.

### GetWebhookSecretDefinedOk

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookSecretDefinedOk() (*bool, bool)`

GetWebhookSecretDefinedOk returns a tuple with the WebhookSecretDefined field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretDefined

`func (o *OpsgenieNotificationIntegrationOut) SetWebhookSecretDefined(v bool)`

SetWebhookSecretDefined sets WebhookSecretDefined field to given value.


### GetWebhookSecretMismatch

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookSecretMismatch() bool`

GetWebhookSecretMismatch returns the WebhookSecretMismatch field if non-nil, zero value otherwise.

### GetWebhookSecretMismatchOk

`func (o *OpsgenieNotificationIntegrationOut) GetWebhookSecretMismatchOk() (*bool, bool)`

GetWebhookSecretMismatchOk returns a tuple with the WebhookSecretMismatch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretMismatch

`func (o *OpsgenieNotificationIntegrationOut) SetWebhookSecretMismatch(v bool)`

SetWebhookSecretMismatch sets WebhookSecretMismatch field to given value.


### GetCreatedBy

`func (o *OpsgenieNotificationIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *OpsgenieNotificationIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *OpsgenieNotificationIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *OpsgenieNotificationIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *OpsgenieNotificationIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *OpsgenieNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *OpsgenieNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *OpsgenieNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedBy

`func (o *OpsgenieNotificationIntegrationOut) GetUpdatedBy() string`

GetUpdatedBy returns the UpdatedBy field if non-nil, zero value otherwise.

### GetUpdatedByOk

`func (o *OpsgenieNotificationIntegrationOut) GetUpdatedByOk() (*string, bool)`

GetUpdatedByOk returns a tuple with the UpdatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedBy

`func (o *OpsgenieNotificationIntegrationOut) SetUpdatedBy(v string)`

SetUpdatedBy sets UpdatedBy field to given value.


### SetUpdatedByNil

`func (o *OpsgenieNotificationIntegrationOut) SetUpdatedByNil(b bool)`

 SetUpdatedByNil sets the value for UpdatedBy to be an explicit nil

### UnsetUpdatedBy
`func (o *OpsgenieNotificationIntegrationOut) UnsetUpdatedBy()`

UnsetUpdatedBy ensures that no value is present for UpdatedBy, not even an explicit nil
### GetUpdatedTime

`func (o *OpsgenieNotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *OpsgenieNotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *OpsgenieNotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


