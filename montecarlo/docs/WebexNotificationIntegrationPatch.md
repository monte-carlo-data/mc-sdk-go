# WebexNotificationIntegrationPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**BotToken** | Pointer to **NullableString** | A new bot access token, which replaces the stored one. Printable ASCII characters only, with no spaces. Left out or null, the stored token is kept. Never returned. | [optional] 

## Methods

### NewWebexNotificationIntegrationPatch

`func NewWebexNotificationIntegrationPatch() *WebexNotificationIntegrationPatch`

NewWebexNotificationIntegrationPatch instantiates a new WebexNotificationIntegrationPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebexNotificationIntegrationPatchWithDefaults

`func NewWebexNotificationIntegrationPatchWithDefaults() *WebexNotificationIntegrationPatch`

NewWebexNotificationIntegrationPatchWithDefaults instantiates a new WebexNotificationIntegrationPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *WebexNotificationIntegrationPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *WebexNotificationIntegrationPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *WebexNotificationIntegrationPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *WebexNotificationIntegrationPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *WebexNotificationIntegrationPatch) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *WebexNotificationIntegrationPatch) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetBotToken

`func (o *WebexNotificationIntegrationPatch) GetBotToken() string`

GetBotToken returns the BotToken field if non-nil, zero value otherwise.

### GetBotTokenOk

`func (o *WebexNotificationIntegrationPatch) GetBotTokenOk() (*string, bool)`

GetBotTokenOk returns a tuple with the BotToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBotToken

`func (o *WebexNotificationIntegrationPatch) SetBotToken(v string)`

SetBotToken sets BotToken field to given value.

### HasBotToken

`func (o *WebexNotificationIntegrationPatch) HasBotToken() bool`

HasBotToken returns a boolean if a field has been set.

### SetBotTokenNil

`func (o *WebexNotificationIntegrationPatch) SetBotTokenNil(b bool)`

 SetBotTokenNil sets the value for BotToken to be an explicit nil

### UnsetBotToken
`func (o *WebexNotificationIntegrationPatch) UnsetBotToken()`

UnsetBotToken ensures that no value is present for BotToken, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


