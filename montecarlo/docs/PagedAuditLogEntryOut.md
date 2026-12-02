# PagedAuditLogEntryOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]AuditLogEntryOut**](AuditLogEntryOut.md) | The items on this page, in the list&#39;s sort order. | 
**NextCursor** | **NullableString** | Pass this as &#x60;cursor&#x60; to fetch the next page. Null when this is the last page. | 
**HasMore** | **bool** | Whether there are more items after this page. | 
**Count** | **NullableInt32** | Total number of items across every page, counted when this page was read. Only returned when the request set &#x60;with_count&#x3D;true&#x60;; null otherwise, when counting took too long, or when &#x60;count_at_least&#x60; is set. Items added between pages can make it differ from what paging returns. | 
**CountAtLeast** | **NullableInt32** | Set instead of &#x60;count&#x60; when at least this many items match, so counting stopped. Null otherwise. | 

## Methods

### NewPagedAuditLogEntryOut

`func NewPagedAuditLogEntryOut(items []AuditLogEntryOut, nextCursor NullableString, hasMore bool, count NullableInt32, countAtLeast NullableInt32, ) *PagedAuditLogEntryOut`

NewPagedAuditLogEntryOut instantiates a new PagedAuditLogEntryOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPagedAuditLogEntryOutWithDefaults

`func NewPagedAuditLogEntryOutWithDefaults() *PagedAuditLogEntryOut`

NewPagedAuditLogEntryOutWithDefaults instantiates a new PagedAuditLogEntryOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *PagedAuditLogEntryOut) GetItems() []AuditLogEntryOut`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *PagedAuditLogEntryOut) GetItemsOk() (*[]AuditLogEntryOut, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *PagedAuditLogEntryOut) SetItems(v []AuditLogEntryOut)`

SetItems sets Items field to given value.


### GetNextCursor

`func (o *PagedAuditLogEntryOut) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *PagedAuditLogEntryOut) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *PagedAuditLogEntryOut) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *PagedAuditLogEntryOut) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *PagedAuditLogEntryOut) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil
### GetHasMore

`func (o *PagedAuditLogEntryOut) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *PagedAuditLogEntryOut) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *PagedAuditLogEntryOut) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.


### GetCount

`func (o *PagedAuditLogEntryOut) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *PagedAuditLogEntryOut) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *PagedAuditLogEntryOut) SetCount(v int32)`

SetCount sets Count field to given value.


### SetCountNil

`func (o *PagedAuditLogEntryOut) SetCountNil(b bool)`

 SetCountNil sets the value for Count to be an explicit nil

### UnsetCount
`func (o *PagedAuditLogEntryOut) UnsetCount()`

UnsetCount ensures that no value is present for Count, not even an explicit nil
### GetCountAtLeast

`func (o *PagedAuditLogEntryOut) GetCountAtLeast() int32`

GetCountAtLeast returns the CountAtLeast field if non-nil, zero value otherwise.

### GetCountAtLeastOk

`func (o *PagedAuditLogEntryOut) GetCountAtLeastOk() (*int32, bool)`

GetCountAtLeastOk returns a tuple with the CountAtLeast field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountAtLeast

`func (o *PagedAuditLogEntryOut) SetCountAtLeast(v int32)`

SetCountAtLeast sets CountAtLeast field to given value.


### SetCountAtLeastNil

`func (o *PagedAuditLogEntryOut) SetCountAtLeastNil(b bool)`

 SetCountAtLeastNil sets the value for CountAtLeast to be an explicit nil

### UnsetCountAtLeast
`func (o *PagedAuditLogEntryOut) UnsetCountAtLeast()`

UnsetCountAtLeast ensures that no value is present for CountAtLeast, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


