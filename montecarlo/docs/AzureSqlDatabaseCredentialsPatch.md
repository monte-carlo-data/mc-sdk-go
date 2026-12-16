# AzureSqlDatabaseCredentialsPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Host** | Pointer to **NullableString** | Hostname of the database endpoint. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**Port** | Pointer to **NullableInt32** | Port the database listens on. | [optional] 
**DbName** | Pointer to **NullableString** | Database to connect to. | [optional] 
**User** | Pointer to **NullableString** | SQL login Monte Carlo signs in as, for &#x60;sql&#x60;. | [optional] 
**Password** | Pointer to **NullableString** | New password of the database user. | [optional] 
**AuthMode** | Pointer to [**NullableAzureSqlDatabaseAuthMode**](AzureSqlDatabaseAuthMode.md) | How Monte Carlo signs in. &#x60;sql&#x60; takes &#x60;user&#x60; and &#x60;password&#x60;. &#x60;managed_identity&#x60; signs in as the Azure managed identity of the deployment&#39;s collection agent, which must run in Azure. It takes no secret, and an optional &#x60;identity_client_id&#x60;. Its &#x60;host&#x60; must end in &#x60;.database.windows.net&#x60;, &#x60;.database.usgovcloudapi.net&#x60; or &#x60;.database.chinacloudapi.cn&#x60;. | [optional] 
**IdentityClientId** | Pointer to **NullableString** | Client ID of the user-assigned managed identity Monte Carlo signs in as, for &#x60;managed_identity&#x60;. Leave it out to sign in as the agent&#39;s system-assigned identity. | [optional] 

## Methods

### NewAzureSqlDatabaseCredentialsPatch

`func NewAzureSqlDatabaseCredentialsPatch() *AzureSqlDatabaseCredentialsPatch`

NewAzureSqlDatabaseCredentialsPatch instantiates a new AzureSqlDatabaseCredentialsPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureSqlDatabaseCredentialsPatchWithDefaults

`func NewAzureSqlDatabaseCredentialsPatchWithDefaults() *AzureSqlDatabaseCredentialsPatch`

NewAzureSqlDatabaseCredentialsPatchWithDefaults instantiates a new AzureSqlDatabaseCredentialsPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHost

`func (o *AzureSqlDatabaseCredentialsPatch) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *AzureSqlDatabaseCredentialsPatch) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *AzureSqlDatabaseCredentialsPatch) SetHost(v string)`

SetHost sets Host field to given value.

### HasHost

`func (o *AzureSqlDatabaseCredentialsPatch) HasHost() bool`

HasHost returns a boolean if a field has been set.

### SetHostNil

`func (o *AzureSqlDatabaseCredentialsPatch) SetHostNil(b bool)`

 SetHostNil sets the value for Host to be an explicit nil

### UnsetHost
`func (o *AzureSqlDatabaseCredentialsPatch) UnsetHost()`

UnsetHost ensures that no value is present for Host, not even an explicit nil
### GetPort

`func (o *AzureSqlDatabaseCredentialsPatch) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *AzureSqlDatabaseCredentialsPatch) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *AzureSqlDatabaseCredentialsPatch) SetPort(v int32)`

SetPort sets Port field to given value.

### HasPort

`func (o *AzureSqlDatabaseCredentialsPatch) HasPort() bool`

HasPort returns a boolean if a field has been set.

### SetPortNil

`func (o *AzureSqlDatabaseCredentialsPatch) SetPortNil(b bool)`

 SetPortNil sets the value for Port to be an explicit nil

### UnsetPort
`func (o *AzureSqlDatabaseCredentialsPatch) UnsetPort()`

UnsetPort ensures that no value is present for Port, not even an explicit nil
### GetDbName

`func (o *AzureSqlDatabaseCredentialsPatch) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *AzureSqlDatabaseCredentialsPatch) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *AzureSqlDatabaseCredentialsPatch) SetDbName(v string)`

SetDbName sets DbName field to given value.

### HasDbName

`func (o *AzureSqlDatabaseCredentialsPatch) HasDbName() bool`

HasDbName returns a boolean if a field has been set.

### SetDbNameNil

`func (o *AzureSqlDatabaseCredentialsPatch) SetDbNameNil(b bool)`

 SetDbNameNil sets the value for DbName to be an explicit nil

### UnsetDbName
`func (o *AzureSqlDatabaseCredentialsPatch) UnsetDbName()`

UnsetDbName ensures that no value is present for DbName, not even an explicit nil
### GetUser

`func (o *AzureSqlDatabaseCredentialsPatch) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *AzureSqlDatabaseCredentialsPatch) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *AzureSqlDatabaseCredentialsPatch) SetUser(v string)`

SetUser sets User field to given value.

### HasUser

`func (o *AzureSqlDatabaseCredentialsPatch) HasUser() bool`

HasUser returns a boolean if a field has been set.

### SetUserNil

`func (o *AzureSqlDatabaseCredentialsPatch) SetUserNil(b bool)`

 SetUserNil sets the value for User to be an explicit nil

### UnsetUser
`func (o *AzureSqlDatabaseCredentialsPatch) UnsetUser()`

UnsetUser ensures that no value is present for User, not even an explicit nil
### GetPassword

`func (o *AzureSqlDatabaseCredentialsPatch) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *AzureSqlDatabaseCredentialsPatch) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *AzureSqlDatabaseCredentialsPatch) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *AzureSqlDatabaseCredentialsPatch) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### SetPasswordNil

`func (o *AzureSqlDatabaseCredentialsPatch) SetPasswordNil(b bool)`

 SetPasswordNil sets the value for Password to be an explicit nil

### UnsetPassword
`func (o *AzureSqlDatabaseCredentialsPatch) UnsetPassword()`

UnsetPassword ensures that no value is present for Password, not even an explicit nil
### GetAuthMode

`func (o *AzureSqlDatabaseCredentialsPatch) GetAuthMode() AzureSqlDatabaseAuthMode`

GetAuthMode returns the AuthMode field if non-nil, zero value otherwise.

### GetAuthModeOk

`func (o *AzureSqlDatabaseCredentialsPatch) GetAuthModeOk() (*AzureSqlDatabaseAuthMode, bool)`

GetAuthModeOk returns a tuple with the AuthMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthMode

`func (o *AzureSqlDatabaseCredentialsPatch) SetAuthMode(v AzureSqlDatabaseAuthMode)`

SetAuthMode sets AuthMode field to given value.

### HasAuthMode

`func (o *AzureSqlDatabaseCredentialsPatch) HasAuthMode() bool`

HasAuthMode returns a boolean if a field has been set.

### SetAuthModeNil

`func (o *AzureSqlDatabaseCredentialsPatch) SetAuthModeNil(b bool)`

 SetAuthModeNil sets the value for AuthMode to be an explicit nil

### UnsetAuthMode
`func (o *AzureSqlDatabaseCredentialsPatch) UnsetAuthMode()`

UnsetAuthMode ensures that no value is present for AuthMode, not even an explicit nil
### GetIdentityClientId

`func (o *AzureSqlDatabaseCredentialsPatch) GetIdentityClientId() string`

GetIdentityClientId returns the IdentityClientId field if non-nil, zero value otherwise.

### GetIdentityClientIdOk

`func (o *AzureSqlDatabaseCredentialsPatch) GetIdentityClientIdOk() (*string, bool)`

GetIdentityClientIdOk returns a tuple with the IdentityClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityClientId

`func (o *AzureSqlDatabaseCredentialsPatch) SetIdentityClientId(v string)`

SetIdentityClientId sets IdentityClientId field to given value.

### HasIdentityClientId

`func (o *AzureSqlDatabaseCredentialsPatch) HasIdentityClientId() bool`

HasIdentityClientId returns a boolean if a field has been set.

### SetIdentityClientIdNil

`func (o *AzureSqlDatabaseCredentialsPatch) SetIdentityClientIdNil(b bool)`

 SetIdentityClientIdNil sets the value for IdentityClientId to be an explicit nil

### UnsetIdentityClientId
`func (o *AzureSqlDatabaseCredentialsPatch) UnsetIdentityClientId()`

UnsetIdentityClientId ensures that no value is present for IdentityClientId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


