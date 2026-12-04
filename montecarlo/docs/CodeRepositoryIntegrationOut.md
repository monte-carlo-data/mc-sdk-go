# CodeRepositoryIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Type** | [**CodeRepositoryProvider**](CodeRepositoryProvider.md) | The code host the integration connects to. | 
**Name** | **NullableString** | The integration&#39;s name. Null when none was set. | 
**Organization** | **NullableString** | Set for GitHub and Azure DevOps. Null for GitLab, Bitbucket and a pending GitHub Enterprise Server integration. | 
**Host** | **string** | The code host&#39;s address, such as &#x60;github.com&#x60;. | 
**Status** | [**CodeRepositoryIntegrationStatus**](CodeRepositoryIntegrationStatus.md) | Whether the integration finished connecting to the code host. | 
**CreatedBy** | **NullableString** | Email of the person who added the integration. Null when that user no longer exists. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewCodeRepositoryIntegrationOut

`func NewCodeRepositoryIntegrationOut(id string, type_ CodeRepositoryProvider, name NullableString, organization NullableString, host string, status CodeRepositoryIntegrationStatus, createdBy NullableString, createdTime time.Time, updatedTime time.Time, ) *CodeRepositoryIntegrationOut`

NewCodeRepositoryIntegrationOut instantiates a new CodeRepositoryIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCodeRepositoryIntegrationOutWithDefaults

`func NewCodeRepositoryIntegrationOutWithDefaults() *CodeRepositoryIntegrationOut`

NewCodeRepositoryIntegrationOutWithDefaults instantiates a new CodeRepositoryIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CodeRepositoryIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CodeRepositoryIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CodeRepositoryIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetType

`func (o *CodeRepositoryIntegrationOut) GetType() CodeRepositoryProvider`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CodeRepositoryIntegrationOut) GetTypeOk() (*CodeRepositoryProvider, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CodeRepositoryIntegrationOut) SetType(v CodeRepositoryProvider)`

SetType sets Type field to given value.


### GetName

`func (o *CodeRepositoryIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CodeRepositoryIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CodeRepositoryIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *CodeRepositoryIntegrationOut) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *CodeRepositoryIntegrationOut) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetOrganization

`func (o *CodeRepositoryIntegrationOut) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *CodeRepositoryIntegrationOut) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *CodeRepositoryIntegrationOut) SetOrganization(v string)`

SetOrganization sets Organization field to given value.


### SetOrganizationNil

`func (o *CodeRepositoryIntegrationOut) SetOrganizationNil(b bool)`

 SetOrganizationNil sets the value for Organization to be an explicit nil

### UnsetOrganization
`func (o *CodeRepositoryIntegrationOut) UnsetOrganization()`

UnsetOrganization ensures that no value is present for Organization, not even an explicit nil
### GetHost

`func (o *CodeRepositoryIntegrationOut) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *CodeRepositoryIntegrationOut) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *CodeRepositoryIntegrationOut) SetHost(v string)`

SetHost sets Host field to given value.


### GetStatus

`func (o *CodeRepositoryIntegrationOut) GetStatus() CodeRepositoryIntegrationStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CodeRepositoryIntegrationOut) GetStatusOk() (*CodeRepositoryIntegrationStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CodeRepositoryIntegrationOut) SetStatus(v CodeRepositoryIntegrationStatus)`

SetStatus sets Status field to given value.


### GetCreatedBy

`func (o *CodeRepositoryIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *CodeRepositoryIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *CodeRepositoryIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *CodeRepositoryIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *CodeRepositoryIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *CodeRepositoryIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *CodeRepositoryIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *CodeRepositoryIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedTime

`func (o *CodeRepositoryIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *CodeRepositoryIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *CodeRepositoryIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


