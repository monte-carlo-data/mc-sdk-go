# PostgresCredentialsOut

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
**User** | **string** | Database user Monte Carlo logs in as. | 
**SslCaData** | **NullableString** | PEM text of the CA certificate the server&#39;s certificate is checked against. Null when none is set. | 
**SslDisabled** | **NullableBool** | Connect without TLS. Null when unset. | 
**SslVerifyCert** | **NullableBool** | Check the server&#39;s certificate against the CA. Null when unset. | 
**SslVerifyIdentity** | **NullableBool** | Check the certificate and that it names the host. Null when unset. | 
**SslSkipCertVerification** | **NullableBool** | Encrypt the connection without checking the server&#39;s certificate. Null when unset. | 
**RdsProxy** | **NullableBool** | Whether &#x60;host&#x60; is an Amazon RDS Proxy endpoint. Null when unset. | 
**AuthMode** | [**PostgresAuthMode**](PostgresAuthMode.md) | How Monte Carlo signs in. &#x60;password&#x60; takes &#x60;password&#x60;. &#x60;managed_identity&#x60; is for Azure Database for PostgreSQL: it signs in as the Azure managed identity of the deployment&#39;s collection agent, which must run in Azure. It takes no secret, and an optional &#x60;identity_client_id&#x60;. &#x60;user&#x60; is then the PostgreSQL role the identity signs in as. Its &#x60;host&#x60; must end in &#x60;.postgres.database.azure.com&#x60;, &#x60;.postgres.database.usgovcloudapi.net&#x60;, &#x60;.postgres.database.chinacloudapi.cn&#x60;, and it cannot be combined with &#x60;rds_proxy&#x60; or &#x60;ssl_disabled&#x60;. | 
**IdentityClientId** | **NullableString** | Client ID of the user-assigned managed identity Monte Carlo signs in as, for &#x60;managed_identity&#x60;. Leave it out to sign in as the agent&#39;s system-assigned identity. Null when none is set. | 

## Methods

### NewPostgresCredentialsOut

`func NewPostgresCredentialsOut(id string, connectionType string, storageType CredentialsStorageType, createdTime time.Time, host string, port int32, dbName string, user string, sslCaData NullableString, sslDisabled NullableBool, sslVerifyCert NullableBool, sslVerifyIdentity NullableBool, sslSkipCertVerification NullableBool, rdsProxy NullableBool, authMode PostgresAuthMode, identityClientId NullableString, ) *PostgresCredentialsOut`

NewPostgresCredentialsOut instantiates a new PostgresCredentialsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPostgresCredentialsOutWithDefaults

`func NewPostgresCredentialsOutWithDefaults() *PostgresCredentialsOut`

NewPostgresCredentialsOutWithDefaults instantiates a new PostgresCredentialsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *PostgresCredentialsOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PostgresCredentialsOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PostgresCredentialsOut) SetId(v string)`

SetId sets Id field to given value.


### GetConnectionType

`func (o *PostgresCredentialsOut) GetConnectionType() string`

GetConnectionType returns the ConnectionType field if non-nil, zero value otherwise.

### GetConnectionTypeOk

`func (o *PostgresCredentialsOut) GetConnectionTypeOk() (*string, bool)`

GetConnectionTypeOk returns a tuple with the ConnectionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionType

`func (o *PostgresCredentialsOut) SetConnectionType(v string)`

SetConnectionType sets ConnectionType field to given value.


### GetStorageType

`func (o *PostgresCredentialsOut) GetStorageType() CredentialsStorageType`

GetStorageType returns the StorageType field if non-nil, zero value otherwise.

### GetStorageTypeOk

`func (o *PostgresCredentialsOut) GetStorageTypeOk() (*CredentialsStorageType, bool)`

GetStorageTypeOk returns a tuple with the StorageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageType

`func (o *PostgresCredentialsOut) SetStorageType(v CredentialsStorageType)`

SetStorageType sets StorageType field to given value.


### GetCreatedTime

`func (o *PostgresCredentialsOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *PostgresCredentialsOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *PostgresCredentialsOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetHost

`func (o *PostgresCredentialsOut) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *PostgresCredentialsOut) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *PostgresCredentialsOut) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *PostgresCredentialsOut) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *PostgresCredentialsOut) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *PostgresCredentialsOut) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *PostgresCredentialsOut) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *PostgresCredentialsOut) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *PostgresCredentialsOut) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetUser

`func (o *PostgresCredentialsOut) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *PostgresCredentialsOut) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *PostgresCredentialsOut) SetUser(v string)`

SetUser sets User field to given value.


### GetSslCaData

`func (o *PostgresCredentialsOut) GetSslCaData() string`

GetSslCaData returns the SslCaData field if non-nil, zero value otherwise.

### GetSslCaDataOk

`func (o *PostgresCredentialsOut) GetSslCaDataOk() (*string, bool)`

GetSslCaDataOk returns a tuple with the SslCaData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslCaData

`func (o *PostgresCredentialsOut) SetSslCaData(v string)`

SetSslCaData sets SslCaData field to given value.


### SetSslCaDataNil

`func (o *PostgresCredentialsOut) SetSslCaDataNil(b bool)`

 SetSslCaDataNil sets the value for SslCaData to be an explicit nil

### UnsetSslCaData
`func (o *PostgresCredentialsOut) UnsetSslCaData()`

UnsetSslCaData ensures that no value is present for SslCaData, not even an explicit nil
### GetSslDisabled

`func (o *PostgresCredentialsOut) GetSslDisabled() bool`

GetSslDisabled returns the SslDisabled field if non-nil, zero value otherwise.

### GetSslDisabledOk

`func (o *PostgresCredentialsOut) GetSslDisabledOk() (*bool, bool)`

GetSslDisabledOk returns a tuple with the SslDisabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslDisabled

`func (o *PostgresCredentialsOut) SetSslDisabled(v bool)`

SetSslDisabled sets SslDisabled field to given value.


### SetSslDisabledNil

`func (o *PostgresCredentialsOut) SetSslDisabledNil(b bool)`

 SetSslDisabledNil sets the value for SslDisabled to be an explicit nil

### UnsetSslDisabled
`func (o *PostgresCredentialsOut) UnsetSslDisabled()`

UnsetSslDisabled ensures that no value is present for SslDisabled, not even an explicit nil
### GetSslVerifyCert

`func (o *PostgresCredentialsOut) GetSslVerifyCert() bool`

GetSslVerifyCert returns the SslVerifyCert field if non-nil, zero value otherwise.

### GetSslVerifyCertOk

`func (o *PostgresCredentialsOut) GetSslVerifyCertOk() (*bool, bool)`

GetSslVerifyCertOk returns a tuple with the SslVerifyCert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslVerifyCert

`func (o *PostgresCredentialsOut) SetSslVerifyCert(v bool)`

SetSslVerifyCert sets SslVerifyCert field to given value.


### SetSslVerifyCertNil

`func (o *PostgresCredentialsOut) SetSslVerifyCertNil(b bool)`

 SetSslVerifyCertNil sets the value for SslVerifyCert to be an explicit nil

### UnsetSslVerifyCert
`func (o *PostgresCredentialsOut) UnsetSslVerifyCert()`

UnsetSslVerifyCert ensures that no value is present for SslVerifyCert, not even an explicit nil
### GetSslVerifyIdentity

`func (o *PostgresCredentialsOut) GetSslVerifyIdentity() bool`

GetSslVerifyIdentity returns the SslVerifyIdentity field if non-nil, zero value otherwise.

### GetSslVerifyIdentityOk

`func (o *PostgresCredentialsOut) GetSslVerifyIdentityOk() (*bool, bool)`

GetSslVerifyIdentityOk returns a tuple with the SslVerifyIdentity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslVerifyIdentity

`func (o *PostgresCredentialsOut) SetSslVerifyIdentity(v bool)`

SetSslVerifyIdentity sets SslVerifyIdentity field to given value.


### SetSslVerifyIdentityNil

`func (o *PostgresCredentialsOut) SetSslVerifyIdentityNil(b bool)`

 SetSslVerifyIdentityNil sets the value for SslVerifyIdentity to be an explicit nil

### UnsetSslVerifyIdentity
`func (o *PostgresCredentialsOut) UnsetSslVerifyIdentity()`

UnsetSslVerifyIdentity ensures that no value is present for SslVerifyIdentity, not even an explicit nil
### GetSslSkipCertVerification

`func (o *PostgresCredentialsOut) GetSslSkipCertVerification() bool`

GetSslSkipCertVerification returns the SslSkipCertVerification field if non-nil, zero value otherwise.

### GetSslSkipCertVerificationOk

`func (o *PostgresCredentialsOut) GetSslSkipCertVerificationOk() (*bool, bool)`

GetSslSkipCertVerificationOk returns a tuple with the SslSkipCertVerification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslSkipCertVerification

`func (o *PostgresCredentialsOut) SetSslSkipCertVerification(v bool)`

SetSslSkipCertVerification sets SslSkipCertVerification field to given value.


### SetSslSkipCertVerificationNil

`func (o *PostgresCredentialsOut) SetSslSkipCertVerificationNil(b bool)`

 SetSslSkipCertVerificationNil sets the value for SslSkipCertVerification to be an explicit nil

### UnsetSslSkipCertVerification
`func (o *PostgresCredentialsOut) UnsetSslSkipCertVerification()`

UnsetSslSkipCertVerification ensures that no value is present for SslSkipCertVerification, not even an explicit nil
### GetRdsProxy

`func (o *PostgresCredentialsOut) GetRdsProxy() bool`

GetRdsProxy returns the RdsProxy field if non-nil, zero value otherwise.

### GetRdsProxyOk

`func (o *PostgresCredentialsOut) GetRdsProxyOk() (*bool, bool)`

GetRdsProxyOk returns a tuple with the RdsProxy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRdsProxy

`func (o *PostgresCredentialsOut) SetRdsProxy(v bool)`

SetRdsProxy sets RdsProxy field to given value.


### SetRdsProxyNil

`func (o *PostgresCredentialsOut) SetRdsProxyNil(b bool)`

 SetRdsProxyNil sets the value for RdsProxy to be an explicit nil

### UnsetRdsProxy
`func (o *PostgresCredentialsOut) UnsetRdsProxy()`

UnsetRdsProxy ensures that no value is present for RdsProxy, not even an explicit nil
### GetAuthMode

`func (o *PostgresCredentialsOut) GetAuthMode() PostgresAuthMode`

GetAuthMode returns the AuthMode field if non-nil, zero value otherwise.

### GetAuthModeOk

`func (o *PostgresCredentialsOut) GetAuthModeOk() (*PostgresAuthMode, bool)`

GetAuthModeOk returns a tuple with the AuthMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthMode

`func (o *PostgresCredentialsOut) SetAuthMode(v PostgresAuthMode)`

SetAuthMode sets AuthMode field to given value.


### GetIdentityClientId

`func (o *PostgresCredentialsOut) GetIdentityClientId() string`

GetIdentityClientId returns the IdentityClientId field if non-nil, zero value otherwise.

### GetIdentityClientIdOk

`func (o *PostgresCredentialsOut) GetIdentityClientIdOk() (*string, bool)`

GetIdentityClientIdOk returns a tuple with the IdentityClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityClientId

`func (o *PostgresCredentialsOut) SetIdentityClientId(v string)`

SetIdentityClientId sets IdentityClientId field to given value.


### SetIdentityClientIdNil

`func (o *PostgresCredentialsOut) SetIdentityClientIdNil(b bool)`

 SetIdentityClientIdNil sets the value for IdentityClientId to be an explicit nil

### UnsetIdentityClientId
`func (o *PostgresCredentialsOut) UnsetIdentityClientId()`

UnsetIdentityClientId ensures that no value is present for IdentityClientId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


