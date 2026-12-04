# BitbucketCodeRepositorySettingsPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Repositories** | Pointer to **[]string** | Bitbucket repositories, as &#x60;&lt;workspace&gt;/&lt;repository uuid&gt;&#x60; with the uuid in braces, such as &#x60;acme/{3f1c0d9e-2b74-4856-9a1f-0c2d4e6f8a10}&#x60;. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. Bitbucket must show the integration each repository and its workspace. | [optional] 

## Methods

### NewBitbucketCodeRepositorySettingsPatch

`func NewBitbucketCodeRepositorySettingsPatch() *BitbucketCodeRepositorySettingsPatch`

NewBitbucketCodeRepositorySettingsPatch instantiates a new BitbucketCodeRepositorySettingsPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBitbucketCodeRepositorySettingsPatchWithDefaults

`func NewBitbucketCodeRepositorySettingsPatchWithDefaults() *BitbucketCodeRepositorySettingsPatch`

NewBitbucketCodeRepositorySettingsPatchWithDefaults instantiates a new BitbucketCodeRepositorySettingsPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRepositories

`func (o *BitbucketCodeRepositorySettingsPatch) GetRepositories() []string`

GetRepositories returns the Repositories field if non-nil, zero value otherwise.

### GetRepositoriesOk

`func (o *BitbucketCodeRepositorySettingsPatch) GetRepositoriesOk() (*[]string, bool)`

GetRepositoriesOk returns a tuple with the Repositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositories

`func (o *BitbucketCodeRepositorySettingsPatch) SetRepositories(v []string)`

SetRepositories sets Repositories field to given value.

### HasRepositories

`func (o *BitbucketCodeRepositorySettingsPatch) HasRepositories() bool`

HasRepositories returns a boolean if a field has been set.

### SetRepositoriesNil

`func (o *BitbucketCodeRepositorySettingsPatch) SetRepositoriesNil(b bool)`

 SetRepositoriesNil sets the value for Repositories to be an explicit nil

### UnsetRepositories
`func (o *BitbucketCodeRepositorySettingsPatch) UnsetRepositories()`

UnsetRepositories ensures that no value is present for Repositories, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


