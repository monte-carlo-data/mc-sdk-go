# GitlabAvailableProjectsOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]GitlabAvailableProjectOut**](GitlabAvailableProjectOut.md) | The items returned, in the list&#39;s sort order. | 
**Truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Methods

### NewGitlabAvailableProjectsOut

`func NewGitlabAvailableProjectsOut(items []GitlabAvailableProjectOut, truncated bool, ) *GitlabAvailableProjectsOut`

NewGitlabAvailableProjectsOut instantiates a new GitlabAvailableProjectsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitlabAvailableProjectsOutWithDefaults

`func NewGitlabAvailableProjectsOutWithDefaults() *GitlabAvailableProjectsOut`

NewGitlabAvailableProjectsOutWithDefaults instantiates a new GitlabAvailableProjectsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *GitlabAvailableProjectsOut) GetItems() []GitlabAvailableProjectOut`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *GitlabAvailableProjectsOut) GetItemsOk() (*[]GitlabAvailableProjectOut, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *GitlabAvailableProjectsOut) SetItems(v []GitlabAvailableProjectOut)`

SetItems sets Items field to given value.


### GetTruncated

`func (o *GitlabAvailableProjectsOut) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *GitlabAvailableProjectsOut) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *GitlabAvailableProjectsOut) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


