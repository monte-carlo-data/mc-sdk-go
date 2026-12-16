# SapHanaCredentialsPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Host** | Pointer to **string** | Hostname of the database endpoint. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**Port** | Pointer to **int32** | Port the database listens on. | [optional] 
**DbName** | Pointer to **string** | Database to connect to. | [optional] 
**User** | Pointer to **string** | Database user Monte Carlo logs in as. | [optional] 
**Password** | Pointer to **NullableString** | New password of the database user. | [optional] 

## Methods

### NewSapHanaCredentialsPatch

`func NewSapHanaCredentialsPatch() *SapHanaCredentialsPatch`

NewSapHanaCredentialsPatch instantiates a new SapHanaCredentialsPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSapHanaCredentialsPatchWithDefaults

`func NewSapHanaCredentialsPatchWithDefaults() *SapHanaCredentialsPatch`

NewSapHanaCredentialsPatchWithDefaults instantiates a new SapHanaCredentialsPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHost

`func (o *SapHanaCredentialsPatch) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *SapHanaCredentialsPatch) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *SapHanaCredentialsPatch) SetHost(v string)`

SetHost sets Host field to given value.

### HasHost

`func (o *SapHanaCredentialsPatch) HasHost() bool`

HasHost returns a boolean if a field has been set.

### GetPort

`func (o *SapHanaCredentialsPatch) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *SapHanaCredentialsPatch) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *SapHanaCredentialsPatch) SetPort(v int32)`

SetPort sets Port field to given value.

### HasPort

`func (o *SapHanaCredentialsPatch) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetDbName

`func (o *SapHanaCredentialsPatch) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *SapHanaCredentialsPatch) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *SapHanaCredentialsPatch) SetDbName(v string)`

SetDbName sets DbName field to given value.

### HasDbName

`func (o *SapHanaCredentialsPatch) HasDbName() bool`

HasDbName returns a boolean if a field has been set.

### GetUser

`func (o *SapHanaCredentialsPatch) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *SapHanaCredentialsPatch) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *SapHanaCredentialsPatch) SetUser(v string)`

SetUser sets User field to given value.

### HasUser

`func (o *SapHanaCredentialsPatch) HasUser() bool`

HasUser returns a boolean if a field has been set.

### GetPassword

`func (o *SapHanaCredentialsPatch) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *SapHanaCredentialsPatch) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *SapHanaCredentialsPatch) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *SapHanaCredentialsPatch) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### SetPasswordNil

`func (o *SapHanaCredentialsPatch) SetPasswordNil(b bool)`

 SetPasswordNil sets the value for Password to be an explicit nil

### UnsetPassword
`func (o *SapHanaCredentialsPatch) UnsetPassword()`

UnsetPassword ensures that no value is present for Password, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


