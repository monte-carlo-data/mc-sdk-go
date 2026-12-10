# WebexNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. | 
**CreatedBy** | **NullableString** | Email of the person who added the integration. Null when that is not recorded, or the user no longer exists. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedBy** | **NullableString** | Email of the person who last changed the integration. Null when that is not recorded, or the user no longer exists. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewWebexNotificationIntegrationOut

`func NewWebexNotificationIntegrationOut(id string, name string, createdBy NullableString, createdTime time.Time, updatedBy NullableString, updatedTime time.Time, ) *WebexNotificationIntegrationOut`

NewWebexNotificationIntegrationOut instantiates a new WebexNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebexNotificationIntegrationOutWithDefaults

`func NewWebexNotificationIntegrationOutWithDefaults() *WebexNotificationIntegrationOut`

NewWebexNotificationIntegrationOutWithDefaults instantiates a new WebexNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WebexNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WebexNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WebexNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *WebexNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *WebexNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *WebexNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### GetCreatedBy

`func (o *WebexNotificationIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *WebexNotificationIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *WebexNotificationIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *WebexNotificationIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *WebexNotificationIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *WebexNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *WebexNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *WebexNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedBy

`func (o *WebexNotificationIntegrationOut) GetUpdatedBy() string`

GetUpdatedBy returns the UpdatedBy field if non-nil, zero value otherwise.

### GetUpdatedByOk

`func (o *WebexNotificationIntegrationOut) GetUpdatedByOk() (*string, bool)`

GetUpdatedByOk returns a tuple with the UpdatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedBy

`func (o *WebexNotificationIntegrationOut) SetUpdatedBy(v string)`

SetUpdatedBy sets UpdatedBy field to given value.


### SetUpdatedByNil

`func (o *WebexNotificationIntegrationOut) SetUpdatedByNil(b bool)`

 SetUpdatedByNil sets the value for UpdatedBy to be an explicit nil

### UnsetUpdatedBy
`func (o *WebexNotificationIntegrationOut) UnsetUpdatedBy()`

UnsetUpdatedBy ensures that no value is present for UpdatedBy, not even an explicit nil
### GetUpdatedTime

`func (o *WebexNotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *WebexNotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *WebexNotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


