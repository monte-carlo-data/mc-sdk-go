# AzureSqlDatabaseCredentialsValidateIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeploymentId** | **string** | Deployment that runs the validations. It has to be one &#x60;GET /deployments&#x60; lists, and it has to be able to reach the system the credentials are for. | 
**Host** | **string** | Hostname of the database endpoint. | 
**Port** | **int32** | Port the database listens on. | 
**User** | Pointer to **NullableString** | SQL login Monte Carlo signs in as, for &#x60;sql&#x60;. | [optional] 
**Password** | Pointer to **NullableString** | Password of &#x60;user&#x60;, for &#x60;sql&#x60;. Used for this check and not kept. | [optional] 
**DbName** | **string** | Database to connect to. | 
**AuthMode** | Pointer to [**AzureSqlDatabaseAuthMode**](AzureSqlDatabaseAuthMode.md) | How Monte Carlo signs in. &#x60;sql&#x60; takes &#x60;user&#x60; and &#x60;password&#x60;. &#x60;managed_identity&#x60; signs in as the Azure managed identity of the deployment&#39;s collection agent, which must run in Azure. It takes no secret, and an optional &#x60;identity_client_id&#x60;. Its &#x60;host&#x60; must end in &#x60;.database.windows.net&#x60;, &#x60;.database.usgovcloudapi.net&#x60; or &#x60;.database.chinacloudapi.cn&#x60;. | [optional] [default to AZURESQLDATABASEAUTHMODE_SQL]
**IdentityClientId** | Pointer to **NullableString** | Client ID of the user-assigned managed identity Monte Carlo signs in as, for &#x60;managed_identity&#x60;. Leave it out to sign in as the agent&#39;s system-assigned identity. | [optional] 

## Methods

### NewAzureSqlDatabaseCredentialsValidateIn

`func NewAzureSqlDatabaseCredentialsValidateIn(deploymentId string, host string, port int32, dbName string, ) *AzureSqlDatabaseCredentialsValidateIn`

NewAzureSqlDatabaseCredentialsValidateIn instantiates a new AzureSqlDatabaseCredentialsValidateIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureSqlDatabaseCredentialsValidateInWithDefaults

`func NewAzureSqlDatabaseCredentialsValidateInWithDefaults() *AzureSqlDatabaseCredentialsValidateIn`

NewAzureSqlDatabaseCredentialsValidateInWithDefaults instantiates a new AzureSqlDatabaseCredentialsValidateIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeploymentId

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetDeploymentId() string`

GetDeploymentId returns the DeploymentId field if non-nil, zero value otherwise.

### GetDeploymentIdOk

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetDeploymentIdOk() (*string, bool)`

GetDeploymentIdOk returns a tuple with the DeploymentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentId

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetDeploymentId(v string)`

SetDeploymentId sets DeploymentId field to given value.


### GetHost

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetPort(v int32)`

SetPort sets Port field to given value.


### GetUser

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetUser(v string)`

SetUser sets User field to given value.

### HasUser

`func (o *AzureSqlDatabaseCredentialsValidateIn) HasUser() bool`

HasUser returns a boolean if a field has been set.

### SetUserNil

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetUserNil(b bool)`

 SetUserNil sets the value for User to be an explicit nil

### UnsetUser
`func (o *AzureSqlDatabaseCredentialsValidateIn) UnsetUser()`

UnsetUser ensures that no value is present for User, not even an explicit nil
### GetPassword

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *AzureSqlDatabaseCredentialsValidateIn) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### SetPasswordNil

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetPasswordNil(b bool)`

 SetPasswordNil sets the value for Password to be an explicit nil

### UnsetPassword
`func (o *AzureSqlDatabaseCredentialsValidateIn) UnsetPassword()`

UnsetPassword ensures that no value is present for Password, not even an explicit nil
### GetDbName

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetAuthMode

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetAuthMode() AzureSqlDatabaseAuthMode`

GetAuthMode returns the AuthMode field if non-nil, zero value otherwise.

### GetAuthModeOk

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetAuthModeOk() (*AzureSqlDatabaseAuthMode, bool)`

GetAuthModeOk returns a tuple with the AuthMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthMode

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetAuthMode(v AzureSqlDatabaseAuthMode)`

SetAuthMode sets AuthMode field to given value.

### HasAuthMode

`func (o *AzureSqlDatabaseCredentialsValidateIn) HasAuthMode() bool`

HasAuthMode returns a boolean if a field has been set.

### GetIdentityClientId

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetIdentityClientId() string`

GetIdentityClientId returns the IdentityClientId field if non-nil, zero value otherwise.

### GetIdentityClientIdOk

`func (o *AzureSqlDatabaseCredentialsValidateIn) GetIdentityClientIdOk() (*string, bool)`

GetIdentityClientIdOk returns a tuple with the IdentityClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityClientId

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetIdentityClientId(v string)`

SetIdentityClientId sets IdentityClientId field to given value.

### HasIdentityClientId

`func (o *AzureSqlDatabaseCredentialsValidateIn) HasIdentityClientId() bool`

HasIdentityClientId returns a boolean if a field has been set.

### SetIdentityClientIdNil

`func (o *AzureSqlDatabaseCredentialsValidateIn) SetIdentityClientIdNil(b bool)`

 SetIdentityClientIdNil sets the value for IdentityClientId to be an explicit nil

### UnsetIdentityClientId
`func (o *AzureSqlDatabaseCredentialsValidateIn) UnsetIdentityClientId()`

UnsetIdentityClientId ensures that no value is present for IdentityClientId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


