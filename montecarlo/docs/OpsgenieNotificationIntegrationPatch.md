# OpsgenieNotificationIntegrationPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**ApiKey** | Pointer to **NullableString** | A new API key, which replaces the stored one. Notification channels that use the integration send with the new key. Left out or null, the stored key is kept. Never returned. | [optional] 
**Region** | Pointer to [**NullableOpsgenieRegion**](OpsgenieRegion.md) | A new Opsgenie region. Changing it requires sending &#x60;api_key&#x60; too, so the stored key is never sent to another region. Left out, the region is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**WebhookEnabled** | Pointer to **NullableBool** | Whether Monte Carlo applies alert updates that Opsgenie sends to &#x60;webhook_url&#x60;. Left out, the setting is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**WebhookSecretName** | Pointer to **NullableString** | A new header for the webhook secret. Left out, it is kept. Null clears it and the stored webhook secret, and answers 422 when sent with a new &#x60;webhook_secret&#x60;. | [optional] 
**WebhookSecret** | Pointer to **NullableString** | A new webhook secret, which replaces the stored one. It requires a &#x60;webhook_secret_name&#x60;, sent or stored. Printable ASCII with no spaces. Left out or null, the stored secret is kept. Never returned. | [optional] 

## Methods

### NewOpsgenieNotificationIntegrationPatch

`func NewOpsgenieNotificationIntegrationPatch() *OpsgenieNotificationIntegrationPatch`

NewOpsgenieNotificationIntegrationPatch instantiates a new OpsgenieNotificationIntegrationPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOpsgenieNotificationIntegrationPatchWithDefaults

`func NewOpsgenieNotificationIntegrationPatchWithDefaults() *OpsgenieNotificationIntegrationPatch`

NewOpsgenieNotificationIntegrationPatchWithDefaults instantiates a new OpsgenieNotificationIntegrationPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *OpsgenieNotificationIntegrationPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OpsgenieNotificationIntegrationPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OpsgenieNotificationIntegrationPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *OpsgenieNotificationIntegrationPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *OpsgenieNotificationIntegrationPatch) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *OpsgenieNotificationIntegrationPatch) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetApiKey

`func (o *OpsgenieNotificationIntegrationPatch) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *OpsgenieNotificationIntegrationPatch) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *OpsgenieNotificationIntegrationPatch) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.

### HasApiKey

`func (o *OpsgenieNotificationIntegrationPatch) HasApiKey() bool`

HasApiKey returns a boolean if a field has been set.

### SetApiKeyNil

`func (o *OpsgenieNotificationIntegrationPatch) SetApiKeyNil(b bool)`

 SetApiKeyNil sets the value for ApiKey to be an explicit nil

### UnsetApiKey
`func (o *OpsgenieNotificationIntegrationPatch) UnsetApiKey()`

UnsetApiKey ensures that no value is present for ApiKey, not even an explicit nil
### GetRegion

`func (o *OpsgenieNotificationIntegrationPatch) GetRegion() OpsgenieRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *OpsgenieNotificationIntegrationPatch) GetRegionOk() (*OpsgenieRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *OpsgenieNotificationIntegrationPatch) SetRegion(v OpsgenieRegion)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *OpsgenieNotificationIntegrationPatch) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### SetRegionNil

`func (o *OpsgenieNotificationIntegrationPatch) SetRegionNil(b bool)`

 SetRegionNil sets the value for Region to be an explicit nil

### UnsetRegion
`func (o *OpsgenieNotificationIntegrationPatch) UnsetRegion()`

UnsetRegion ensures that no value is present for Region, not even an explicit nil
### GetWebhookEnabled

`func (o *OpsgenieNotificationIntegrationPatch) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *OpsgenieNotificationIntegrationPatch) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *OpsgenieNotificationIntegrationPatch) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.

### HasWebhookEnabled

`func (o *OpsgenieNotificationIntegrationPatch) HasWebhookEnabled() bool`

HasWebhookEnabled returns a boolean if a field has been set.

### SetWebhookEnabledNil

`func (o *OpsgenieNotificationIntegrationPatch) SetWebhookEnabledNil(b bool)`

 SetWebhookEnabledNil sets the value for WebhookEnabled to be an explicit nil

### UnsetWebhookEnabled
`func (o *OpsgenieNotificationIntegrationPatch) UnsetWebhookEnabled()`

UnsetWebhookEnabled ensures that no value is present for WebhookEnabled, not even an explicit nil
### GetWebhookSecretName

`func (o *OpsgenieNotificationIntegrationPatch) GetWebhookSecretName() string`

GetWebhookSecretName returns the WebhookSecretName field if non-nil, zero value otherwise.

### GetWebhookSecretNameOk

`func (o *OpsgenieNotificationIntegrationPatch) GetWebhookSecretNameOk() (*string, bool)`

GetWebhookSecretNameOk returns a tuple with the WebhookSecretName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretName

`func (o *OpsgenieNotificationIntegrationPatch) SetWebhookSecretName(v string)`

SetWebhookSecretName sets WebhookSecretName field to given value.

### HasWebhookSecretName

`func (o *OpsgenieNotificationIntegrationPatch) HasWebhookSecretName() bool`

HasWebhookSecretName returns a boolean if a field has been set.

### SetWebhookSecretNameNil

`func (o *OpsgenieNotificationIntegrationPatch) SetWebhookSecretNameNil(b bool)`

 SetWebhookSecretNameNil sets the value for WebhookSecretName to be an explicit nil

### UnsetWebhookSecretName
`func (o *OpsgenieNotificationIntegrationPatch) UnsetWebhookSecretName()`

UnsetWebhookSecretName ensures that no value is present for WebhookSecretName, not even an explicit nil
### GetWebhookSecret

`func (o *OpsgenieNotificationIntegrationPatch) GetWebhookSecret() string`

GetWebhookSecret returns the WebhookSecret field if non-nil, zero value otherwise.

### GetWebhookSecretOk

`func (o *OpsgenieNotificationIntegrationPatch) GetWebhookSecretOk() (*string, bool)`

GetWebhookSecretOk returns a tuple with the WebhookSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecret

`func (o *OpsgenieNotificationIntegrationPatch) SetWebhookSecret(v string)`

SetWebhookSecret sets WebhookSecret field to given value.

### HasWebhookSecret

`func (o *OpsgenieNotificationIntegrationPatch) HasWebhookSecret() bool`

HasWebhookSecret returns a boolean if a field has been set.

### SetWebhookSecretNil

`func (o *OpsgenieNotificationIntegrationPatch) SetWebhookSecretNil(b bool)`

 SetWebhookSecretNil sets the value for WebhookSecret to be an explicit nil

### UnsetWebhookSecret
`func (o *OpsgenieNotificationIntegrationPatch) UnsetWebhookSecret()`

UnsetWebhookSecret ensures that no value is present for WebhookSecret, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


