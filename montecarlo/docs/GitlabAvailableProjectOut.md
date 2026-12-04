# GitlabAvailableProjectOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Project** | **string** | The project as &#x60;&lt;group id&gt;/&lt;project id&gt;&#x60;, the form the settings&#39; &#x60;projects&#x60; take. | 
**GroupId** | **string** | The project&#39;s group, in the form the settings&#39; &#x60;group_ids&#x60; take. | 
**GroupPath** | **string** | The group&#39;s full path, such as &#x60;acme/analytics&#x60;. | 
**Name** | **string** | The project&#39;s name. | 
**Selected** | **bool** | Whether the project is in the settings&#39; &#x60;projects&#x60;. | 
**GroupSelected** | **bool** | Whether the project&#39;s group is in the settings&#39; &#x60;group_ids&#x60;. | 

## Methods

### NewGitlabAvailableProjectOut

`func NewGitlabAvailableProjectOut(project string, groupId string, groupPath string, name string, selected bool, groupSelected bool, ) *GitlabAvailableProjectOut`

NewGitlabAvailableProjectOut instantiates a new GitlabAvailableProjectOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitlabAvailableProjectOutWithDefaults

`func NewGitlabAvailableProjectOutWithDefaults() *GitlabAvailableProjectOut`

NewGitlabAvailableProjectOutWithDefaults instantiates a new GitlabAvailableProjectOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProject

`func (o *GitlabAvailableProjectOut) GetProject() string`

GetProject returns the Project field if non-nil, zero value otherwise.

### GetProjectOk

`func (o *GitlabAvailableProjectOut) GetProjectOk() (*string, bool)`

GetProjectOk returns a tuple with the Project field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProject

`func (o *GitlabAvailableProjectOut) SetProject(v string)`

SetProject sets Project field to given value.


### GetGroupId

`func (o *GitlabAvailableProjectOut) GetGroupId() string`

GetGroupId returns the GroupId field if non-nil, zero value otherwise.

### GetGroupIdOk

`func (o *GitlabAvailableProjectOut) GetGroupIdOk() (*string, bool)`

GetGroupIdOk returns a tuple with the GroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupId

`func (o *GitlabAvailableProjectOut) SetGroupId(v string)`

SetGroupId sets GroupId field to given value.


### GetGroupPath

`func (o *GitlabAvailableProjectOut) GetGroupPath() string`

GetGroupPath returns the GroupPath field if non-nil, zero value otherwise.

### GetGroupPathOk

`func (o *GitlabAvailableProjectOut) GetGroupPathOk() (*string, bool)`

GetGroupPathOk returns a tuple with the GroupPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupPath

`func (o *GitlabAvailableProjectOut) SetGroupPath(v string)`

SetGroupPath sets GroupPath field to given value.


### GetName

`func (o *GitlabAvailableProjectOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GitlabAvailableProjectOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GitlabAvailableProjectOut) SetName(v string)`

SetName sets Name field to given value.


### GetSelected

`func (o *GitlabAvailableProjectOut) GetSelected() bool`

GetSelected returns the Selected field if non-nil, zero value otherwise.

### GetSelectedOk

`func (o *GitlabAvailableProjectOut) GetSelectedOk() (*bool, bool)`

GetSelectedOk returns a tuple with the Selected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelected

`func (o *GitlabAvailableProjectOut) SetSelected(v bool)`

SetSelected sets Selected field to given value.


### GetGroupSelected

`func (o *GitlabAvailableProjectOut) GetGroupSelected() bool`

GetGroupSelected returns the GroupSelected field if non-nil, zero value otherwise.

### GetGroupSelectedOk

`func (o *GitlabAvailableProjectOut) GetGroupSelectedOk() (*bool, bool)`

GetGroupSelectedOk returns a tuple with the GroupSelected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupSelected

`func (o *GitlabAvailableProjectOut) SetGroupSelected(v bool)`

SetGroupSelected sets GroupSelected field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


