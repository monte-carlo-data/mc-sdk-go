# JiraProjectOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The project&#39;s id. Set it as the &#x60;project&#x60; id in &#x60;default_ticket_fields&#x60;, and pass it to &#x60;list_jira_notification_integration_issue_types&#x60;. | 
**Key** | **string** | The project&#39;s key, such as &#x60;PAY&#x60;. | 
**Name** | **string** | The project&#39;s name. | 

## Methods

### NewJiraProjectOut

`func NewJiraProjectOut(id string, key string, name string, ) *JiraProjectOut`

NewJiraProjectOut instantiates a new JiraProjectOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJiraProjectOutWithDefaults

`func NewJiraProjectOutWithDefaults() *JiraProjectOut`

NewJiraProjectOutWithDefaults instantiates a new JiraProjectOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *JiraProjectOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *JiraProjectOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *JiraProjectOut) SetId(v string)`

SetId sets Id field to given value.


### GetKey

`func (o *JiraProjectOut) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *JiraProjectOut) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *JiraProjectOut) SetKey(v string)`

SetKey sets Key field to given value.


### GetName

`func (o *JiraProjectOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *JiraProjectOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *JiraProjectOut) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


