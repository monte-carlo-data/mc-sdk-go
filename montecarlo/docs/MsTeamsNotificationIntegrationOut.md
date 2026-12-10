# MsTeamsNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **string** | The team name. Read-only. | 
**Status** | [**NotificationIntegrationStatus**](NotificationIntegrationStatus.md) | Whether the integration can deliver alerts. | 
**ChannelCount** | **int32** | How many notification channels deliver alerts through the integration, including channels that belong to no audience. | 
**TeamId** | **NullableString** | The Microsoft Teams team id. | 
**CreatedTime** | **time.Time** | When the team was linked. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewMsTeamsNotificationIntegrationOut

`func NewMsTeamsNotificationIntegrationOut(id string, name string, status NotificationIntegrationStatus, channelCount int32, teamId NullableString, createdTime time.Time, updatedTime time.Time, ) *MsTeamsNotificationIntegrationOut`

NewMsTeamsNotificationIntegrationOut instantiates a new MsTeamsNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMsTeamsNotificationIntegrationOutWithDefaults

`func NewMsTeamsNotificationIntegrationOutWithDefaults() *MsTeamsNotificationIntegrationOut`

NewMsTeamsNotificationIntegrationOutWithDefaults instantiates a new MsTeamsNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MsTeamsNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MsTeamsNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MsTeamsNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *MsTeamsNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MsTeamsNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MsTeamsNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### GetStatus

`func (o *MsTeamsNotificationIntegrationOut) GetStatus() NotificationIntegrationStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *MsTeamsNotificationIntegrationOut) GetStatusOk() (*NotificationIntegrationStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *MsTeamsNotificationIntegrationOut) SetStatus(v NotificationIntegrationStatus)`

SetStatus sets Status field to given value.


### GetChannelCount

`func (o *MsTeamsNotificationIntegrationOut) GetChannelCount() int32`

GetChannelCount returns the ChannelCount field if non-nil, zero value otherwise.

### GetChannelCountOk

`func (o *MsTeamsNotificationIntegrationOut) GetChannelCountOk() (*int32, bool)`

GetChannelCountOk returns a tuple with the ChannelCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelCount

`func (o *MsTeamsNotificationIntegrationOut) SetChannelCount(v int32)`

SetChannelCount sets ChannelCount field to given value.


### GetTeamId

`func (o *MsTeamsNotificationIntegrationOut) GetTeamId() string`

GetTeamId returns the TeamId field if non-nil, zero value otherwise.

### GetTeamIdOk

`func (o *MsTeamsNotificationIntegrationOut) GetTeamIdOk() (*string, bool)`

GetTeamIdOk returns a tuple with the TeamId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamId

`func (o *MsTeamsNotificationIntegrationOut) SetTeamId(v string)`

SetTeamId sets TeamId field to given value.


### SetTeamIdNil

`func (o *MsTeamsNotificationIntegrationOut) SetTeamIdNil(b bool)`

 SetTeamIdNil sets the value for TeamId to be an explicit nil

### UnsetTeamId
`func (o *MsTeamsNotificationIntegrationOut) UnsetTeamId()`

UnsetTeamId ensures that no value is present for TeamId, not even an explicit nil
### GetCreatedTime

`func (o *MsTeamsNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *MsTeamsNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *MsTeamsNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedTime

`func (o *MsTeamsNotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *MsTeamsNotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *MsTeamsNotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


