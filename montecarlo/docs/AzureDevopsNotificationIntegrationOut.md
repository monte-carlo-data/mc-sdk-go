# AzureDevopsNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. | 
**Organization** | **string** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. | 
**CreatedBy** | **NullableString** | Email of the person who added the integration. Null when that is not recorded, or the user no longer exists. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedBy** | **NullableString** | Email of the person who last changed the integration. Null when that is not recorded, or the user no longer exists. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewAzureDevopsNotificationIntegrationOut

`func NewAzureDevopsNotificationIntegrationOut(id string, name string, organization string, createdBy NullableString, createdTime time.Time, updatedBy NullableString, updatedTime time.Time, ) *AzureDevopsNotificationIntegrationOut`

NewAzureDevopsNotificationIntegrationOut instantiates a new AzureDevopsNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsNotificationIntegrationOutWithDefaults

`func NewAzureDevopsNotificationIntegrationOutWithDefaults() *AzureDevopsNotificationIntegrationOut`

NewAzureDevopsNotificationIntegrationOutWithDefaults instantiates a new AzureDevopsNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AzureDevopsNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AzureDevopsNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AzureDevopsNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *AzureDevopsNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AzureDevopsNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AzureDevopsNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### GetOrganization

`func (o *AzureDevopsNotificationIntegrationOut) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *AzureDevopsNotificationIntegrationOut) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *AzureDevopsNotificationIntegrationOut) SetOrganization(v string)`

SetOrganization sets Organization field to given value.


### GetCreatedBy

`func (o *AzureDevopsNotificationIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *AzureDevopsNotificationIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *AzureDevopsNotificationIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *AzureDevopsNotificationIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *AzureDevopsNotificationIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *AzureDevopsNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *AzureDevopsNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *AzureDevopsNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedBy

`func (o *AzureDevopsNotificationIntegrationOut) GetUpdatedBy() string`

GetUpdatedBy returns the UpdatedBy field if non-nil, zero value otherwise.

### GetUpdatedByOk

`func (o *AzureDevopsNotificationIntegrationOut) GetUpdatedByOk() (*string, bool)`

GetUpdatedByOk returns a tuple with the UpdatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedBy

`func (o *AzureDevopsNotificationIntegrationOut) SetUpdatedBy(v string)`

SetUpdatedBy sets UpdatedBy field to given value.


### SetUpdatedByNil

`func (o *AzureDevopsNotificationIntegrationOut) SetUpdatedByNil(b bool)`

 SetUpdatedByNil sets the value for UpdatedBy to be an explicit nil

### UnsetUpdatedBy
`func (o *AzureDevopsNotificationIntegrationOut) UnsetUpdatedBy()`

UnsetUpdatedBy ensures that no value is present for UpdatedBy, not even an explicit nil
### GetUpdatedTime

`func (o *AzureDevopsNotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *AzureDevopsNotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *AzureDevopsNotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


