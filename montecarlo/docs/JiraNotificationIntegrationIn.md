# JiraNotificationIntegrationIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerUrl** | **string** | The address of your Jira site, such as &#x60;https://acme.atlassian.net&#x60;. | 
**AuthType** | Pointer to [**JiraAuthType**](JiraAuthType.md) | How Monte Carlo signs in to Jira. Defaults to &#x60;BASIC&#x60;. | [optional] [default to JIRAAUTHTYPE_BASIC]
**Username** | Pointer to **NullableString** | The Jira user Monte Carlo signs in as, with basic authentication. Required with &#x60;BASIC&#x60;, and refused with &#x60;TOKEN&#x60;. | [optional] 
**Token** | **string** | With basic authentication, the user&#39;s API token, or password on Jira Server and Data Center. With token authentication, a personal access token. Stored by Monte Carlo and never returned. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**DefaultTicketFields** | Pointer to **NullableString** | Values for Jira ticket fields that Monte Carlo fills in on every ticket it creates, as a JSON object keyed by field id. Left out, none are set. | [optional] 
**WebhookEnabled** | Pointer to **bool** | Whether Monte Carlo accepts ticket updates from Jira&#39;s webhook. Defaults to false. | [optional] [default to false]
**WebhookSecret** | Pointer to **NullableString** | The secret Jira signs its webhook events with. Stored by Monte Carlo and never returned. | [optional] 
**StatusMappings** | Pointer to **NullableString** | How Jira ticket statuses set alert status, as a JSON array of objects with &#x60;jira_status&#x60;, a list of Jira status names or ids, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Left out, none are set. | [optional] 

## Methods

### NewJiraNotificationIntegrationIn

`func NewJiraNotificationIntegrationIn(serverUrl string, token string, name string, ) *JiraNotificationIntegrationIn`

NewJiraNotificationIntegrationIn instantiates a new JiraNotificationIntegrationIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJiraNotificationIntegrationInWithDefaults

`func NewJiraNotificationIntegrationInWithDefaults() *JiraNotificationIntegrationIn`

NewJiraNotificationIntegrationInWithDefaults instantiates a new JiraNotificationIntegrationIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerUrl

`func (o *JiraNotificationIntegrationIn) GetServerUrl() string`

GetServerUrl returns the ServerUrl field if non-nil, zero value otherwise.

### GetServerUrlOk

`func (o *JiraNotificationIntegrationIn) GetServerUrlOk() (*string, bool)`

GetServerUrlOk returns a tuple with the ServerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerUrl

`func (o *JiraNotificationIntegrationIn) SetServerUrl(v string)`

SetServerUrl sets ServerUrl field to given value.


### GetAuthType

`func (o *JiraNotificationIntegrationIn) GetAuthType() JiraAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *JiraNotificationIntegrationIn) GetAuthTypeOk() (*JiraAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *JiraNotificationIntegrationIn) SetAuthType(v JiraAuthType)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *JiraNotificationIntegrationIn) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### GetUsername

`func (o *JiraNotificationIntegrationIn) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *JiraNotificationIntegrationIn) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *JiraNotificationIntegrationIn) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *JiraNotificationIntegrationIn) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### SetUsernameNil

`func (o *JiraNotificationIntegrationIn) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *JiraNotificationIntegrationIn) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetToken

`func (o *JiraNotificationIntegrationIn) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *JiraNotificationIntegrationIn) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *JiraNotificationIntegrationIn) SetToken(v string)`

SetToken sets Token field to given value.


### GetName

`func (o *JiraNotificationIntegrationIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *JiraNotificationIntegrationIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *JiraNotificationIntegrationIn) SetName(v string)`

SetName sets Name field to given value.


### GetDefaultTicketFields

`func (o *JiraNotificationIntegrationIn) GetDefaultTicketFields() string`

GetDefaultTicketFields returns the DefaultTicketFields field if non-nil, zero value otherwise.

### GetDefaultTicketFieldsOk

`func (o *JiraNotificationIntegrationIn) GetDefaultTicketFieldsOk() (*string, bool)`

GetDefaultTicketFieldsOk returns a tuple with the DefaultTicketFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultTicketFields

`func (o *JiraNotificationIntegrationIn) SetDefaultTicketFields(v string)`

SetDefaultTicketFields sets DefaultTicketFields field to given value.

### HasDefaultTicketFields

`func (o *JiraNotificationIntegrationIn) HasDefaultTicketFields() bool`

HasDefaultTicketFields returns a boolean if a field has been set.

### SetDefaultTicketFieldsNil

`func (o *JiraNotificationIntegrationIn) SetDefaultTicketFieldsNil(b bool)`

 SetDefaultTicketFieldsNil sets the value for DefaultTicketFields to be an explicit nil

### UnsetDefaultTicketFields
`func (o *JiraNotificationIntegrationIn) UnsetDefaultTicketFields()`

UnsetDefaultTicketFields ensures that no value is present for DefaultTicketFields, not even an explicit nil
### GetWebhookEnabled

`func (o *JiraNotificationIntegrationIn) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *JiraNotificationIntegrationIn) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *JiraNotificationIntegrationIn) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.

### HasWebhookEnabled

`func (o *JiraNotificationIntegrationIn) HasWebhookEnabled() bool`

HasWebhookEnabled returns a boolean if a field has been set.

### GetWebhookSecret

`func (o *JiraNotificationIntegrationIn) GetWebhookSecret() string`

GetWebhookSecret returns the WebhookSecret field if non-nil, zero value otherwise.

### GetWebhookSecretOk

`func (o *JiraNotificationIntegrationIn) GetWebhookSecretOk() (*string, bool)`

GetWebhookSecretOk returns a tuple with the WebhookSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecret

`func (o *JiraNotificationIntegrationIn) SetWebhookSecret(v string)`

SetWebhookSecret sets WebhookSecret field to given value.

### HasWebhookSecret

`func (o *JiraNotificationIntegrationIn) HasWebhookSecret() bool`

HasWebhookSecret returns a boolean if a field has been set.

### SetWebhookSecretNil

`func (o *JiraNotificationIntegrationIn) SetWebhookSecretNil(b bool)`

 SetWebhookSecretNil sets the value for WebhookSecret to be an explicit nil

### UnsetWebhookSecret
`func (o *JiraNotificationIntegrationIn) UnsetWebhookSecret()`

UnsetWebhookSecret ensures that no value is present for WebhookSecret, not even an explicit nil
### GetStatusMappings

`func (o *JiraNotificationIntegrationIn) GetStatusMappings() string`

GetStatusMappings returns the StatusMappings field if non-nil, zero value otherwise.

### GetStatusMappingsOk

`func (o *JiraNotificationIntegrationIn) GetStatusMappingsOk() (*string, bool)`

GetStatusMappingsOk returns a tuple with the StatusMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMappings

`func (o *JiraNotificationIntegrationIn) SetStatusMappings(v string)`

SetStatusMappings sets StatusMappings field to given value.

### HasStatusMappings

`func (o *JiraNotificationIntegrationIn) HasStatusMappings() bool`

HasStatusMappings returns a boolean if a field has been set.

### SetStatusMappingsNil

`func (o *JiraNotificationIntegrationIn) SetStatusMappingsNil(b bool)`

 SetStatusMappingsNil sets the value for StatusMappings to be an explicit nil

### UnsetStatusMappings
`func (o *JiraNotificationIntegrationIn) UnsetStatusMappings()`

UnsetStatusMappings ensures that no value is present for StatusMappings, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


