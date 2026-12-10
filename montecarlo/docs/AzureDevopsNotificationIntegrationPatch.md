# AzureDevopsNotificationIntegrationPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**Organization** | Pointer to **NullableString** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. Left out, the organization is kept. A new one needs &#x60;personal_access_token&#x60; sent with it. Without one, an integration connected with OAuth answers 422 &#x60;requires_reauthorization&#x60;: authorize it again for the new organization in the app. It can&#39;t be cleared: null answers 422. | [optional] 
**PersonalAccessToken** | Pointer to **NullableString** | A new personal access token, which replaces the integration&#39;s credentials. Printable ASCII characters only, with no spaces. An integration connected with OAuth switches to the token. Left out or null, the credentials are kept. Never returned. | [optional] 

## Methods

### NewAzureDevopsNotificationIntegrationPatch

`func NewAzureDevopsNotificationIntegrationPatch() *AzureDevopsNotificationIntegrationPatch`

NewAzureDevopsNotificationIntegrationPatch instantiates a new AzureDevopsNotificationIntegrationPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsNotificationIntegrationPatchWithDefaults

`func NewAzureDevopsNotificationIntegrationPatchWithDefaults() *AzureDevopsNotificationIntegrationPatch`

NewAzureDevopsNotificationIntegrationPatchWithDefaults instantiates a new AzureDevopsNotificationIntegrationPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AzureDevopsNotificationIntegrationPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AzureDevopsNotificationIntegrationPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AzureDevopsNotificationIntegrationPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AzureDevopsNotificationIntegrationPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *AzureDevopsNotificationIntegrationPatch) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *AzureDevopsNotificationIntegrationPatch) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetOrganization

`func (o *AzureDevopsNotificationIntegrationPatch) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *AzureDevopsNotificationIntegrationPatch) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *AzureDevopsNotificationIntegrationPatch) SetOrganization(v string)`

SetOrganization sets Organization field to given value.

### HasOrganization

`func (o *AzureDevopsNotificationIntegrationPatch) HasOrganization() bool`

HasOrganization returns a boolean if a field has been set.

### SetOrganizationNil

`func (o *AzureDevopsNotificationIntegrationPatch) SetOrganizationNil(b bool)`

 SetOrganizationNil sets the value for Organization to be an explicit nil

### UnsetOrganization
`func (o *AzureDevopsNotificationIntegrationPatch) UnsetOrganization()`

UnsetOrganization ensures that no value is present for Organization, not even an explicit nil
### GetPersonalAccessToken

`func (o *AzureDevopsNotificationIntegrationPatch) GetPersonalAccessToken() string`

GetPersonalAccessToken returns the PersonalAccessToken field if non-nil, zero value otherwise.

### GetPersonalAccessTokenOk

`func (o *AzureDevopsNotificationIntegrationPatch) GetPersonalAccessTokenOk() (*string, bool)`

GetPersonalAccessTokenOk returns a tuple with the PersonalAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAccessToken

`func (o *AzureDevopsNotificationIntegrationPatch) SetPersonalAccessToken(v string)`

SetPersonalAccessToken sets PersonalAccessToken field to given value.

### HasPersonalAccessToken

`func (o *AzureDevopsNotificationIntegrationPatch) HasPersonalAccessToken() bool`

HasPersonalAccessToken returns a boolean if a field has been set.

### SetPersonalAccessTokenNil

`func (o *AzureDevopsNotificationIntegrationPatch) SetPersonalAccessTokenNil(b bool)`

 SetPersonalAccessTokenNil sets the value for PersonalAccessToken to be an explicit nil

### UnsetPersonalAccessToken
`func (o *AzureDevopsNotificationIntegrationPatch) UnsetPersonalAccessToken()`

UnsetPersonalAccessToken ensures that no value is present for PersonalAccessToken, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


