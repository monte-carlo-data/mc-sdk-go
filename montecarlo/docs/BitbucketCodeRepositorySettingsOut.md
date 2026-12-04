# BitbucketCodeRepositorySettingsOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Repositories** | **[]string** | Bitbucket repositories, as &#x60;&lt;workspace&gt;/&lt;repository uuid&gt;&#x60; with the uuid in braces, such as &#x60;acme/{3f1c0d9e-2b74-4856-9a1f-0c2d4e6f8a10}&#x60;. Sorted. | 

## Methods

### NewBitbucketCodeRepositorySettingsOut

`func NewBitbucketCodeRepositorySettingsOut(repositories []string, ) *BitbucketCodeRepositorySettingsOut`

NewBitbucketCodeRepositorySettingsOut instantiates a new BitbucketCodeRepositorySettingsOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBitbucketCodeRepositorySettingsOutWithDefaults

`func NewBitbucketCodeRepositorySettingsOutWithDefaults() *BitbucketCodeRepositorySettingsOut`

NewBitbucketCodeRepositorySettingsOutWithDefaults instantiates a new BitbucketCodeRepositorySettingsOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRepositories

`func (o *BitbucketCodeRepositorySettingsOut) GetRepositories() []string`

GetRepositories returns the Repositories field if non-nil, zero value otherwise.

### GetRepositoriesOk

`func (o *BitbucketCodeRepositorySettingsOut) GetRepositoriesOk() (*[]string, bool)`

GetRepositoriesOk returns a tuple with the Repositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositories

`func (o *BitbucketCodeRepositorySettingsOut) SetRepositories(v []string)`

SetRepositories sets Repositories field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


