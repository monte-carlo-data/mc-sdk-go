# NotificationIntegrationValidationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** | True when the tool accepted the credentials, or, for a tool that can&#39;t check them without an alert, when their format is right. | 
**Code** | [**CredentialsCheckCode**](CredentialsCheckCode.md) | What the check found. Branch on this value, not on &#x60;message&#x60;. | 
**Message** | **string** | What the check found, for a person to read. Its wording can change. The tool&#39;s own reply is not shown. | 

## Methods

### NewNotificationIntegrationValidationOut

`func NewNotificationIntegrationValidationOut(ok bool, code CredentialsCheckCode, message string, ) *NotificationIntegrationValidationOut`

NewNotificationIntegrationValidationOut instantiates a new NotificationIntegrationValidationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationIntegrationValidationOutWithDefaults

`func NewNotificationIntegrationValidationOutWithDefaults() *NotificationIntegrationValidationOut`

NewNotificationIntegrationValidationOutWithDefaults instantiates a new NotificationIntegrationValidationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *NotificationIntegrationValidationOut) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *NotificationIntegrationValidationOut) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *NotificationIntegrationValidationOut) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetCode

`func (o *NotificationIntegrationValidationOut) GetCode() CredentialsCheckCode`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *NotificationIntegrationValidationOut) GetCodeOk() (*CredentialsCheckCode, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *NotificationIntegrationValidationOut) SetCode(v CredentialsCheckCode)`

SetCode sets Code field to given value.


### GetMessage

`func (o *NotificationIntegrationValidationOut) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *NotificationIntegrationValidationOut) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *NotificationIntegrationValidationOut) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


