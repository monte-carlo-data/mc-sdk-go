# AzureDevopsNotificationIntegrationValidateIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Organization** | **string** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. | 
**PersonalAccessToken** | **string** | The personal access token to check. Printable ASCII characters only, with no spaces. Not stored. | 

## Methods

### NewAzureDevopsNotificationIntegrationValidateIn

`func NewAzureDevopsNotificationIntegrationValidateIn(organization string, personalAccessToken string, ) *AzureDevopsNotificationIntegrationValidateIn`

NewAzureDevopsNotificationIntegrationValidateIn instantiates a new AzureDevopsNotificationIntegrationValidateIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsNotificationIntegrationValidateInWithDefaults

`func NewAzureDevopsNotificationIntegrationValidateInWithDefaults() *AzureDevopsNotificationIntegrationValidateIn`

NewAzureDevopsNotificationIntegrationValidateInWithDefaults instantiates a new AzureDevopsNotificationIntegrationValidateIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrganization

`func (o *AzureDevopsNotificationIntegrationValidateIn) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *AzureDevopsNotificationIntegrationValidateIn) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *AzureDevopsNotificationIntegrationValidateIn) SetOrganization(v string)`

SetOrganization sets Organization field to given value.


### GetPersonalAccessToken

`func (o *AzureDevopsNotificationIntegrationValidateIn) GetPersonalAccessToken() string`

GetPersonalAccessToken returns the PersonalAccessToken field if non-nil, zero value otherwise.

### GetPersonalAccessTokenOk

`func (o *AzureDevopsNotificationIntegrationValidateIn) GetPersonalAccessTokenOk() (*string, bool)`

GetPersonalAccessTokenOk returns a tuple with the PersonalAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAccessToken

`func (o *AzureDevopsNotificationIntegrationValidateIn) SetPersonalAccessToken(v string)`

SetPersonalAccessToken sets PersonalAccessToken field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


