# AzureDevopsAvailableRepositoryOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Repository** | **string** | The repository as &#x60;&lt;project id&gt;/&lt;repository id&gt;&#x60;, the form the settings&#39; &#x60;repositories&#x60; take. | 
**ProjectId** | **string** | The repository&#39;s project, in the form the settings&#39; &#x60;project_ids&#x60; take. | 
**ProjectName** | **string** | The project&#39;s name. | 
**Name** | **string** | The repository&#39;s name. | 
**Selected** | **bool** | Whether the repository is in the settings&#39; &#x60;repositories&#x60;. | 
**ProjectSelected** | **bool** | Whether the repository&#39;s project is in the settings&#39; &#x60;project_ids&#x60;. | 

## Methods

### NewAzureDevopsAvailableRepositoryOut

`func NewAzureDevopsAvailableRepositoryOut(repository string, projectId string, projectName string, name string, selected bool, projectSelected bool, ) *AzureDevopsAvailableRepositoryOut`

NewAzureDevopsAvailableRepositoryOut instantiates a new AzureDevopsAvailableRepositoryOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsAvailableRepositoryOutWithDefaults

`func NewAzureDevopsAvailableRepositoryOutWithDefaults() *AzureDevopsAvailableRepositoryOut`

NewAzureDevopsAvailableRepositoryOutWithDefaults instantiates a new AzureDevopsAvailableRepositoryOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRepository

`func (o *AzureDevopsAvailableRepositoryOut) GetRepository() string`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *AzureDevopsAvailableRepositoryOut) GetRepositoryOk() (*string, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *AzureDevopsAvailableRepositoryOut) SetRepository(v string)`

SetRepository sets Repository field to given value.


### GetProjectId

`func (o *AzureDevopsAvailableRepositoryOut) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *AzureDevopsAvailableRepositoryOut) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *AzureDevopsAvailableRepositoryOut) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *AzureDevopsAvailableRepositoryOut) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *AzureDevopsAvailableRepositoryOut) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *AzureDevopsAvailableRepositoryOut) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetName

`func (o *AzureDevopsAvailableRepositoryOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AzureDevopsAvailableRepositoryOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AzureDevopsAvailableRepositoryOut) SetName(v string)`

SetName sets Name field to given value.


### GetSelected

`func (o *AzureDevopsAvailableRepositoryOut) GetSelected() bool`

GetSelected returns the Selected field if non-nil, zero value otherwise.

### GetSelectedOk

`func (o *AzureDevopsAvailableRepositoryOut) GetSelectedOk() (*bool, bool)`

GetSelectedOk returns a tuple with the Selected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelected

`func (o *AzureDevopsAvailableRepositoryOut) SetSelected(v bool)`

SetSelected sets Selected field to given value.


### GetProjectSelected

`func (o *AzureDevopsAvailableRepositoryOut) GetProjectSelected() bool`

GetProjectSelected returns the ProjectSelected field if non-nil, zero value otherwise.

### GetProjectSelectedOk

`func (o *AzureDevopsAvailableRepositoryOut) GetProjectSelectedOk() (*bool, bool)`

GetProjectSelectedOk returns a tuple with the ProjectSelected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectSelected

`func (o *AzureDevopsAvailableRepositoryOut) SetProjectSelected(v bool)`

SetProjectSelected sets ProjectSelected field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


