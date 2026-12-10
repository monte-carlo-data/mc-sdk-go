# JiraProjectsOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]JiraProjectOut**](JiraProjectOut.md) | The items returned, in the list&#39;s sort order. | 
**Truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Methods

### NewJiraProjectsOut

`func NewJiraProjectsOut(items []JiraProjectOut, truncated bool, ) *JiraProjectsOut`

NewJiraProjectsOut instantiates a new JiraProjectsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJiraProjectsOutWithDefaults

`func NewJiraProjectsOutWithDefaults() *JiraProjectsOut`

NewJiraProjectsOutWithDefaults instantiates a new JiraProjectsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *JiraProjectsOut) GetItems() []JiraProjectOut`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *JiraProjectsOut) GetItemsOk() (*[]JiraProjectOut, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *JiraProjectsOut) SetItems(v []JiraProjectOut)`

SetItems sets Items field to given value.


### GetTruncated

`func (o *JiraProjectsOut) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *JiraProjectsOut) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *JiraProjectsOut) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


