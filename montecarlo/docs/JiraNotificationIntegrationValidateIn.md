# JiraNotificationIntegrationValidateIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerUrl** | **string** | The address of your Jira site, such as &#x60;https://acme.atlassian.net&#x60;. | 
**AuthType** | Pointer to [**JiraAuthType**](JiraAuthType.md) | How Monte Carlo signs in to Jira. Defaults to &#x60;BASIC&#x60;. | [optional] [default to JIRAAUTHTYPE_BASIC]
**Username** | Pointer to **NullableString** | The Jira user Monte Carlo signs in as, with basic authentication. Required with &#x60;BASIC&#x60;, and refused with &#x60;TOKEN&#x60;. | [optional] 
**Token** | **string** | With basic authentication, the user&#39;s API token, or password on Jira Server and Data Center. With token authentication, a personal access token. Used for this check and not kept. | 

## Methods

### NewJiraNotificationIntegrationValidateIn

`func NewJiraNotificationIntegrationValidateIn(serverUrl string, token string, ) *JiraNotificationIntegrationValidateIn`

NewJiraNotificationIntegrationValidateIn instantiates a new JiraNotificationIntegrationValidateIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJiraNotificationIntegrationValidateInWithDefaults

`func NewJiraNotificationIntegrationValidateInWithDefaults() *JiraNotificationIntegrationValidateIn`

NewJiraNotificationIntegrationValidateInWithDefaults instantiates a new JiraNotificationIntegrationValidateIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerUrl

`func (o *JiraNotificationIntegrationValidateIn) GetServerUrl() string`

GetServerUrl returns the ServerUrl field if non-nil, zero value otherwise.

### GetServerUrlOk

`func (o *JiraNotificationIntegrationValidateIn) GetServerUrlOk() (*string, bool)`

GetServerUrlOk returns a tuple with the ServerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerUrl

`func (o *JiraNotificationIntegrationValidateIn) SetServerUrl(v string)`

SetServerUrl sets ServerUrl field to given value.


### GetAuthType

`func (o *JiraNotificationIntegrationValidateIn) GetAuthType() JiraAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *JiraNotificationIntegrationValidateIn) GetAuthTypeOk() (*JiraAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *JiraNotificationIntegrationValidateIn) SetAuthType(v JiraAuthType)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *JiraNotificationIntegrationValidateIn) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### GetUsername

`func (o *JiraNotificationIntegrationValidateIn) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *JiraNotificationIntegrationValidateIn) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *JiraNotificationIntegrationValidateIn) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *JiraNotificationIntegrationValidateIn) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### SetUsernameNil

`func (o *JiraNotificationIntegrationValidateIn) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *JiraNotificationIntegrationValidateIn) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetToken

`func (o *JiraNotificationIntegrationValidateIn) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *JiraNotificationIntegrationValidateIn) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *JiraNotificationIntegrationValidateIn) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


