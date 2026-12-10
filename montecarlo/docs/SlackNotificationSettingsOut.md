# SlackNotificationSettingsOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReplyWarning** | **bool** | Whether replies in an alert&#39;s thread carry a privacy warning. | 
**BroadcastUpdates** | **bool** | Whether updates posted in an alert&#39;s thread are also sent to the channel. | 

## Methods

### NewSlackNotificationSettingsOut

`func NewSlackNotificationSettingsOut(replyWarning bool, broadcastUpdates bool, ) *SlackNotificationSettingsOut`

NewSlackNotificationSettingsOut instantiates a new SlackNotificationSettingsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSlackNotificationSettingsOutWithDefaults

`func NewSlackNotificationSettingsOutWithDefaults() *SlackNotificationSettingsOut`

NewSlackNotificationSettingsOutWithDefaults instantiates a new SlackNotificationSettingsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReplyWarning

`func (o *SlackNotificationSettingsOut) GetReplyWarning() bool`

GetReplyWarning returns the ReplyWarning field if non-nil, zero value otherwise.

### GetReplyWarningOk

`func (o *SlackNotificationSettingsOut) GetReplyWarningOk() (*bool, bool)`

GetReplyWarningOk returns a tuple with the ReplyWarning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyWarning

`func (o *SlackNotificationSettingsOut) SetReplyWarning(v bool)`

SetReplyWarning sets ReplyWarning field to given value.


### GetBroadcastUpdates

`func (o *SlackNotificationSettingsOut) GetBroadcastUpdates() bool`

GetBroadcastUpdates returns the BroadcastUpdates field if non-nil, zero value otherwise.

### GetBroadcastUpdatesOk

`func (o *SlackNotificationSettingsOut) GetBroadcastUpdatesOk() (*bool, bool)`

GetBroadcastUpdatesOk returns a tuple with the BroadcastUpdates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBroadcastUpdates

`func (o *SlackNotificationSettingsOut) SetBroadcastUpdates(v bool)`

SetBroadcastUpdates sets BroadcastUpdates field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


