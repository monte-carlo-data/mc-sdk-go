# AzureDevopsCodeRepositoryIntegrationIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Organization** | **string** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. | 
**PersonalAccessToken** | **string** | An Azure DevOps personal access token with access to the organization. Printable ASCII characters only, with no spaces. Stored by Monte Carlo and never returned. | 
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Left out, it has none. | [optional] 

## Methods

### NewAzureDevopsCodeRepositoryIntegrationIn

`func NewAzureDevopsCodeRepositoryIntegrationIn(organization string, personalAccessToken string, ) *AzureDevopsCodeRepositoryIntegrationIn`

NewAzureDevopsCodeRepositoryIntegrationIn instantiates a new AzureDevopsCodeRepositoryIntegrationIn object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsCodeRepositoryIntegrationInWithDefaults

`func NewAzureDevopsCodeRepositoryIntegrationInWithDefaults() *AzureDevopsCodeRepositoryIntegrationIn`

NewAzureDevopsCodeRepositoryIntegrationInWithDefaults instantiates a new AzureDevopsCodeRepositoryIntegrationIn object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrganization

`func (o *AzureDevopsCodeRepositoryIntegrationIn) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *AzureDevopsCodeRepositoryIntegrationIn) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *AzureDevopsCodeRepositoryIntegrationIn) SetOrganization(v string)`

SetOrganization sets Organization field to given value.


### GetPersonalAccessToken

`func (o *AzureDevopsCodeRepositoryIntegrationIn) GetPersonalAccessToken() string`

GetPersonalAccessToken returns the PersonalAccessToken field if non-nil, zero value otherwise.

### GetPersonalAccessTokenOk

`func (o *AzureDevopsCodeRepositoryIntegrationIn) GetPersonalAccessTokenOk() (*string, bool)`

GetPersonalAccessTokenOk returns a tuple with the PersonalAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAccessToken

`func (o *AzureDevopsCodeRepositoryIntegrationIn) SetPersonalAccessToken(v string)`

SetPersonalAccessToken sets PersonalAccessToken field to given value.


### GetName

`func (o *AzureDevopsCodeRepositoryIntegrationIn) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AzureDevopsCodeRepositoryIntegrationIn) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AzureDevopsCodeRepositoryIntegrationIn) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AzureDevopsCodeRepositoryIntegrationIn) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *AzureDevopsCodeRepositoryIntegrationIn) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *AzureDevopsCodeRepositoryIntegrationIn) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


