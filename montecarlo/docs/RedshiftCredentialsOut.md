# RedshiftCredentialsOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the credentials. | 
**ConnectionType** | **string** | The connection type the credentials are for, such as &#x60;snowflake&#x60;. Fixed once created. | 
**StorageType** | [**CredentialsStorageType**](CredentialsStorageType.md) | Where the secret lives. Fixed once created. | 
**CreatedTime** | **time.Time** | When the credentials were created. | 
**Host** | **string** | Hostname of the database endpoint. | 
**Port** | **int32** | Port the database listens on. | 
**DbName** | **string** | Redshift database to connect to. | 
**User** | **NullableString** | Database user Monte Carlo signs in as. Required with &#x60;password&#x60;. Optional with &#x60;iam&#x60; and &#x60;iam_assume_role&#x60;: without one, Monte Carlo signs in as the IAM identity. Null when none is set. | 
**SslCaData** | **NullableString** | PEM text of the CA certificate the server&#39;s certificate is checked against. Null when none is set. | 
**SslDisabled** | **NullableBool** | Connect without TLS. Null when unset. | 
**SslVerifyCert** | **NullableBool** | Check the server&#39;s certificate against the CA. Null when unset. | 
**SslVerifyIdentity** | **NullableBool** | Check the certificate and that it names the host. Null when unset. | 
**SslSkipCertVerification** | **NullableBool** | Encrypt the connection without checking the server&#39;s certificate. Null when unset. | 
**AuthType** | [**RedshiftAuthType**](RedshiftAuthType.md) | How Monte Carlo signs in. &#x60;password&#x60; uses &#x60;user&#x60; and &#x60;password&#x60;. &#x60;iam&#x60; uses the collection agent&#39;s own AWS role, and needs a deployment with an AWS collection agent. &#x60;iam_assume_role&#x60; assumes &#x60;assumable_role&#x60; first. | 
**AssumableRole** | **NullableString** | ARN of the IAM role in your AWS account to assume. Required with &#x60;iam_assume_role&#x60;, and refused with &#x60;password&#x60; and &#x60;iam&#x60;. Null unless set. | 
**ExternalId** | **NullableString** | External id your role&#39;s trust policy requires, if it requires one. Only with &#x60;iam_assume_role&#x60;, and refused with &#x60;password&#x60; and &#x60;iam&#x60;. Null unless set. | 
**AwsRegion** | **NullableString** | AWS region of the cluster or workgroup, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift endpoint or a Redshift-managed VPC endpoint. Set it for any other host, such as a PrivateLink or DNS alias host. Null unless set. | 
**ClusterIdentifier** | **NullableString** | Provisioned cluster identifier, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift endpoint. Set it, or &#x60;workgroup_name&#x60;, for a VPC endpoint, PrivateLink or DNS alias host. Cannot be combined with &#x60;workgroup_name&#x60;. Null unless set. | 
**WorkgroupName** | **NullableString** | Redshift Serverless workgroup name, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift Serverless endpoint. Set it, or &#x60;cluster_identifier&#x60;, for a VPC endpoint, PrivateLink or DNS alias host. Cannot be combined with &#x60;cluster_identifier&#x60;. Null unless set. | 

## Methods

### NewRedshiftCredentialsOut

`func NewRedshiftCredentialsOut(id string, connectionType string, storageType CredentialsStorageType, createdTime time.Time, host string, port int32, dbName string, user NullableString, sslCaData NullableString, sslDisabled NullableBool, sslVerifyCert NullableBool, sslVerifyIdentity NullableBool, sslSkipCertVerification NullableBool, authType RedshiftAuthType, assumableRole NullableString, externalId NullableString, awsRegion NullableString, clusterIdentifier NullableString, workgroupName NullableString, ) *RedshiftCredentialsOut`

NewRedshiftCredentialsOut instantiates a new RedshiftCredentialsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRedshiftCredentialsOutWithDefaults

`func NewRedshiftCredentialsOutWithDefaults() *RedshiftCredentialsOut`

NewRedshiftCredentialsOutWithDefaults instantiates a new RedshiftCredentialsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *RedshiftCredentialsOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *RedshiftCredentialsOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *RedshiftCredentialsOut) SetId(v string)`

SetId sets Id field to given value.


### GetConnectionType

`func (o *RedshiftCredentialsOut) GetConnectionType() string`

GetConnectionType returns the ConnectionType field if non-nil, zero value otherwise.

### GetConnectionTypeOk

`func (o *RedshiftCredentialsOut) GetConnectionTypeOk() (*string, bool)`

GetConnectionTypeOk returns a tuple with the ConnectionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionType

`func (o *RedshiftCredentialsOut) SetConnectionType(v string)`

SetConnectionType sets ConnectionType field to given value.


### GetStorageType

`func (o *RedshiftCredentialsOut) GetStorageType() CredentialsStorageType`

GetStorageType returns the StorageType field if non-nil, zero value otherwise.

### GetStorageTypeOk

`func (o *RedshiftCredentialsOut) GetStorageTypeOk() (*CredentialsStorageType, bool)`

GetStorageTypeOk returns a tuple with the StorageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageType

`func (o *RedshiftCredentialsOut) SetStorageType(v CredentialsStorageType)`

SetStorageType sets StorageType field to given value.


### GetCreatedTime

`func (o *RedshiftCredentialsOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *RedshiftCredentialsOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *RedshiftCredentialsOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetHost

`func (o *RedshiftCredentialsOut) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *RedshiftCredentialsOut) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *RedshiftCredentialsOut) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *RedshiftCredentialsOut) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *RedshiftCredentialsOut) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *RedshiftCredentialsOut) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *RedshiftCredentialsOut) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *RedshiftCredentialsOut) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *RedshiftCredentialsOut) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetUser

`func (o *RedshiftCredentialsOut) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *RedshiftCredentialsOut) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *RedshiftCredentialsOut) SetUser(v string)`

SetUser sets User field to given value.


### SetUserNil

`func (o *RedshiftCredentialsOut) SetUserNil(b bool)`

 SetUserNil sets the value for User to be an explicit nil

### UnsetUser
`func (o *RedshiftCredentialsOut) UnsetUser()`

UnsetUser ensures that no value is present for User, not even an explicit nil
### GetSslCaData

`func (o *RedshiftCredentialsOut) GetSslCaData() string`

GetSslCaData returns the SslCaData field if non-nil, zero value otherwise.

### GetSslCaDataOk

`func (o *RedshiftCredentialsOut) GetSslCaDataOk() (*string, bool)`

GetSslCaDataOk returns a tuple with the SslCaData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslCaData

`func (o *RedshiftCredentialsOut) SetSslCaData(v string)`

SetSslCaData sets SslCaData field to given value.


### SetSslCaDataNil

`func (o *RedshiftCredentialsOut) SetSslCaDataNil(b bool)`

 SetSslCaDataNil sets the value for SslCaData to be an explicit nil

### UnsetSslCaData
`func (o *RedshiftCredentialsOut) UnsetSslCaData()`

UnsetSslCaData ensures that no value is present for SslCaData, not even an explicit nil
### GetSslDisabled

`func (o *RedshiftCredentialsOut) GetSslDisabled() bool`

GetSslDisabled returns the SslDisabled field if non-nil, zero value otherwise.

### GetSslDisabledOk

`func (o *RedshiftCredentialsOut) GetSslDisabledOk() (*bool, bool)`

GetSslDisabledOk returns a tuple with the SslDisabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslDisabled

`func (o *RedshiftCredentialsOut) SetSslDisabled(v bool)`

SetSslDisabled sets SslDisabled field to given value.


### SetSslDisabledNil

`func (o *RedshiftCredentialsOut) SetSslDisabledNil(b bool)`

 SetSslDisabledNil sets the value for SslDisabled to be an explicit nil

### UnsetSslDisabled
`func (o *RedshiftCredentialsOut) UnsetSslDisabled()`

UnsetSslDisabled ensures that no value is present for SslDisabled, not even an explicit nil
### GetSslVerifyCert

`func (o *RedshiftCredentialsOut) GetSslVerifyCert() bool`

GetSslVerifyCert returns the SslVerifyCert field if non-nil, zero value otherwise.

### GetSslVerifyCertOk

`func (o *RedshiftCredentialsOut) GetSslVerifyCertOk() (*bool, bool)`

GetSslVerifyCertOk returns a tuple with the SslVerifyCert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslVerifyCert

`func (o *RedshiftCredentialsOut) SetSslVerifyCert(v bool)`

SetSslVerifyCert sets SslVerifyCert field to given value.


### SetSslVerifyCertNil

`func (o *RedshiftCredentialsOut) SetSslVerifyCertNil(b bool)`

 SetSslVerifyCertNil sets the value for SslVerifyCert to be an explicit nil

### UnsetSslVerifyCert
`func (o *RedshiftCredentialsOut) UnsetSslVerifyCert()`

UnsetSslVerifyCert ensures that no value is present for SslVerifyCert, not even an explicit nil
### GetSslVerifyIdentity

`func (o *RedshiftCredentialsOut) GetSslVerifyIdentity() bool`

GetSslVerifyIdentity returns the SslVerifyIdentity field if non-nil, zero value otherwise.

### GetSslVerifyIdentityOk

`func (o *RedshiftCredentialsOut) GetSslVerifyIdentityOk() (*bool, bool)`

GetSslVerifyIdentityOk returns a tuple with the SslVerifyIdentity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslVerifyIdentity

`func (o *RedshiftCredentialsOut) SetSslVerifyIdentity(v bool)`

SetSslVerifyIdentity sets SslVerifyIdentity field to given value.


### SetSslVerifyIdentityNil

`func (o *RedshiftCredentialsOut) SetSslVerifyIdentityNil(b bool)`

 SetSslVerifyIdentityNil sets the value for SslVerifyIdentity to be an explicit nil

### UnsetSslVerifyIdentity
`func (o *RedshiftCredentialsOut) UnsetSslVerifyIdentity()`

UnsetSslVerifyIdentity ensures that no value is present for SslVerifyIdentity, not even an explicit nil
### GetSslSkipCertVerification

`func (o *RedshiftCredentialsOut) GetSslSkipCertVerification() bool`

GetSslSkipCertVerification returns the SslSkipCertVerification field if non-nil, zero value otherwise.

### GetSslSkipCertVerificationOk

`func (o *RedshiftCredentialsOut) GetSslSkipCertVerificationOk() (*bool, bool)`

GetSslSkipCertVerificationOk returns a tuple with the SslSkipCertVerification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslSkipCertVerification

`func (o *RedshiftCredentialsOut) SetSslSkipCertVerification(v bool)`

SetSslSkipCertVerification sets SslSkipCertVerification field to given value.


### SetSslSkipCertVerificationNil

`func (o *RedshiftCredentialsOut) SetSslSkipCertVerificationNil(b bool)`

 SetSslSkipCertVerificationNil sets the value for SslSkipCertVerification to be an explicit nil

### UnsetSslSkipCertVerification
`func (o *RedshiftCredentialsOut) UnsetSslSkipCertVerification()`

UnsetSslSkipCertVerification ensures that no value is present for SslSkipCertVerification, not even an explicit nil
### GetAuthType

`func (o *RedshiftCredentialsOut) GetAuthType() RedshiftAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *RedshiftCredentialsOut) GetAuthTypeOk() (*RedshiftAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *RedshiftCredentialsOut) SetAuthType(v RedshiftAuthType)`

SetAuthType sets AuthType field to given value.


### GetAssumableRole

`func (o *RedshiftCredentialsOut) GetAssumableRole() string`

GetAssumableRole returns the AssumableRole field if non-nil, zero value otherwise.

### GetAssumableRoleOk

`func (o *RedshiftCredentialsOut) GetAssumableRoleOk() (*string, bool)`

GetAssumableRoleOk returns a tuple with the AssumableRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssumableRole

`func (o *RedshiftCredentialsOut) SetAssumableRole(v string)`

SetAssumableRole sets AssumableRole field to given value.


### SetAssumableRoleNil

`func (o *RedshiftCredentialsOut) SetAssumableRoleNil(b bool)`

 SetAssumableRoleNil sets the value for AssumableRole to be an explicit nil

### UnsetAssumableRole
`func (o *RedshiftCredentialsOut) UnsetAssumableRole()`

UnsetAssumableRole ensures that no value is present for AssumableRole, not even an explicit nil
### GetExternalId

`func (o *RedshiftCredentialsOut) GetExternalId() string`

GetExternalId returns the ExternalId field if non-nil, zero value otherwise.

### GetExternalIdOk

`func (o *RedshiftCredentialsOut) GetExternalIdOk() (*string, bool)`

GetExternalIdOk returns a tuple with the ExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalId

`func (o *RedshiftCredentialsOut) SetExternalId(v string)`

SetExternalId sets ExternalId field to given value.


### SetExternalIdNil

`func (o *RedshiftCredentialsOut) SetExternalIdNil(b bool)`

 SetExternalIdNil sets the value for ExternalId to be an explicit nil

### UnsetExternalId
`func (o *RedshiftCredentialsOut) UnsetExternalId()`

UnsetExternalId ensures that no value is present for ExternalId, not even an explicit nil
### GetAwsRegion

`func (o *RedshiftCredentialsOut) GetAwsRegion() string`

GetAwsRegion returns the AwsRegion field if non-nil, zero value otherwise.

### GetAwsRegionOk

`func (o *RedshiftCredentialsOut) GetAwsRegionOk() (*string, bool)`

GetAwsRegionOk returns a tuple with the AwsRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsRegion

`func (o *RedshiftCredentialsOut) SetAwsRegion(v string)`

SetAwsRegion sets AwsRegion field to given value.


### SetAwsRegionNil

`func (o *RedshiftCredentialsOut) SetAwsRegionNil(b bool)`

 SetAwsRegionNil sets the value for AwsRegion to be an explicit nil

### UnsetAwsRegion
`func (o *RedshiftCredentialsOut) UnsetAwsRegion()`

UnsetAwsRegion ensures that no value is present for AwsRegion, not even an explicit nil
### GetClusterIdentifier

`func (o *RedshiftCredentialsOut) GetClusterIdentifier() string`

GetClusterIdentifier returns the ClusterIdentifier field if non-nil, zero value otherwise.

### GetClusterIdentifierOk

`func (o *RedshiftCredentialsOut) GetClusterIdentifierOk() (*string, bool)`

GetClusterIdentifierOk returns a tuple with the ClusterIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterIdentifier

`func (o *RedshiftCredentialsOut) SetClusterIdentifier(v string)`

SetClusterIdentifier sets ClusterIdentifier field to given value.


### SetClusterIdentifierNil

`func (o *RedshiftCredentialsOut) SetClusterIdentifierNil(b bool)`

 SetClusterIdentifierNil sets the value for ClusterIdentifier to be an explicit nil

### UnsetClusterIdentifier
`func (o *RedshiftCredentialsOut) UnsetClusterIdentifier()`

UnsetClusterIdentifier ensures that no value is present for ClusterIdentifier, not even an explicit nil
### GetWorkgroupName

`func (o *RedshiftCredentialsOut) GetWorkgroupName() string`

GetWorkgroupName returns the WorkgroupName field if non-nil, zero value otherwise.

### GetWorkgroupNameOk

`func (o *RedshiftCredentialsOut) GetWorkgroupNameOk() (*string, bool)`

GetWorkgroupNameOk returns a tuple with the WorkgroupName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkgroupName

`func (o *RedshiftCredentialsOut) SetWorkgroupName(v string)`

SetWorkgroupName sets WorkgroupName field to given value.


### SetWorkgroupNameNil

`func (o *RedshiftCredentialsOut) SetWorkgroupNameNil(b bool)`

 SetWorkgroupNameNil sets the value for WorkgroupName to be an explicit nil

### UnsetWorkgroupName
`func (o *RedshiftCredentialsOut) UnsetWorkgroupName()`

UnsetWorkgroupName ensures that no value is present for WorkgroupName, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


