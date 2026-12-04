# AzureDevopsCodeRepositoryIntegrationPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. Null clears it. | [optional] 
**PersonalAccessToken** | Pointer to **NullableString** | A new personal access token, which replaces the integration&#39;s credentials. Printable ASCII characters only, with no spaces. An integration connected with OAuth switches to the token. Sending the token it already uses changes nothing. Left out, the credentials are kept. Never returned. | [optional] 

## Methods

### NewAzureDevopsCodeRepositoryIntegrationPatch

`func NewAzureDevopsCodeRepositoryIntegrationPatch() *AzureDevopsCodeRepositoryIntegrationPatch`

NewAzureDevopsCodeRepositoryIntegrationPatch instantiates a new AzureDevopsCodeRepositoryIntegrationPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureDevopsCodeRepositoryIntegrationPatchWithDefaults

`func NewAzureDevopsCodeRepositoryIntegrationPatchWithDefaults() *AzureDevopsCodeRepositoryIntegrationPatch`

NewAzureDevopsCodeRepositoryIntegrationPatchWithDefaults instantiates a new AzureDevopsCodeRepositoryIntegrationPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *AzureDevopsCodeRepositoryIntegrationPatch) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetPersonalAccessToken

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) GetPersonalAccessToken() string`

GetPersonalAccessToken returns the PersonalAccessToken field if non-nil, zero value otherwise.

### GetPersonalAccessTokenOk

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) GetPersonalAccessTokenOk() (*string, bool)`

GetPersonalAccessTokenOk returns a tuple with the PersonalAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAccessToken

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) SetPersonalAccessToken(v string)`

SetPersonalAccessToken sets PersonalAccessToken field to given value.

### HasPersonalAccessToken

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) HasPersonalAccessToken() bool`

HasPersonalAccessToken returns a boolean if a field has been set.

### SetPersonalAccessTokenNil

`func (o *AzureDevopsCodeRepositoryIntegrationPatch) SetPersonalAccessTokenNil(b bool)`

 SetPersonalAccessTokenNil sets the value for PersonalAccessToken to be an explicit nil

### UnsetPersonalAccessToken
`func (o *AzureDevopsCodeRepositoryIntegrationPatch) UnsetPersonalAccessToken()`

UnsetPersonalAccessToken ensures that no value is present for PersonalAccessToken, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


