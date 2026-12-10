# PagerDutyNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. | 
**WebhookEnabled** | **bool** | Whether Monte Carlo applies incident updates that PagerDuty sends to &#x60;webhook_url&#x60;. | 
**WebhookUrl** | **NullableString** | The address to set as the target of a PagerDuty webhook subscription. Anyone who has it can send events to the integration, so share it only with PagerDuty. | 
**WebhookSecretDefined** | **bool** | Whether a secret is stored for checking the signature of webhook events. | 
**WebhookSecretMismatch** | **bool** | Whether the latest webhook event had a missing signature, or one that did not match the stored secret. Setting a new &#x60;webhook_secret&#x60; clears it. | 
**CreatedBy** | **NullableString** | Email of the person who added the integration. Null when that is not recorded, or the user no longer exists. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedBy** | **NullableString** | Email of the person who last changed the integration. Null when that is not recorded, or the user no longer exists. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewPagerDutyNotificationIntegrationOut

`func NewPagerDutyNotificationIntegrationOut(id string, name string, webhookEnabled bool, webhookUrl NullableString, webhookSecretDefined bool, webhookSecretMismatch bool, createdBy NullableString, createdTime time.Time, updatedBy NullableString, updatedTime time.Time, ) *PagerDutyNotificationIntegrationOut`

NewPagerDutyNotificationIntegrationOut instantiates a new PagerDutyNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPagerDutyNotificationIntegrationOutWithDefaults

`func NewPagerDutyNotificationIntegrationOutWithDefaults() *PagerDutyNotificationIntegrationOut`

NewPagerDutyNotificationIntegrationOutWithDefaults instantiates a new PagerDutyNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *PagerDutyNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PagerDutyNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PagerDutyNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *PagerDutyNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PagerDutyNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PagerDutyNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### GetWebhookEnabled

`func (o *PagerDutyNotificationIntegrationOut) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *PagerDutyNotificationIntegrationOut) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *PagerDutyNotificationIntegrationOut) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.


### GetWebhookUrl

`func (o *PagerDutyNotificationIntegrationOut) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *PagerDutyNotificationIntegrationOut) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *PagerDutyNotificationIntegrationOut) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.


### SetWebhookUrlNil

`func (o *PagerDutyNotificationIntegrationOut) SetWebhookUrlNil(b bool)`

 SetWebhookUrlNil sets the value for WebhookUrl to be an explicit nil

### UnsetWebhookUrl
`func (o *PagerDutyNotificationIntegrationOut) UnsetWebhookUrl()`

UnsetWebhookUrl ensures that no value is present for WebhookUrl, not even an explicit nil
### GetWebhookSecretDefined

`func (o *PagerDutyNotificationIntegrationOut) GetWebhookSecretDefined() bool`

GetWebhookSecretDefined returns the WebhookSecretDefined field if non-nil, zero value otherwise.

### GetWebhookSecretDefinedOk

`func (o *PagerDutyNotificationIntegrationOut) GetWebhookSecretDefinedOk() (*bool, bool)`

GetWebhookSecretDefinedOk returns a tuple with the WebhookSecretDefined field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretDefined

`func (o *PagerDutyNotificationIntegrationOut) SetWebhookSecretDefined(v bool)`

SetWebhookSecretDefined sets WebhookSecretDefined field to given value.


### GetWebhookSecretMismatch

`func (o *PagerDutyNotificationIntegrationOut) GetWebhookSecretMismatch() bool`

GetWebhookSecretMismatch returns the WebhookSecretMismatch field if non-nil, zero value otherwise.

### GetWebhookSecretMismatchOk

`func (o *PagerDutyNotificationIntegrationOut) GetWebhookSecretMismatchOk() (*bool, bool)`

GetWebhookSecretMismatchOk returns a tuple with the WebhookSecretMismatch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretMismatch

`func (o *PagerDutyNotificationIntegrationOut) SetWebhookSecretMismatch(v bool)`

SetWebhookSecretMismatch sets WebhookSecretMismatch field to given value.


### GetCreatedBy

`func (o *PagerDutyNotificationIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *PagerDutyNotificationIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *PagerDutyNotificationIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *PagerDutyNotificationIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *PagerDutyNotificationIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *PagerDutyNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *PagerDutyNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *PagerDutyNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedBy

`func (o *PagerDutyNotificationIntegrationOut) GetUpdatedBy() string`

GetUpdatedBy returns the UpdatedBy field if non-nil, zero value otherwise.

### GetUpdatedByOk

`func (o *PagerDutyNotificationIntegrationOut) GetUpdatedByOk() (*string, bool)`

GetUpdatedByOk returns a tuple with the UpdatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedBy

`func (o *PagerDutyNotificationIntegrationOut) SetUpdatedBy(v string)`

SetUpdatedBy sets UpdatedBy field to given value.


### SetUpdatedByNil

`func (o *PagerDutyNotificationIntegrationOut) SetUpdatedByNil(b bool)`

 SetUpdatedByNil sets the value for UpdatedBy to be an explicit nil

### UnsetUpdatedBy
`func (o *PagerDutyNotificationIntegrationOut) UnsetUpdatedBy()`

UnsetUpdatedBy ensures that no value is present for UpdatedBy, not even an explicit nil
### GetUpdatedTime

`func (o *PagerDutyNotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *PagerDutyNotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *PagerDutyNotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


