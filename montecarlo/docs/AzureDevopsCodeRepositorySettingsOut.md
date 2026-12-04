# AzureDevopsCodeRepositorySettingsOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectIds** | **[]string** | Azure DevOps projects whose every repository is selected. Sorted. | 
**Repositories** | **[]string** | Azure DevOps repositories selected one by one, as &#x60;&lt;project id&gt;/&lt;repository id&gt;&#x60;. Sorted. | 

## Methods

### NewAzureDevopsCodeRepositorySettingsOut

`func NewAzureDevopsCodeRepositorySettingsOut(projectIds []string, repositories []string, ) *AzureDevopsCodeRepositorySettingsOut`

NewAzureDevopsCodeRepositorySettingsOut instantiates a new AzureDevopsCodeRepositorySettingsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsCodeRepositorySettingsOutWithDefaults

`func NewAzureDevopsCodeRepositorySettingsOutWithDefaults() *AzureDevopsCodeRepositorySettingsOut`

NewAzureDevopsCodeRepositorySettingsOutWithDefaults instantiates a new AzureDevopsCodeRepositorySettingsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectIds

`func (o *AzureDevopsCodeRepositorySettingsOut) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *AzureDevopsCodeRepositorySettingsOut) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *AzureDevopsCodeRepositorySettingsOut) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.


### GetRepositories

`func (o *AzureDevopsCodeRepositorySettingsOut) GetRepositories() []string`

GetRepositories returns the Repositories field if non-nil, zero value otherwise.

### GetRepositoriesOk

`func (o *AzureDevopsCodeRepositorySettingsOut) GetRepositoriesOk() (*[]string, bool)`

GetRepositoriesOk returns a tuple with the Repositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositories

`func (o *AzureDevopsCodeRepositorySettingsOut) SetRepositories(v []string)`

SetRepositories sets Repositories field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


