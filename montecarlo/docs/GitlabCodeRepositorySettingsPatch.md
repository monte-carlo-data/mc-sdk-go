# GitlabCodeRepositorySettingsPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ShowImpactAnalysis** | Pointer to **NullableBool** | Whether Monte Carlo comments on pull requests with the tables and reports they affect. Left out, it is kept. Null turns it on. | [optional] 
**GroupIds** | Pointer to **[]string** | GitLab groups whose every project is selected, by group id, such as &#x60;4821&#x60;. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. | [optional] 
**Projects** | Pointer to **[]string** | GitLab projects selected one by one, as &#x60;&lt;group id&gt;/&lt;project id&gt;&#x60;, such as &#x60;4821/77103&#x60;. A group is in &#x60;group_ids&#x60; or has projects here, not both. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. | [optional] 

## Methods

### NewGitlabCodeRepositorySettingsPatch

`func NewGitlabCodeRepositorySettingsPatch() *GitlabCodeRepositorySettingsPatch`

NewGitlabCodeRepositorySettingsPatch instantiates a new GitlabCodeRepositorySettingsPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitlabCodeRepositorySettingsPatchWithDefaults

`func NewGitlabCodeRepositorySettingsPatchWithDefaults() *GitlabCodeRepositorySettingsPatch`

NewGitlabCodeRepositorySettingsPatchWithDefaults instantiates a new GitlabCodeRepositorySettingsPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetShowImpactAnalysis

`func (o *GitlabCodeRepositorySettingsPatch) GetShowImpactAnalysis() bool`

GetShowImpactAnalysis returns the ShowImpactAnalysis field if non-nil, zero value otherwise.

### GetShowImpactAnalysisOk

`func (o *GitlabCodeRepositorySettingsPatch) GetShowImpactAnalysisOk() (*bool, bool)`

GetShowImpactAnalysisOk returns a tuple with the ShowImpactAnalysis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShowImpactAnalysis

`func (o *GitlabCodeRepositorySettingsPatch) SetShowImpactAnalysis(v bool)`

SetShowImpactAnalysis sets ShowImpactAnalysis field to given value.

### HasShowImpactAnalysis

`func (o *GitlabCodeRepositorySettingsPatch) HasShowImpactAnalysis() bool`

HasShowImpactAnalysis returns a boolean if a field has been set.

### SetShowImpactAnalysisNil

`func (o *GitlabCodeRepositorySettingsPatch) SetShowImpactAnalysisNil(b bool)`

 SetShowImpactAnalysisNil sets the value for ShowImpactAnalysis to be an explicit nil

### UnsetShowImpactAnalysis
`func (o *GitlabCodeRepositorySettingsPatch) UnsetShowImpactAnalysis()`

UnsetShowImpactAnalysis ensures that no value is present for ShowImpactAnalysis, not even an explicit nil
### GetGroupIds

`func (o *GitlabCodeRepositorySettingsPatch) GetGroupIds() []string`

GetGroupIds returns the GroupIds field if non-nil, zero value otherwise.

### GetGroupIdsOk

`func (o *GitlabCodeRepositorySettingsPatch) GetGroupIdsOk() (*[]string, bool)`

GetGroupIdsOk returns a tuple with the GroupIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupIds

`func (o *GitlabCodeRepositorySettingsPatch) SetGroupIds(v []string)`

SetGroupIds sets GroupIds field to given value.

### HasGroupIds

`func (o *GitlabCodeRepositorySettingsPatch) HasGroupIds() bool`

HasGroupIds returns a boolean if a field has been set.

### SetGroupIdsNil

`func (o *GitlabCodeRepositorySettingsPatch) SetGroupIdsNil(b bool)`

 SetGroupIdsNil sets the value for GroupIds to be an explicit nil

### UnsetGroupIds
`func (o *GitlabCodeRepositorySettingsPatch) UnsetGroupIds()`

UnsetGroupIds ensures that no value is present for GroupIds, not even an explicit nil
### GetProjects

`func (o *GitlabCodeRepositorySettingsPatch) GetProjects() []string`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *GitlabCodeRepositorySettingsPatch) GetProjectsOk() (*[]string, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *GitlabCodeRepositorySettingsPatch) SetProjects(v []string)`

SetProjects sets Projects field to given value.

### HasProjects

`func (o *GitlabCodeRepositorySettingsPatch) HasProjects() bool`

HasProjects returns a boolean if a field has been set.

### SetProjectsNil

`func (o *GitlabCodeRepositorySettingsPatch) SetProjectsNil(b bool)`

 SetProjectsNil sets the value for Projects to be an explicit nil

### UnsetProjects
`func (o *GitlabCodeRepositorySettingsPatch) UnsetProjects()`

UnsetProjects ensures that no value is present for Projects, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


