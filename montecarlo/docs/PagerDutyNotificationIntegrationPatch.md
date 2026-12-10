# PagerDutyNotificationIntegrationPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**RoutingKey** | Pointer to **NullableString** | A new Events API v2 or Event Orchestration routing key, which replaces the stored one. Notification channels that use the integration send with the new key. Left out or null, the stored key is kept. Never returned. | [optional] 
**WebhookEnabled** | Pointer to **NullableBool** | Whether Monte Carlo applies incident updates that PagerDuty sends to &#x60;webhook_url&#x60;. Left out, the setting is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**WebhookSecret** | Pointer to **NullableString** | A new webhook subscription secret, which replaces the stored one and clears &#x60;webhook_secret_mismatch&#x60;. Left out or null, the stored secret is kept. Never returned. | [optional] 

## Methods

### NewPagerDutyNotificationIntegrationPatch

`func NewPagerDutyNotificationIntegrationPatch() *PagerDutyNotificationIntegrationPatch`

NewPagerDutyNotificationIntegrationPatch instantiates a new PagerDutyNotificationIntegrationPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPagerDutyNotificationIntegrationPatchWithDefaults

`func NewPagerDutyNotificationIntegrationPatchWithDefaults() *PagerDutyNotificationIntegrationPatch`

NewPagerDutyNotificationIntegrationPatchWithDefaults instantiates a new PagerDutyNotificationIntegrationPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PagerDutyNotificationIntegrationPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PagerDutyNotificationIntegrationPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PagerDutyNotificationIntegrationPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PagerDutyNotificationIntegrationPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *PagerDutyNotificationIntegrationPatch) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *PagerDutyNotificationIntegrationPatch) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetRoutingKey

`func (o *PagerDutyNotificationIntegrationPatch) GetRoutingKey() string`

GetRoutingKey returns the RoutingKey field if non-nil, zero value otherwise.

### GetRoutingKeyOk

`func (o *PagerDutyNotificationIntegrationPatch) GetRoutingKeyOk() (*string, bool)`

GetRoutingKeyOk returns a tuple with the RoutingKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoutingKey

`func (o *PagerDutyNotificationIntegrationPatch) SetRoutingKey(v string)`

SetRoutingKey sets RoutingKey field to given value.

### HasRoutingKey

`func (o *PagerDutyNotificationIntegrationPatch) HasRoutingKey() bool`

HasRoutingKey returns a boolean if a field has been set.

### SetRoutingKeyNil

`func (o *PagerDutyNotificationIntegrationPatch) SetRoutingKeyNil(b bool)`

 SetRoutingKeyNil sets the value for RoutingKey to be an explicit nil

### UnsetRoutingKey
`func (o *PagerDutyNotificationIntegrationPatch) UnsetRoutingKey()`

UnsetRoutingKey ensures that no value is present for RoutingKey, not even an explicit nil
### GetWebhookEnabled

`func (o *PagerDutyNotificationIntegrationPatch) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *PagerDutyNotificationIntegrationPatch) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *PagerDutyNotificationIntegrationPatch) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.

### HasWebhookEnabled

`func (o *PagerDutyNotificationIntegrationPatch) HasWebhookEnabled() bool`

HasWebhookEnabled returns a boolean if a field has been set.

### SetWebhookEnabledNil

`func (o *PagerDutyNotificationIntegrationPatch) SetWebhookEnabledNil(b bool)`

 SetWebhookEnabledNil sets the value for WebhookEnabled to be an explicit nil

### UnsetWebhookEnabled
`func (o *PagerDutyNotificationIntegrationPatch) UnsetWebhookEnabled()`

UnsetWebhookEnabled ensures that no value is present for WebhookEnabled, not even an explicit nil
### GetWebhookSecret

`func (o *PagerDutyNotificationIntegrationPatch) GetWebhookSecret() string`

GetWebhookSecret returns the WebhookSecret field if non-nil, zero value otherwise.

### GetWebhookSecretOk

`func (o *PagerDutyNotificationIntegrationPatch) GetWebhookSecretOk() (*string, bool)`

GetWebhookSecretOk returns a tuple with the WebhookSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecret

`func (o *PagerDutyNotificationIntegrationPatch) SetWebhookSecret(v string)`

SetWebhookSecret sets WebhookSecret field to given value.

### HasWebhookSecret

`func (o *PagerDutyNotificationIntegrationPatch) HasWebhookSecret() bool`

HasWebhookSecret returns a boolean if a field has been set.

### SetWebhookSecretNil

`func (o *PagerDutyNotificationIntegrationPatch) SetWebhookSecretNil(b bool)`

 SetWebhookSecretNil sets the value for WebhookSecret to be an explicit nil

### UnsetWebhookSecret
`func (o *PagerDutyNotificationIntegrationPatch) UnsetWebhookSecret()`

UnsetWebhookSecret ensures that no value is present for WebhookSecret, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


