# SlackNotificationSettingsPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReplyWarning** | Pointer to **NullableBool** | Whether replies in an alert&#39;s thread carry a privacy warning. Left out, it is kept. Null turns it off. | [optional] 
**BroadcastUpdates** | Pointer to **NullableBool** | Whether updates posted in an alert&#39;s thread are also sent to the channel. Left out, it is kept. Null turns it on. | [optional] 

## Methods

### NewSlackNotificationSettingsPatch

`func NewSlackNotificationSettingsPatch() *SlackNotificationSettingsPatch`

NewSlackNotificationSettingsPatch instantiates a new SlackNotificationSettingsPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSlackNotificationSettingsPatchWithDefaults

`func NewSlackNotificationSettingsPatchWithDefaults() *SlackNotificationSettingsPatch`

NewSlackNotificationSettingsPatchWithDefaults instantiates a new SlackNotificationSettingsPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReplyWarning

`func (o *SlackNotificationSettingsPatch) GetReplyWarning() bool`

GetReplyWarning returns the ReplyWarning field if non-nil, zero value otherwise.

### GetReplyWarningOk

`func (o *SlackNotificationSettingsPatch) GetReplyWarningOk() (*bool, bool)`

GetReplyWarningOk returns a tuple with the ReplyWarning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyWarning

`func (o *SlackNotificationSettingsPatch) SetReplyWarning(v bool)`

SetReplyWarning sets ReplyWarning field to given value.

### HasReplyWarning

`func (o *SlackNotificationSettingsPatch) HasReplyWarning() bool`

HasReplyWarning returns a boolean if a field has been set.

### SetReplyWarningNil

`func (o *SlackNotificationSettingsPatch) SetReplyWarningNil(b bool)`

 SetReplyWarningNil sets the value for ReplyWarning to be an explicit nil

### UnsetReplyWarning
`func (o *SlackNotificationSettingsPatch) UnsetReplyWarning()`

UnsetReplyWarning ensures that no value is present for ReplyWarning, not even an explicit nil
### GetBroadcastUpdates

`func (o *SlackNotificationSettingsPatch) GetBroadcastUpdates() bool`

GetBroadcastUpdates returns the BroadcastUpdates field if non-nil, zero value otherwise.

### GetBroadcastUpdatesOk

`func (o *SlackNotificationSettingsPatch) GetBroadcastUpdatesOk() (*bool, bool)`

GetBroadcastUpdatesOk returns a tuple with the BroadcastUpdates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBroadcastUpdates

`func (o *SlackNotificationSettingsPatch) SetBroadcastUpdates(v bool)`

SetBroadcastUpdates sets BroadcastUpdates field to given value.

### HasBroadcastUpdates

`func (o *SlackNotificationSettingsPatch) HasBroadcastUpdates() bool`

HasBroadcastUpdates returns a boolean if a field has been set.

### SetBroadcastUpdatesNil

`func (o *SlackNotificationSettingsPatch) SetBroadcastUpdatesNil(b bool)`

 SetBroadcastUpdatesNil sets the value for BroadcastUpdates to be an explicit nil

### UnsetBroadcastUpdates
`func (o *SlackNotificationSettingsPatch) UnsetBroadcastUpdates()`

UnsetBroadcastUpdates ensures that no value is present for BroadcastUpdates, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


