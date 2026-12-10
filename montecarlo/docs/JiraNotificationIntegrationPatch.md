# JiraNotificationIntegrationPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Names need not be unique. | [optional] 
**ServerUrl** | Pointer to **NullableString** | The address of your Jira site, such as &#x60;https://acme.atlassian.net&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**AuthType** | Pointer to [**NullableJiraAuthType**](JiraAuthType.md) | How Monte Carlo signs in to Jira. Changing it requires sending &#x60;token&#x60; again. | [optional] 
**Username** | Pointer to **NullableString** | The Jira user Monte Carlo signs in as, with basic authentication. Changing it requires sending &#x60;token&#x60; again. Basic authentication cannot do without one. | [optional] 
**Token** | Pointer to **NullableString** | With basic authentication, the user&#39;s API token, or password on Jira Server and Data Center. With token authentication, a personal access token. Sent, it replaces the stored one. Left out or null, the stored one is kept. Stored by Monte Carlo and never returned. | [optional] 
**DefaultTicketFields** | Pointer to **NullableString** | Values for Jira ticket fields that Monte Carlo fills in on every ticket it creates, as a JSON object keyed by field id. Null clears them. | [optional] 
**WebhookEnabled** | Pointer to **NullableBool** | Whether Monte Carlo accepts ticket updates from Jira&#39;s webhook. | [optional] 
**WebhookSecret** | Pointer to **NullableString** | The secret Jira signs its webhook events with. Sent, it replaces the stored one. Left out or null, the stored one is kept. Stored by Monte Carlo and never returned. | [optional] 
**StatusMappings** | Pointer to **NullableString** | How Jira ticket statuses set alert status, as a JSON array of objects with &#x60;jira_status&#x60;, a list of Jira status names or ids, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Null clears them. | [optional] 

## Methods

### NewJiraNotificationIntegrationPatch

`func NewJiraNotificationIntegrationPatch() *JiraNotificationIntegrationPatch`

NewJiraNotificationIntegrationPatch instantiates a new JiraNotificationIntegrationPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJiraNotificationIntegrationPatchWithDefaults

`func NewJiraNotificationIntegrationPatchWithDefaults() *JiraNotificationIntegrationPatch`

NewJiraNotificationIntegrationPatchWithDefaults instantiates a new JiraNotificationIntegrationPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *JiraNotificationIntegrationPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *JiraNotificationIntegrationPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *JiraNotificationIntegrationPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *JiraNotificationIntegrationPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *JiraNotificationIntegrationPatch) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *JiraNotificationIntegrationPatch) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetServerUrl

`func (o *JiraNotificationIntegrationPatch) GetServerUrl() string`

GetServerUrl returns the ServerUrl field if non-nil, zero value otherwise.

### GetServerUrlOk

`func (o *JiraNotificationIntegrationPatch) GetServerUrlOk() (*string, bool)`

GetServerUrlOk returns a tuple with the ServerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerUrl

`func (o *JiraNotificationIntegrationPatch) SetServerUrl(v string)`

SetServerUrl sets ServerUrl field to given value.

### HasServerUrl

`func (o *JiraNotificationIntegrationPatch) HasServerUrl() bool`

HasServerUrl returns a boolean if a field has been set.

### SetServerUrlNil

`func (o *JiraNotificationIntegrationPatch) SetServerUrlNil(b bool)`

 SetServerUrlNil sets the value for ServerUrl to be an explicit nil

### UnsetServerUrl
`func (o *JiraNotificationIntegrationPatch) UnsetServerUrl()`

UnsetServerUrl ensures that no value is present for ServerUrl, not even an explicit nil
### GetAuthType

`func (o *JiraNotificationIntegrationPatch) GetAuthType() JiraAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *JiraNotificationIntegrationPatch) GetAuthTypeOk() (*JiraAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *JiraNotificationIntegrationPatch) SetAuthType(v JiraAuthType)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *JiraNotificationIntegrationPatch) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### SetAuthTypeNil

`func (o *JiraNotificationIntegrationPatch) SetAuthTypeNil(b bool)`

 SetAuthTypeNil sets the value for AuthType to be an explicit nil

### UnsetAuthType
`func (o *JiraNotificationIntegrationPatch) UnsetAuthType()`

UnsetAuthType ensures that no value is present for AuthType, not even an explicit nil
### GetUsername

`func (o *JiraNotificationIntegrationPatch) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *JiraNotificationIntegrationPatch) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *JiraNotificationIntegrationPatch) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *JiraNotificationIntegrationPatch) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### SetUsernameNil

`func (o *JiraNotificationIntegrationPatch) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *JiraNotificationIntegrationPatch) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetToken

`func (o *JiraNotificationIntegrationPatch) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *JiraNotificationIntegrationPatch) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *JiraNotificationIntegrationPatch) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *JiraNotificationIntegrationPatch) HasToken() bool`

HasToken returns a boolean if a field has been set.

### SetTokenNil

`func (o *JiraNotificationIntegrationPatch) SetTokenNil(b bool)`

 SetTokenNil sets the value for Token to be an explicit nil

### UnsetToken
`func (o *JiraNotificationIntegrationPatch) UnsetToken()`

UnsetToken ensures that no value is present for Token, not even an explicit nil
### GetDefaultTicketFields

`func (o *JiraNotificationIntegrationPatch) GetDefaultTicketFields() string`

GetDefaultTicketFields returns the DefaultTicketFields field if non-nil, zero value otherwise.

### GetDefaultTicketFieldsOk

`func (o *JiraNotificationIntegrationPatch) GetDefaultTicketFieldsOk() (*string, bool)`

GetDefaultTicketFieldsOk returns a tuple with the DefaultTicketFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultTicketFields

`func (o *JiraNotificationIntegrationPatch) SetDefaultTicketFields(v string)`

SetDefaultTicketFields sets DefaultTicketFields field to given value.

### HasDefaultTicketFields

`func (o *JiraNotificationIntegrationPatch) HasDefaultTicketFields() bool`

HasDefaultTicketFields returns a boolean if a field has been set.

### SetDefaultTicketFieldsNil

`func (o *JiraNotificationIntegrationPatch) SetDefaultTicketFieldsNil(b bool)`

 SetDefaultTicketFieldsNil sets the value for DefaultTicketFields to be an explicit nil

### UnsetDefaultTicketFields
`func (o *JiraNotificationIntegrationPatch) UnsetDefaultTicketFields()`

UnsetDefaultTicketFields ensures that no value is present for DefaultTicketFields, not even an explicit nil
### GetWebhookEnabled

`func (o *JiraNotificationIntegrationPatch) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *JiraNotificationIntegrationPatch) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *JiraNotificationIntegrationPatch) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.

### HasWebhookEnabled

`func (o *JiraNotificationIntegrationPatch) HasWebhookEnabled() bool`

HasWebhookEnabled returns a boolean if a field has been set.

### SetWebhookEnabledNil

`func (o *JiraNotificationIntegrationPatch) SetWebhookEnabledNil(b bool)`

 SetWebhookEnabledNil sets the value for WebhookEnabled to be an explicit nil

### UnsetWebhookEnabled
`func (o *JiraNotificationIntegrationPatch) UnsetWebhookEnabled()`

UnsetWebhookEnabled ensures that no value is present for WebhookEnabled, not even an explicit nil
### GetWebhookSecret

`func (o *JiraNotificationIntegrationPatch) GetWebhookSecret() string`

GetWebhookSecret returns the WebhookSecret field if non-nil, zero value otherwise.

### GetWebhookSecretOk

`func (o *JiraNotificationIntegrationPatch) GetWebhookSecretOk() (*string, bool)`

GetWebhookSecretOk returns a tuple with the WebhookSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecret

`func (o *JiraNotificationIntegrationPatch) SetWebhookSecret(v string)`

SetWebhookSecret sets WebhookSecret field to given value.

### HasWebhookSecret

`func (o *JiraNotificationIntegrationPatch) HasWebhookSecret() bool`

HasWebhookSecret returns a boolean if a field has been set.

### SetWebhookSecretNil

`func (o *JiraNotificationIntegrationPatch) SetWebhookSecretNil(b bool)`

 SetWebhookSecretNil sets the value for WebhookSecret to be an explicit nil

### UnsetWebhookSecret
`func (o *JiraNotificationIntegrationPatch) UnsetWebhookSecret()`

UnsetWebhookSecret ensures that no value is present for WebhookSecret, not even an explicit nil
### GetStatusMappings

`func (o *JiraNotificationIntegrationPatch) GetStatusMappings() string`

GetStatusMappings returns the StatusMappings field if non-nil, zero value otherwise.

### GetStatusMappingsOk

`func (o *JiraNotificationIntegrationPatch) GetStatusMappingsOk() (*string, bool)`

GetStatusMappingsOk returns a tuple with the StatusMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMappings

`func (o *JiraNotificationIntegrationPatch) SetStatusMappings(v string)`

SetStatusMappings sets StatusMappings field to given value.

### HasStatusMappings

`func (o *JiraNotificationIntegrationPatch) HasStatusMappings() bool`

HasStatusMappings returns a boolean if a field has been set.

### SetStatusMappingsNil

`func (o *JiraNotificationIntegrationPatch) SetStatusMappingsNil(b bool)`

 SetStatusMappingsNil sets the value for StatusMappings to be an explicit nil

### UnsetStatusMappings
`func (o *JiraNotificationIntegrationPatch) UnsetStatusMappings()`

UnsetStatusMappings ensures that no value is present for StatusMappings, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


