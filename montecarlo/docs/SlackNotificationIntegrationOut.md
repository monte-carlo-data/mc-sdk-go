# SlackNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **NullableString** | The workspace name. Null when Slack never sent one. Read-only. | 
**Status** | [**NotificationIntegrationStatus**](NotificationIntegrationStatus.md) | Whether the integration can deliver alerts. | 
**ChannelCount** | **int32** | How many notification channels deliver alerts through the integration, including channels that belong to no audience. | 
**TeamId** | **NullableString** | The Slack workspace id, such as &#x60;T0123ABCD&#x60;. Null for an app installed across a whole Enterprise Grid organization. | 
**EnterpriseId** | **NullableString** | The Enterprise Grid organization id. Null outside Enterprise Grid. | 
**Health** | **string** | &#x60;OK&#x60;, or the reason Slack gave when the app&#39;s access stopped working. | 
**CreatedBy** | **NullableString** | The user who connected the workspace. | 
**CreatedTime** | **time.Time** | When the workspace was connected. | 

## Methods

### NewSlackNotificationIntegrationOut

`func NewSlackNotificationIntegrationOut(id string, name NullableString, status NotificationIntegrationStatus, channelCount int32, teamId NullableString, enterpriseId NullableString, health string, createdBy NullableString, createdTime time.Time, ) *SlackNotificationIntegrationOut`

NewSlackNotificationIntegrationOut instantiates a new SlackNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSlackNotificationIntegrationOutWithDefaults

`func NewSlackNotificationIntegrationOutWithDefaults() *SlackNotificationIntegrationOut`

NewSlackNotificationIntegrationOutWithDefaults instantiates a new SlackNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SlackNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SlackNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SlackNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *SlackNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SlackNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SlackNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *SlackNotificationIntegrationOut) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *SlackNotificationIntegrationOut) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetStatus

`func (o *SlackNotificationIntegrationOut) GetStatus() NotificationIntegrationStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *SlackNotificationIntegrationOut) GetStatusOk() (*NotificationIntegrationStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *SlackNotificationIntegrationOut) SetStatus(v NotificationIntegrationStatus)`

SetStatus sets Status field to given value.


### GetChannelCount

`func (o *SlackNotificationIntegrationOut) GetChannelCount() int32`

GetChannelCount returns the ChannelCount field if non-nil, zero value otherwise.

### GetChannelCountOk

`func (o *SlackNotificationIntegrationOut) GetChannelCountOk() (*int32, bool)`

GetChannelCountOk returns a tuple with the ChannelCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelCount

`func (o *SlackNotificationIntegrationOut) SetChannelCount(v int32)`

SetChannelCount sets ChannelCount field to given value.


### GetTeamId

`func (o *SlackNotificationIntegrationOut) GetTeamId() string`

GetTeamId returns the TeamId field if non-nil, zero value otherwise.

### GetTeamIdOk

`func (o *SlackNotificationIntegrationOut) GetTeamIdOk() (*string, bool)`

GetTeamIdOk returns a tuple with the TeamId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamId

`func (o *SlackNotificationIntegrationOut) SetTeamId(v string)`

SetTeamId sets TeamId field to given value.


### SetTeamIdNil

`func (o *SlackNotificationIntegrationOut) SetTeamIdNil(b bool)`

 SetTeamIdNil sets the value for TeamId to be an explicit nil

### UnsetTeamId
`func (o *SlackNotificationIntegrationOut) UnsetTeamId()`

UnsetTeamId ensures that no value is present for TeamId, not even an explicit nil
### GetEnterpriseId

`func (o *SlackNotificationIntegrationOut) GetEnterpriseId() string`

GetEnterpriseId returns the EnterpriseId field if non-nil, zero value otherwise.

### GetEnterpriseIdOk

`func (o *SlackNotificationIntegrationOut) GetEnterpriseIdOk() (*string, bool)`

GetEnterpriseIdOk returns a tuple with the EnterpriseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnterpriseId

`func (o *SlackNotificationIntegrationOut) SetEnterpriseId(v string)`

SetEnterpriseId sets EnterpriseId field to given value.


### SetEnterpriseIdNil

`func (o *SlackNotificationIntegrationOut) SetEnterpriseIdNil(b bool)`

 SetEnterpriseIdNil sets the value for EnterpriseId to be an explicit nil

### UnsetEnterpriseId
`func (o *SlackNotificationIntegrationOut) UnsetEnterpriseId()`

UnsetEnterpriseId ensures that no value is present for EnterpriseId, not even an explicit nil
### GetHealth

`func (o *SlackNotificationIntegrationOut) GetHealth() string`

GetHealth returns the Health field if non-nil, zero value otherwise.

### GetHealthOk

`func (o *SlackNotificationIntegrationOut) GetHealthOk() (*string, bool)`

GetHealthOk returns a tuple with the Health field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealth

`func (o *SlackNotificationIntegrationOut) SetHealth(v string)`

SetHealth sets Health field to given value.


### GetCreatedBy

`func (o *SlackNotificationIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *SlackNotificationIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *SlackNotificationIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *SlackNotificationIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *SlackNotificationIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *SlackNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *SlackNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *SlackNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


