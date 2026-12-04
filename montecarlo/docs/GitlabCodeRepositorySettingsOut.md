# GitlabCodeRepositorySettingsOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ShowImpactAnalysis** | **bool** | Whether Monte Carlo comments on pull requests with the tables and reports they affect. | 
**GroupIds** | **[]string** | GitLab groups whose every project is selected, by group id, such as &#x60;4821&#x60;. Sorted. | 
**Projects** | **[]string** | GitLab projects selected one by one, as &#x60;&lt;group id&gt;/&lt;project id&gt;&#x60;, such as &#x60;4821/77103&#x60;. A group is in &#x60;group_ids&#x60; or has projects here, not both. Sorted. | 

## Methods

### NewGitlabCodeRepositorySettingsOut

`func NewGitlabCodeRepositorySettingsOut(showImpactAnalysis bool, groupIds []string, projects []string, ) *GitlabCodeRepositorySettingsOut`

NewGitlabCodeRepositorySettingsOut instantiates a new GitlabCodeRepositorySettingsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitlabCodeRepositorySettingsOutWithDefaults

`func NewGitlabCodeRepositorySettingsOutWithDefaults() *GitlabCodeRepositorySettingsOut`

NewGitlabCodeRepositorySettingsOutWithDefaults instantiates a new GitlabCodeRepositorySettingsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetShowImpactAnalysis

`func (o *GitlabCodeRepositorySettingsOut) GetShowImpactAnalysis() bool`

GetShowImpactAnalysis returns the ShowImpactAnalysis field if non-nil, zero value otherwise.

### GetShowImpactAnalysisOk

`func (o *GitlabCodeRepositorySettingsOut) GetShowImpactAnalysisOk() (*bool, bool)`

GetShowImpactAnalysisOk returns a tuple with the ShowImpactAnalysis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShowImpactAnalysis

`func (o *GitlabCodeRepositorySettingsOut) SetShowImpactAnalysis(v bool)`

SetShowImpactAnalysis sets ShowImpactAnalysis field to given value.


### GetGroupIds

`func (o *GitlabCodeRepositorySettingsOut) GetGroupIds() []string`

GetGroupIds returns the GroupIds field if non-nil, zero value otherwise.

### GetGroupIdsOk

`func (o *GitlabCodeRepositorySettingsOut) GetGroupIdsOk() (*[]string, bool)`

GetGroupIdsOk returns a tuple with the GroupIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupIds

`func (o *GitlabCodeRepositorySettingsOut) SetGroupIds(v []string)`

SetGroupIds sets GroupIds field to given value.


### GetProjects

`func (o *GitlabCodeRepositorySettingsOut) GetProjects() []string`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *GitlabCodeRepositorySettingsOut) GetProjectsOk() (*[]string, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *GitlabCodeRepositorySettingsOut) SetProjects(v []string)`

SetProjects sets Projects field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


