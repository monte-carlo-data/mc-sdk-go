# OpsgenieNotificationIntegrationIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The integration&#39;s name in Monte Carlo. It does not need to be unique. | 
**ApiKey** | **string** | The API key of the Opsgenie API integration, shaped like a UUID. No other integration in your account may use it. Stored by Monte Carlo and never returned. | 
**Region** | [**OpsgenieRegion**](OpsgenieRegion.md) | The Opsgenie region of your account. Monte Carlo sends the key there. | 
**WebhookEnabled** | Pointer to **bool** | Whether Monte Carlo applies alert updates that Opsgenie sends to the integration&#39;s &#x60;webhook_url&#x60;. Turning it on with a secret needs &#x60;webhook_secret_name&#x60; too. | [optional] [default to false]
**WebhookSecretName** | Pointer to **NullableString** | The header the Opsgenie webhook sends its secret in. Set it with &#x60;webhook_secret&#x60;. | [optional] 
**WebhookSecret** | Pointer to **NullableString** | The secret the Opsgenie webhook sends in &#x60;webhook_secret_name&#x60;. Requires &#x60;webhook_secret_name&#x60;. Printable ASCII with no spaces. Stored by Monte Carlo and never returned. | [optional] 

## Methods

### NewOpsgenieNotificationIntegrationIn

`func NewOpsgenieNotificationIntegrationIn(name string, apiKey string, region OpsgenieRegion, ) *OpsgenieNotificationIntegrationIn`

NewOpsgenieNotificationIntegrationIn instantiates a new OpsgenieNotificationIntegrationIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOpsgenieNotificationIntegrationInWithDefaults

`func NewOpsgenieNotificationIntegrationInWithDefaults() *OpsgenieNotificationIntegrationIn`

NewOpsgenieNotificationIntegrationInWithDefaults instantiates a new OpsgenieNotificationIntegrationIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *OpsgenieNotificationIntegrationIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OpsgenieNotificationIntegrationIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OpsgenieNotificationIntegrationIn) SetName(v string)`

SetName sets Name field to given value.


### GetApiKey

`func (o *OpsgenieNotificationIntegrationIn) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *OpsgenieNotificationIntegrationIn) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *OpsgenieNotificationIntegrationIn) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.


### GetRegion

`func (o *OpsgenieNotificationIntegrationIn) GetRegion() OpsgenieRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *OpsgenieNotificationIntegrationIn) GetRegionOk() (*OpsgenieRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *OpsgenieNotificationIntegrationIn) SetRegion(v OpsgenieRegion)`

SetRegion sets Region field to given value.


### GetWebhookEnabled

`func (o *OpsgenieNotificationIntegrationIn) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *OpsgenieNotificationIntegrationIn) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *OpsgenieNotificationIntegrationIn) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.

### HasWebhookEnabled

`func (o *OpsgenieNotificationIntegrationIn) HasWebhookEnabled() bool`

HasWebhookEnabled returns a boolean if a field has been set.

### GetWebhookSecretName

`func (o *OpsgenieNotificationIntegrationIn) GetWebhookSecretName() string`

GetWebhookSecretName returns the WebhookSecretName field if non-nil, zero value otherwise.

### GetWebhookSecretNameOk

`func (o *OpsgenieNotificationIntegrationIn) GetWebhookSecretNameOk() (*string, bool)`

GetWebhookSecretNameOk returns a tuple with the WebhookSecretName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretName

`func (o *OpsgenieNotificationIntegrationIn) SetWebhookSecretName(v string)`

SetWebhookSecretName sets WebhookSecretName field to given value.

### HasWebhookSecretName

`func (o *OpsgenieNotificationIntegrationIn) HasWebhookSecretName() bool`

HasWebhookSecretName returns a boolean if a field has been set.

### SetWebhookSecretNameNil

`func (o *OpsgenieNotificationIntegrationIn) SetWebhookSecretNameNil(b bool)`

 SetWebhookSecretNameNil sets the value for WebhookSecretName to be an explicit nil

### UnsetWebhookSecretName
`func (o *OpsgenieNotificationIntegrationIn) UnsetWebhookSecretName()`

UnsetWebhookSecretName ensures that no value is present for WebhookSecretName, not even an explicit nil
### GetWebhookSecret

`func (o *OpsgenieNotificationIntegrationIn) GetWebhookSecret() string`

GetWebhookSecret returns the WebhookSecret field if non-nil, zero value otherwise.

### GetWebhookSecretOk

`func (o *OpsgenieNotificationIntegrationIn) GetWebhookSecretOk() (*string, bool)`

GetWebhookSecretOk returns a tuple with the WebhookSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecret

`func (o *OpsgenieNotificationIntegrationIn) SetWebhookSecret(v string)`

SetWebhookSecret sets WebhookSecret field to given value.

### HasWebhookSecret

`func (o *OpsgenieNotificationIntegrationIn) HasWebhookSecret() bool`

HasWebhookSecret returns a boolean if a field has been set.

### SetWebhookSecretNil

`func (o *OpsgenieNotificationIntegrationIn) SetWebhookSecretNil(b bool)`

 SetWebhookSecretNil sets the value for WebhookSecret to be an explicit nil

### UnsetWebhookSecret
`func (o *OpsgenieNotificationIntegrationIn) UnsetWebhookSecret()`

UnsetWebhookSecret ensures that no value is present for WebhookSecret, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


