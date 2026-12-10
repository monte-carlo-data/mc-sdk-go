# ServiceNowNotificationIntegrationValidateIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceName** | **string** | Your ServiceNow instance, as in &#x60;https://&lt;instance_name&gt;.service-now.com&#x60;. | 
**AuthType** | Pointer to [**ServiceNowAuthType**](ServiceNowAuthType.md) | How Monte Carlo signs in to ServiceNow. Defaults to &#x60;USERNAME_PASSWORD&#x60;. | [optional] [default to SERVICENOWAUTHTYPE_USERNAME_PASSWORD]
**Username** | Pointer to **NullableString** | The ServiceNow user Monte Carlo signs in as, with &#x60;USERNAME_PASSWORD&#x60;. | [optional] 
**Password** | Pointer to **NullableString** | The ServiceNow user&#39;s password, with &#x60;USERNAME_PASSWORD&#x60;. Used for this check and not kept. | [optional] 
**OauthClientId** | Pointer to **NullableString** | The OAuth client ID, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. | [optional] 
**OauthClientSecret** | Pointer to **NullableString** | The OAuth client secret, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Used for this check and not kept. | [optional] 
**OauthTokenEndpoint** | Pointer to **NullableString** | Where Monte Carlo exchanges the OAuth client credentials for a token. Null uses the instance&#39;s own &#x60;oauth_token.do&#x60;. | [optional] 
**ApiBaseUrl** | Pointer to **NullableString** | The base address of the ServiceNow REST API. Null uses the instance&#39;s &#x60;api/now/&#x60;. | [optional] 
**SupportsUserTable** | Pointer to **bool** | Whether the credentials can read the user table. &#x60;USERNAME_PASSWORD&#x60; needs it. Defaults to true. | [optional] [default to true]
**SupportsFetchFields** | Pointer to **bool** | Whether the credentials can read the incident table&#39;s field definitions. Defaults to true. | [optional] [default to true]

## Methods

### NewServiceNowNotificationIntegrationValidateIn

`func NewServiceNowNotificationIntegrationValidateIn(instanceName string, ) *ServiceNowNotificationIntegrationValidateIn`

NewServiceNowNotificationIntegrationValidateIn instantiates a new ServiceNowNotificationIntegrationValidateIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceNowNotificationIntegrationValidateInWithDefaults

`func NewServiceNowNotificationIntegrationValidateInWithDefaults() *ServiceNowNotificationIntegrationValidateIn`

NewServiceNowNotificationIntegrationValidateInWithDefaults instantiates a new ServiceNowNotificationIntegrationValidateIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceName

`func (o *ServiceNowNotificationIntegrationValidateIn) GetInstanceName() string`

GetInstanceName returns the InstanceName field if non-nil, zero value otherwise.

### GetInstanceNameOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetInstanceNameOk() (*string, bool)`

GetInstanceNameOk returns a tuple with the InstanceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceName

`func (o *ServiceNowNotificationIntegrationValidateIn) SetInstanceName(v string)`

SetInstanceName sets InstanceName field to given value.


### GetAuthType

`func (o *ServiceNowNotificationIntegrationValidateIn) GetAuthType() ServiceNowAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetAuthTypeOk() (*ServiceNowAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *ServiceNowNotificationIntegrationValidateIn) SetAuthType(v ServiceNowAuthType)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *ServiceNowNotificationIntegrationValidateIn) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### GetUsername

`func (o *ServiceNowNotificationIntegrationValidateIn) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *ServiceNowNotificationIntegrationValidateIn) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *ServiceNowNotificationIntegrationValidateIn) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### SetUsernameNil

`func (o *ServiceNowNotificationIntegrationValidateIn) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *ServiceNowNotificationIntegrationValidateIn) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetPassword

`func (o *ServiceNowNotificationIntegrationValidateIn) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *ServiceNowNotificationIntegrationValidateIn) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *ServiceNowNotificationIntegrationValidateIn) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### SetPasswordNil

`func (o *ServiceNowNotificationIntegrationValidateIn) SetPasswordNil(b bool)`

 SetPasswordNil sets the value for Password to be an explicit nil

### UnsetPassword
`func (o *ServiceNowNotificationIntegrationValidateIn) UnsetPassword()`

UnsetPassword ensures that no value is present for Password, not even an explicit nil
### GetOauthClientId

`func (o *ServiceNowNotificationIntegrationValidateIn) GetOauthClientId() string`

GetOauthClientId returns the OauthClientId field if non-nil, zero value otherwise.

### GetOauthClientIdOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetOauthClientIdOk() (*string, bool)`

GetOauthClientIdOk returns a tuple with the OauthClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthClientId

`func (o *ServiceNowNotificationIntegrationValidateIn) SetOauthClientId(v string)`

SetOauthClientId sets OauthClientId field to given value.

### HasOauthClientId

`func (o *ServiceNowNotificationIntegrationValidateIn) HasOauthClientId() bool`

HasOauthClientId returns a boolean if a field has been set.

### SetOauthClientIdNil

`func (o *ServiceNowNotificationIntegrationValidateIn) SetOauthClientIdNil(b bool)`

 SetOauthClientIdNil sets the value for OauthClientId to be an explicit nil

### UnsetOauthClientId
`func (o *ServiceNowNotificationIntegrationValidateIn) UnsetOauthClientId()`

UnsetOauthClientId ensures that no value is present for OauthClientId, not even an explicit nil
### GetOauthClientSecret

`func (o *ServiceNowNotificationIntegrationValidateIn) GetOauthClientSecret() string`

GetOauthClientSecret returns the OauthClientSecret field if non-nil, zero value otherwise.

### GetOauthClientSecretOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetOauthClientSecretOk() (*string, bool)`

GetOauthClientSecretOk returns a tuple with the OauthClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthClientSecret

`func (o *ServiceNowNotificationIntegrationValidateIn) SetOauthClientSecret(v string)`

SetOauthClientSecret sets OauthClientSecret field to given value.

### HasOauthClientSecret

`func (o *ServiceNowNotificationIntegrationValidateIn) HasOauthClientSecret() bool`

HasOauthClientSecret returns a boolean if a field has been set.

### SetOauthClientSecretNil

`func (o *ServiceNowNotificationIntegrationValidateIn) SetOauthClientSecretNil(b bool)`

 SetOauthClientSecretNil sets the value for OauthClientSecret to be an explicit nil

### UnsetOauthClientSecret
`func (o *ServiceNowNotificationIntegrationValidateIn) UnsetOauthClientSecret()`

UnsetOauthClientSecret ensures that no value is present for OauthClientSecret, not even an explicit nil
### GetOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationValidateIn) GetOauthTokenEndpoint() string`

GetOauthTokenEndpoint returns the OauthTokenEndpoint field if non-nil, zero value otherwise.

### GetOauthTokenEndpointOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetOauthTokenEndpointOk() (*string, bool)`

GetOauthTokenEndpointOk returns a tuple with the OauthTokenEndpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationValidateIn) SetOauthTokenEndpoint(v string)`

SetOauthTokenEndpoint sets OauthTokenEndpoint field to given value.

### HasOauthTokenEndpoint

`func (o *ServiceNowNotificationIntegrationValidateIn) HasOauthTokenEndpoint() bool`

HasOauthTokenEndpoint returns a boolean if a field has been set.

### SetOauthTokenEndpointNil

`func (o *ServiceNowNotificationIntegrationValidateIn) SetOauthTokenEndpointNil(b bool)`

 SetOauthTokenEndpointNil sets the value for OauthTokenEndpoint to be an explicit nil

### UnsetOauthTokenEndpoint
`func (o *ServiceNowNotificationIntegrationValidateIn) UnsetOauthTokenEndpoint()`

UnsetOauthTokenEndpoint ensures that no value is present for OauthTokenEndpoint, not even an explicit nil
### GetApiBaseUrl

`func (o *ServiceNowNotificationIntegrationValidateIn) GetApiBaseUrl() string`

GetApiBaseUrl returns the ApiBaseUrl field if non-nil, zero value otherwise.

### GetApiBaseUrlOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetApiBaseUrlOk() (*string, bool)`

GetApiBaseUrlOk returns a tuple with the ApiBaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiBaseUrl

`func (o *ServiceNowNotificationIntegrationValidateIn) SetApiBaseUrl(v string)`

SetApiBaseUrl sets ApiBaseUrl field to given value.

### HasApiBaseUrl

`func (o *ServiceNowNotificationIntegrationValidateIn) HasApiBaseUrl() bool`

HasApiBaseUrl returns a boolean if a field has been set.

### SetApiBaseUrlNil

`func (o *ServiceNowNotificationIntegrationValidateIn) SetApiBaseUrlNil(b bool)`

 SetApiBaseUrlNil sets the value for ApiBaseUrl to be an explicit nil

### UnsetApiBaseUrl
`func (o *ServiceNowNotificationIntegrationValidateIn) UnsetApiBaseUrl()`

UnsetApiBaseUrl ensures that no value is present for ApiBaseUrl, not even an explicit nil
### GetSupportsUserTable

`func (o *ServiceNowNotificationIntegrationValidateIn) GetSupportsUserTable() bool`

GetSupportsUserTable returns the SupportsUserTable field if non-nil, zero value otherwise.

### GetSupportsUserTableOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetSupportsUserTableOk() (*bool, bool)`

GetSupportsUserTableOk returns a tuple with the SupportsUserTable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsUserTable

`func (o *ServiceNowNotificationIntegrationValidateIn) SetSupportsUserTable(v bool)`

SetSupportsUserTable sets SupportsUserTable field to given value.

### HasSupportsUserTable

`func (o *ServiceNowNotificationIntegrationValidateIn) HasSupportsUserTable() bool`

HasSupportsUserTable returns a boolean if a field has been set.

### GetSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationValidateIn) GetSupportsFetchFields() bool`

GetSupportsFetchFields returns the SupportsFetchFields field if non-nil, zero value otherwise.

### GetSupportsFetchFieldsOk

`func (o *ServiceNowNotificationIntegrationValidateIn) GetSupportsFetchFieldsOk() (*bool, bool)`

GetSupportsFetchFieldsOk returns a tuple with the SupportsFetchFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationValidateIn) SetSupportsFetchFields(v bool)`

SetSupportsFetchFields sets SupportsFetchFields field to given value.

### HasSupportsFetchFields

`func (o *ServiceNowNotificationIntegrationValidateIn) HasSupportsFetchFields() bool`

HasSupportsFetchFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


