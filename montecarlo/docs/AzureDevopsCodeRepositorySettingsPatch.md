# AzureDevopsCodeRepositorySettingsPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectIds** | Pointer to **[]string** | Azure DevOps projects whose every repository is selected. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. | [optional] 
**Repositories** | Pointer to **[]string** | Azure DevOps repositories selected one by one, as &#x60;&lt;project id&gt;/&lt;repository id&gt;&#x60;. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. | [optional] 

## Methods

### NewAzureDevopsCodeRepositorySettingsPatch

`func NewAzureDevopsCodeRepositorySettingsPatch() *AzureDevopsCodeRepositorySettingsPatch`

NewAzureDevopsCodeRepositorySettingsPatch instantiates a new AzureDevopsCodeRepositorySettingsPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsCodeRepositorySettingsPatchWithDefaults

`func NewAzureDevopsCodeRepositorySettingsPatchWithDefaults() *AzureDevopsCodeRepositorySettingsPatch`

NewAzureDevopsCodeRepositorySettingsPatchWithDefaults instantiates a new AzureDevopsCodeRepositorySettingsPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectIds

`func (o *AzureDevopsCodeRepositorySettingsPatch) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *AzureDevopsCodeRepositorySettingsPatch) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *AzureDevopsCodeRepositorySettingsPatch) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.

### HasProjectIds

`func (o *AzureDevopsCodeRepositorySettingsPatch) HasProjectIds() bool`

HasProjectIds returns a boolean if a field has been set.

### SetProjectIdsNil

`func (o *AzureDevopsCodeRepositorySettingsPatch) SetProjectIdsNil(b bool)`

 SetProjectIdsNil sets the value for ProjectIds to be an explicit nil

### UnsetProjectIds
`func (o *AzureDevopsCodeRepositorySettingsPatch) UnsetProjectIds()`

UnsetProjectIds ensures that no value is present for ProjectIds, not even an explicit nil
### GetRepositories

`func (o *AzureDevopsCodeRepositorySettingsPatch) GetRepositories() []string`

GetRepositories returns the Repositories field if non-nil, zero value otherwise.

### GetRepositoriesOk

`func (o *AzureDevopsCodeRepositorySettingsPatch) GetRepositoriesOk() (*[]string, bool)`

GetRepositoriesOk returns a tuple with the Repositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositories

`func (o *AzureDevopsCodeRepositorySettingsPatch) SetRepositories(v []string)`

SetRepositories sets Repositories field to given value.

### HasRepositories

`func (o *AzureDevopsCodeRepositorySettingsPatch) HasRepositories() bool`

HasRepositories returns a boolean if a field has been set.

### SetRepositoriesNil

`func (o *AzureDevopsCodeRepositorySettingsPatch) SetRepositoriesNil(b bool)`

 SetRepositoriesNil sets the value for Repositories to be an explicit nil

### UnsetRepositories
`func (o *AzureDevopsCodeRepositorySettingsPatch) UnsetRepositories()`

UnsetRepositories ensures that no value is present for Repositories, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


