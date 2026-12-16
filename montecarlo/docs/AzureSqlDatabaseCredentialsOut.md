# AzureSqlDatabaseCredentialsOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the credentials. | 
**ConnectionType** | **string** | The connection type the credentials are for, such as &#x60;snowflake&#x60;. Fixed once created. | 
**StorageType** | [**CredentialsStorageType**](CredentialsStorageType.md) | Where the secret lives. Fixed once created. | 
**CreatedTime** | **time.Time** | When the credentials were created. | 
**Host** | **string** | Hostname of the database endpoint. | 
**Port** | **int32** | Port the database listens on. | 
**DbName** | **string** | Database to connect to. | 
**User** | **NullableString** | SQL login Monte Carlo signs in as, for &#x60;sql&#x60;. Null for &#x60;managed_identity&#x60;. | 
**AuthMode** | [**AzureSqlDatabaseAuthMode**](AzureSqlDatabaseAuthMode.md) | How Monte Carlo signs in. &#x60;sql&#x60; takes &#x60;user&#x60; and &#x60;password&#x60;. &#x60;managed_identity&#x60; signs in as the Azure managed identity of the deployment&#39;s collection agent, which must run in Azure. It takes no secret, and an optional &#x60;identity_client_id&#x60;. Its &#x60;host&#x60; must end in &#x60;.database.windows.net&#x60;, &#x60;.database.usgovcloudapi.net&#x60; or &#x60;.database.chinacloudapi.cn&#x60;. | 
**IdentityClientId** | **NullableString** | Client ID of the user-assigned managed identity Monte Carlo signs in as, for &#x60;managed_identity&#x60;. Leave it out to sign in as the agent&#39;s system-assigned identity. Null when none is set. | 

## Methods

### NewAzureSqlDatabaseCredentialsOut

`func NewAzureSqlDatabaseCredentialsOut(id string, connectionType string, storageType CredentialsStorageType, createdTime time.Time, host string, port int32, dbName string, user NullableString, authMode AzureSqlDatabaseAuthMode, identityClientId NullableString, ) *AzureSqlDatabaseCredentialsOut`

NewAzureSqlDatabaseCredentialsOut instantiates a new AzureSqlDatabaseCredentialsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureSqlDatabaseCredentialsOutWithDefaults

`func NewAzureSqlDatabaseCredentialsOutWithDefaults() *AzureSqlDatabaseCredentialsOut`

NewAzureSqlDatabaseCredentialsOutWithDefaults instantiates a new AzureSqlDatabaseCredentialsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AzureSqlDatabaseCredentialsOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AzureSqlDatabaseCredentialsOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AzureSqlDatabaseCredentialsOut) SetId(v string)`

SetId sets Id field to given value.


### GetConnectionType

`func (o *AzureSqlDatabaseCredentialsOut) GetConnectionType() string`

GetConnectionType returns the ConnectionType field if non-nil, zero value otherwise.

### GetConnectionTypeOk

`func (o *AzureSqlDatabaseCredentialsOut) GetConnectionTypeOk() (*string, bool)`

GetConnectionTypeOk returns a tuple with the ConnectionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionType

`func (o *AzureSqlDatabaseCredentialsOut) SetConnectionType(v string)`

SetConnectionType sets ConnectionType field to given value.


### GetStorageType

`func (o *AzureSqlDatabaseCredentialsOut) GetStorageType() CredentialsStorageType`

GetStorageType returns the StorageType field if non-nil, zero value otherwise.

### GetStorageTypeOk

`func (o *AzureSqlDatabaseCredentialsOut) GetStorageTypeOk() (*CredentialsStorageType, bool)`

GetStorageTypeOk returns a tuple with the StorageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageType

`func (o *AzureSqlDatabaseCredentialsOut) SetStorageType(v CredentialsStorageType)`

SetStorageType sets StorageType field to given value.


### GetCreatedTime

`func (o *AzureSqlDatabaseCredentialsOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *AzureSqlDatabaseCredentialsOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *AzureSqlDatabaseCredentialsOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetHost

`func (o *AzureSqlDatabaseCredentialsOut) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *AzureSqlDatabaseCredentialsOut) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *AzureSqlDatabaseCredentialsOut) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *AzureSqlDatabaseCredentialsOut) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *AzureSqlDatabaseCredentialsOut) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *AzureSqlDatabaseCredentialsOut) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *AzureSqlDatabaseCredentialsOut) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *AzureSqlDatabaseCredentialsOut) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *AzureSqlDatabaseCredentialsOut) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetUser

`func (o *AzureSqlDatabaseCredentialsOut) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *AzureSqlDatabaseCredentialsOut) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *AzureSqlDatabaseCredentialsOut) SetUser(v string)`

SetUser sets User field to given value.


### SetUserNil

`func (o *AzureSqlDatabaseCredentialsOut) SetUserNil(b bool)`

 SetUserNil sets the value for User to be an explicit nil

### UnsetUser
`func (o *AzureSqlDatabaseCredentialsOut) UnsetUser()`

UnsetUser ensures that no value is present for User, not even an explicit nil
### GetAuthMode

`func (o *AzureSqlDatabaseCredentialsOut) GetAuthMode() AzureSqlDatabaseAuthMode`

GetAuthMode returns the AuthMode field if non-nil, zero value otherwise.

### GetAuthModeOk

`func (o *AzureSqlDatabaseCredentialsOut) GetAuthModeOk() (*AzureSqlDatabaseAuthMode, bool)`

GetAuthModeOk returns a tuple with the AuthMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthMode

`func (o *AzureSqlDatabaseCredentialsOut) SetAuthMode(v AzureSqlDatabaseAuthMode)`

SetAuthMode sets AuthMode field to given value.


### GetIdentityClientId

`func (o *AzureSqlDatabaseCredentialsOut) GetIdentityClientId() string`

GetIdentityClientId returns the IdentityClientId field if non-nil, zero value otherwise.

### GetIdentityClientIdOk

`func (o *AzureSqlDatabaseCredentialsOut) GetIdentityClientIdOk() (*string, bool)`

GetIdentityClientIdOk returns a tuple with the IdentityClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityClientId

`func (o *AzureSqlDatabaseCredentialsOut) SetIdentityClientId(v string)`

SetIdentityClientId sets IdentityClientId field to given value.


### SetIdentityClientIdNil

`func (o *AzureSqlDatabaseCredentialsOut) SetIdentityClientIdNil(b bool)`

 SetIdentityClientIdNil sets the value for IdentityClientId to be an explicit nil

### UnsetIdentityClientId
`func (o *AzureSqlDatabaseCredentialsOut) UnsetIdentityClientId()`

UnsetIdentityClientId ensures that no value is present for IdentityClientId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


