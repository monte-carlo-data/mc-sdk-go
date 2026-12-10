# AzureDevopsNotificationIntegrationIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The integration&#39;s name in Monte Carlo. It does not need to be unique. | 
**Organization** | **string** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. | 
**PersonalAccessToken** | **string** | An Azure DevOps personal access token that can read the organization&#39;s projects and create work items. Printable ASCII characters only, with no spaces. Stored by Monte Carlo and never returned. | 

## Methods

### NewAzureDevopsNotificationIntegrationIn

`func NewAzureDevopsNotificationIntegrationIn(name string, organization string, personalAccessToken string, ) *AzureDevopsNotificationIntegrationIn`

NewAzureDevopsNotificationIntegrationIn instantiates a new AzureDevopsNotificationIntegrationIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsNotificationIntegrationInWithDefaults

`func NewAzureDevopsNotificationIntegrationInWithDefaults() *AzureDevopsNotificationIntegrationIn`

NewAzureDevopsNotificationIntegrationInWithDefaults instantiates a new AzureDevopsNotificationIntegrationIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AzureDevopsNotificationIntegrationIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AzureDevopsNotificationIntegrationIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AzureDevopsNotificationIntegrationIn) SetName(v string)`

SetName sets Name field to given value.


### GetOrganization

`func (o *AzureDevopsNotificationIntegrationIn) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *AzureDevopsNotificationIntegrationIn) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *AzureDevopsNotificationIntegrationIn) SetOrganization(v string)`

SetOrganization sets Organization field to given value.


### GetPersonalAccessToken

`func (o *AzureDevopsNotificationIntegrationIn) GetPersonalAccessToken() string`

GetPersonalAccessToken returns the PersonalAccessToken field if non-nil, zero value otherwise.

### GetPersonalAccessTokenOk

`func (o *AzureDevopsNotificationIntegrationIn) GetPersonalAccessTokenOk() (*string, bool)`

GetPersonalAccessTokenOk returns a tuple with the PersonalAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAccessToken

`func (o *AzureDevopsNotificationIntegrationIn) SetPersonalAccessToken(v string)`

SetPersonalAccessToken sets PersonalAccessToken field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


