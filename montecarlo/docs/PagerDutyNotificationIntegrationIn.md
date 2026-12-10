# PagerDutyNotificationIntegrationIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The integration&#39;s name in Monte Carlo. It does not need to be unique. | 
**RoutingKey** | **string** | The routing key of the service&#39;s Events API v2 integration, or of an Event Orchestration: 32 letters and digits. No other integration in your account may use it. Stored by Monte Carlo and never returned. | 
**WebhookEnabled** | Pointer to **bool** | Whether Monte Carlo applies incident updates that PagerDuty sends to the integration&#39;s &#x60;webhook_url&#x60;. | [optional] [default to false]
**WebhookSecret** | Pointer to **NullableString** | The secret of the PagerDuty webhook subscription, for checking the signature of its events. Stored by Monte Carlo and never returned. | [optional] 

## Methods

### NewPagerDutyNotificationIntegrationIn

`func NewPagerDutyNotificationIntegrationIn(name string, routingKey string, ) *PagerDutyNotificationIntegrationIn`

NewPagerDutyNotificationIntegrationIn instantiates a new PagerDutyNotificationIntegrationIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPagerDutyNotificationIntegrationInWithDefaults

`func NewPagerDutyNotificationIntegrationInWithDefaults() *PagerDutyNotificationIntegrationIn`

NewPagerDutyNotificationIntegrationInWithDefaults instantiates a new PagerDutyNotificationIntegrationIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PagerDutyNotificationIntegrationIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PagerDutyNotificationIntegrationIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PagerDutyNotificationIntegrationIn) SetName(v string)`

SetName sets Name field to given value.


### GetRoutingKey

`func (o *PagerDutyNotificationIntegrationIn) GetRoutingKey() string`

GetRoutingKey returns the RoutingKey field if non-nil, zero value otherwise.

### GetRoutingKeyOk

`func (o *PagerDutyNotificationIntegrationIn) GetRoutingKeyOk() (*string, bool)`

GetRoutingKeyOk returns a tuple with the RoutingKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoutingKey

`func (o *PagerDutyNotificationIntegrationIn) SetRoutingKey(v string)`

SetRoutingKey sets RoutingKey field to given value.


### GetWebhookEnabled

`func (o *PagerDutyNotificationIntegrationIn) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *PagerDutyNotificationIntegrationIn) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *PagerDutyNotificationIntegrationIn) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.

### HasWebhookEnabled

`func (o *PagerDutyNotificationIntegrationIn) HasWebhookEnabled() bool`

HasWebhookEnabled returns a boolean if a field has been set.

### GetWebhookSecret

`func (o *PagerDutyNotificationIntegrationIn) GetWebhookSecret() string`

GetWebhookSecret returns the WebhookSecret field if non-nil, zero value otherwise.

### GetWebhookSecretOk

`func (o *PagerDutyNotificationIntegrationIn) GetWebhookSecretOk() (*string, bool)`

GetWebhookSecretOk returns a tuple with the WebhookSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecret

`func (o *PagerDutyNotificationIntegrationIn) SetWebhookSecret(v string)`

SetWebhookSecret sets WebhookSecret field to given value.

### HasWebhookSecret

`func (o *PagerDutyNotificationIntegrationIn) HasWebhookSecret() bool`

HasWebhookSecret returns a boolean if a field has been set.

### SetWebhookSecretNil

`func (o *PagerDutyNotificationIntegrationIn) SetWebhookSecretNil(b bool)`

 SetWebhookSecretNil sets the value for WebhookSecret to be an explicit nil

### UnsetWebhookSecret
`func (o *PagerDutyNotificationIntegrationIn) UnsetWebhookSecret()`

UnsetWebhookSecret ensures that no value is present for WebhookSecret, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


