# JiraNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**ServerUrl** | **string** | The address of your Jira site, such as &#x60;https://acme.atlassian.net&#x60;. | 
**AuthType** | [**JiraAuthType**](JiraAuthType.md) | How Monte Carlo signs in to Jira. | 
**Username** | **NullableString** | The Jira user Monte Carlo signs in as, with basic authentication. Null with token authentication. | 
**DefaultTicketFields** | **NullableString** | Values for Jira ticket fields that Monte Carlo fills in on every ticket it creates, as a JSON object keyed by field id. Null when none are set. | 
**WebhookEnabled** | **bool** | Whether Monte Carlo accepts ticket updates from Jira&#39;s webhook. | 
**StatusMappings** | **NullableString** | How Jira ticket statuses set alert status, as a JSON array of objects with &#x60;jira_status&#x60;, a list of Jira status names or ids, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Null when none are set. | 
**WebhookUrl** | **NullableString** | The address to configure as the target of a Jira webhook, so ticket updates reach Monte Carlo. Keep it private. | 
**WebhookSecretDefined** | **bool** | Whether a webhook secret is stored. | 
**WebhookSecretMismatch** | **bool** | Whether the last webhook event Jira sent was signed with a different secret than the one Monte Carlo holds. | 
**CreatedBy** | **NullableString** | Email of the person who added the integration. Null when unknown. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedBy** | **NullableString** | Email of the person who last changed the integration. Null when unknown. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewJiraNotificationIntegrationOut

`func NewJiraNotificationIntegrationOut(id string, name string, serverUrl string, authType JiraAuthType, username NullableString, defaultTicketFields NullableString, webhookEnabled bool, statusMappings NullableString, webhookUrl NullableString, webhookSecretDefined bool, webhookSecretMismatch bool, createdBy NullableString, createdTime time.Time, updatedBy NullableString, updatedTime time.Time, ) *JiraNotificationIntegrationOut`

NewJiraNotificationIntegrationOut instantiates a new JiraNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJiraNotificationIntegrationOutWithDefaults

`func NewJiraNotificationIntegrationOutWithDefaults() *JiraNotificationIntegrationOut`

NewJiraNotificationIntegrationOutWithDefaults instantiates a new JiraNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *JiraNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *JiraNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *JiraNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *JiraNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *JiraNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *JiraNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### GetServerUrl

`func (o *JiraNotificationIntegrationOut) GetServerUrl() string`

GetServerUrl returns the ServerUrl field if non-nil, zero value otherwise.

### GetServerUrlOk

`func (o *JiraNotificationIntegrationOut) GetServerUrlOk() (*string, bool)`

GetServerUrlOk returns a tuple with the ServerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerUrl

`func (o *JiraNotificationIntegrationOut) SetServerUrl(v string)`

SetServerUrl sets ServerUrl field to given value.


### GetAuthType

`func (o *JiraNotificationIntegrationOut) GetAuthType() JiraAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *JiraNotificationIntegrationOut) GetAuthTypeOk() (*JiraAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *JiraNotificationIntegrationOut) SetAuthType(v JiraAuthType)`

SetAuthType sets AuthType field to given value.


### GetUsername

`func (o *JiraNotificationIntegrationOut) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *JiraNotificationIntegrationOut) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *JiraNotificationIntegrationOut) SetUsername(v string)`

SetUsername sets Username field to given value.


### SetUsernameNil

`func (o *JiraNotificationIntegrationOut) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *JiraNotificationIntegrationOut) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetDefaultTicketFields

`func (o *JiraNotificationIntegrationOut) GetDefaultTicketFields() string`

GetDefaultTicketFields returns the DefaultTicketFields field if non-nil, zero value otherwise.

### GetDefaultTicketFieldsOk

`func (o *JiraNotificationIntegrationOut) GetDefaultTicketFieldsOk() (*string, bool)`

GetDefaultTicketFieldsOk returns a tuple with the DefaultTicketFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultTicketFields

`func (o *JiraNotificationIntegrationOut) SetDefaultTicketFields(v string)`

SetDefaultTicketFields sets DefaultTicketFields field to given value.


### SetDefaultTicketFieldsNil

`func (o *JiraNotificationIntegrationOut) SetDefaultTicketFieldsNil(b bool)`

 SetDefaultTicketFieldsNil sets the value for DefaultTicketFields to be an explicit nil

### UnsetDefaultTicketFields
`func (o *JiraNotificationIntegrationOut) UnsetDefaultTicketFields()`

UnsetDefaultTicketFields ensures that no value is present for DefaultTicketFields, not even an explicit nil
### GetWebhookEnabled

`func (o *JiraNotificationIntegrationOut) GetWebhookEnabled() bool`

GetWebhookEnabled returns the WebhookEnabled field if non-nil, zero value otherwise.

### GetWebhookEnabledOk

`func (o *JiraNotificationIntegrationOut) GetWebhookEnabledOk() (*bool, bool)`

GetWebhookEnabledOk returns a tuple with the WebhookEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookEnabled

`func (o *JiraNotificationIntegrationOut) SetWebhookEnabled(v bool)`

SetWebhookEnabled sets WebhookEnabled field to given value.


### GetStatusMappings

`func (o *JiraNotificationIntegrationOut) GetStatusMappings() string`

GetStatusMappings returns the StatusMappings field if non-nil, zero value otherwise.

### GetStatusMappingsOk

`func (o *JiraNotificationIntegrationOut) GetStatusMappingsOk() (*string, bool)`

GetStatusMappingsOk returns a tuple with the StatusMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMappings

`func (o *JiraNotificationIntegrationOut) SetStatusMappings(v string)`

SetStatusMappings sets StatusMappings field to given value.


### SetStatusMappingsNil

`func (o *JiraNotificationIntegrationOut) SetStatusMappingsNil(b bool)`

 SetStatusMappingsNil sets the value for StatusMappings to be an explicit nil

### UnsetStatusMappings
`func (o *JiraNotificationIntegrationOut) UnsetStatusMappings()`

UnsetStatusMappings ensures that no value is present for StatusMappings, not even an explicit nil
### GetWebhookUrl

`func (o *JiraNotificationIntegrationOut) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *JiraNotificationIntegrationOut) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *JiraNotificationIntegrationOut) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.


### SetWebhookUrlNil

`func (o *JiraNotificationIntegrationOut) SetWebhookUrlNil(b bool)`

 SetWebhookUrlNil sets the value for WebhookUrl to be an explicit nil

### UnsetWebhookUrl
`func (o *JiraNotificationIntegrationOut) UnsetWebhookUrl()`

UnsetWebhookUrl ensures that no value is present for WebhookUrl, not even an explicit nil
### GetWebhookSecretDefined

`func (o *JiraNotificationIntegrationOut) GetWebhookSecretDefined() bool`

GetWebhookSecretDefined returns the WebhookSecretDefined field if non-nil, zero value otherwise.

### GetWebhookSecretDefinedOk

`func (o *JiraNotificationIntegrationOut) GetWebhookSecretDefinedOk() (*bool, bool)`

GetWebhookSecretDefinedOk returns a tuple with the WebhookSecretDefined field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretDefined

`func (o *JiraNotificationIntegrationOut) SetWebhookSecretDefined(v bool)`

SetWebhookSecretDefined sets WebhookSecretDefined field to given value.


### GetWebhookSecretMismatch

`func (o *JiraNotificationIntegrationOut) GetWebhookSecretMismatch() bool`

GetWebhookSecretMismatch returns the WebhookSecretMismatch field if non-nil, zero value otherwise.

### GetWebhookSecretMismatchOk

`func (o *JiraNotificationIntegrationOut) GetWebhookSecretMismatchOk() (*bool, bool)`

GetWebhookSecretMismatchOk returns a tuple with the WebhookSecretMismatch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecretMismatch

`func (o *JiraNotificationIntegrationOut) SetWebhookSecretMismatch(v bool)`

SetWebhookSecretMismatch sets WebhookSecretMismatch field to given value.


### GetCreatedBy

`func (o *JiraNotificationIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *JiraNotificationIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *JiraNotificationIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *JiraNotificationIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *JiraNotificationIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *JiraNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *JiraNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *JiraNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedBy

`func (o *JiraNotificationIntegrationOut) GetUpdatedBy() string`

GetUpdatedBy returns the UpdatedBy field if non-nil, zero value otherwise.

### GetUpdatedByOk

`func (o *JiraNotificationIntegrationOut) GetUpdatedByOk() (*string, bool)`

GetUpdatedByOk returns a tuple with the UpdatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedBy

`func (o *JiraNotificationIntegrationOut) SetUpdatedBy(v string)`

SetUpdatedBy sets UpdatedBy field to given value.


### SetUpdatedByNil

`func (o *JiraNotificationIntegrationOut) SetUpdatedByNil(b bool)`

 SetUpdatedByNil sets the value for UpdatedBy to be an explicit nil

### UnsetUpdatedBy
`func (o *JiraNotificationIntegrationOut) UnsetUpdatedBy()`

UnsetUpdatedBy ensures that no value is present for UpdatedBy, not even an explicit nil
### GetUpdatedTime

`func (o *JiraNotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *JiraNotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *JiraNotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


