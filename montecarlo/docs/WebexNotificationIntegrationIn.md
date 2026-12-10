# WebexNotificationIntegrationIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The integration&#39;s name in Monte Carlo. It does not need to be unique. | 
**BotToken** | **string** | The access token of the Webex bot that posts the alerts. Printable ASCII characters only, with no spaces. Stored by Monte Carlo and never returned. | 

## Methods

### NewWebexNotificationIntegrationIn

`func NewWebexNotificationIntegrationIn(name string, botToken string, ) *WebexNotificationIntegrationIn`

NewWebexNotificationIntegrationIn instantiates a new WebexNotificationIntegrationIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebexNotificationIntegrationInWithDefaults

`func NewWebexNotificationIntegrationInWithDefaults() *WebexNotificationIntegrationIn`

NewWebexNotificationIntegrationInWithDefaults instantiates a new WebexNotificationIntegrationIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *WebexNotificationIntegrationIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *WebexNotificationIntegrationIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *WebexNotificationIntegrationIn) SetName(v string)`

SetName sets Name field to given value.


### GetBotToken

`func (o *WebexNotificationIntegrationIn) GetBotToken() string`

GetBotToken returns the BotToken field if non-nil, zero value otherwise.

### GetBotTokenOk

`func (o *WebexNotificationIntegrationIn) GetBotTokenOk() (*string, bool)`

GetBotTokenOk returns a tuple with the BotToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBotToken

`func (o *WebexNotificationIntegrationIn) SetBotToken(v string)`

SetBotToken sets BotToken field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


