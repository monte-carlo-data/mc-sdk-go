# SlackChannelOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The channel&#39;s id in Slack, such as &#x60;C0123ABCD&#x60;. | 
**Name** | **string** | The channel&#39;s name, without the &#x60;#&#x60;. | 

## Methods

### NewSlackChannelOut

`func NewSlackChannelOut(id string, name string, ) *SlackChannelOut`

NewSlackChannelOut instantiates a new SlackChannelOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSlackChannelOutWithDefaults

`func NewSlackChannelOutWithDefaults() *SlackChannelOut`

NewSlackChannelOutWithDefaults instantiates a new SlackChannelOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SlackChannelOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SlackChannelOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SlackChannelOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *SlackChannelOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SlackChannelOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SlackChannelOut) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


