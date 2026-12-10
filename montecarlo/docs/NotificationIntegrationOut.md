# NotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Kind** | [**NotificationIntegrationKind**](NotificationIntegrationKind.md) | The tool the integration delivers alerts to. | 
**Name** | **NullableString** | The integration&#39;s name. For Slack and Microsoft Teams, the workspace or team name. Null when Slack never sent a workspace name. | 
**Status** | [**NotificationIntegrationStatus**](NotificationIntegrationStatus.md) | Whether the integration can deliver alerts. | 
**IsBrowserInstalled** | **bool** | True for Slack and Microsoft Teams, which are installed from the app in a browser. The API cannot create them. | 
**ChannelCount** | **int32** | How many notification channels deliver alerts through the integration, including channels that belong to no audience. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedTime** | **NullableTime** | When Monte Carlo last updated the integration&#39;s record. Null for Slack, which keeps no such time. | 

## Methods

### NewNotificationIntegrationOut

`func NewNotificationIntegrationOut(id string, kind NotificationIntegrationKind, name NullableString, status NotificationIntegrationStatus, isBrowserInstalled bool, channelCount int32, createdTime time.Time, updatedTime NullableTime, ) *NotificationIntegrationOut`

NewNotificationIntegrationOut instantiates a new NotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationIntegrationOutWithDefaults

`func NewNotificationIntegrationOutWithDefaults() *NotificationIntegrationOut`

NewNotificationIntegrationOutWithDefaults instantiates a new NotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *NotificationIntegrationOut) GetKind() NotificationIntegrationKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *NotificationIntegrationOut) GetKindOk() (*NotificationIntegrationKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *NotificationIntegrationOut) SetKind(v NotificationIntegrationKind)`

SetKind sets Kind field to given value.


### GetName

`func (o *NotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *NotificationIntegrationOut) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *NotificationIntegrationOut) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetStatus

`func (o *NotificationIntegrationOut) GetStatus() NotificationIntegrationStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NotificationIntegrationOut) GetStatusOk() (*NotificationIntegrationStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NotificationIntegrationOut) SetStatus(v NotificationIntegrationStatus)`

SetStatus sets Status field to given value.


### GetIsBrowserInstalled

`func (o *NotificationIntegrationOut) GetIsBrowserInstalled() bool`

GetIsBrowserInstalled returns the IsBrowserInstalled field if non-nil, zero value otherwise.

### GetIsBrowserInstalledOk

`func (o *NotificationIntegrationOut) GetIsBrowserInstalledOk() (*bool, bool)`

GetIsBrowserInstalledOk returns a tuple with the IsBrowserInstalled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsBrowserInstalled

`func (o *NotificationIntegrationOut) SetIsBrowserInstalled(v bool)`

SetIsBrowserInstalled sets IsBrowserInstalled field to given value.


### GetChannelCount

`func (o *NotificationIntegrationOut) GetChannelCount() int32`

GetChannelCount returns the ChannelCount field if non-nil, zero value otherwise.

### GetChannelCountOk

`func (o *NotificationIntegrationOut) GetChannelCountOk() (*int32, bool)`

GetChannelCountOk returns a tuple with the ChannelCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelCount

`func (o *NotificationIntegrationOut) SetChannelCount(v int32)`

SetChannelCount sets ChannelCount field to given value.


### GetCreatedTime

`func (o *NotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *NotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *NotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedTime

`func (o *NotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *NotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *NotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.


### SetUpdatedTimeNil

`func (o *NotificationIntegrationOut) SetUpdatedTimeNil(b bool)`

 SetUpdatedTimeNil sets the value for UpdatedTime to be an explicit nil

### UnsetUpdatedTime
`func (o *NotificationIntegrationOut) UnsetUpdatedTime()`

UnsetUpdatedTime ensures that no value is present for UpdatedTime, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


