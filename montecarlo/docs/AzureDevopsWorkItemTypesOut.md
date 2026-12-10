# AzureDevopsWorkItemTypesOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]AzureDevopsWorkItemTypeOut**](AzureDevopsWorkItemTypeOut.md) | The items returned, in the list&#39;s sort order. | 
**Truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Methods

### NewAzureDevopsWorkItemTypesOut

`func NewAzureDevopsWorkItemTypesOut(items []AzureDevopsWorkItemTypeOut, truncated bool, ) *AzureDevopsWorkItemTypesOut`

NewAzureDevopsWorkItemTypesOut instantiates a new AzureDevopsWorkItemTypesOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsWorkItemTypesOutWithDefaults

`func NewAzureDevopsWorkItemTypesOutWithDefaults() *AzureDevopsWorkItemTypesOut`

NewAzureDevopsWorkItemTypesOutWithDefaults instantiates a new AzureDevopsWorkItemTypesOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *AzureDevopsWorkItemTypesOut) GetItems() []AzureDevopsWorkItemTypeOut`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *AzureDevopsWorkItemTypesOut) GetItemsOk() (*[]AzureDevopsWorkItemTypeOut, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *AzureDevopsWorkItemTypesOut) SetItems(v []AzureDevopsWorkItemTypeOut)`

SetItems sets Items field to given value.


### GetTruncated

`func (o *AzureDevopsWorkItemTypesOut) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *AzureDevopsWorkItemTypesOut) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *AzureDevopsWorkItemTypesOut) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


