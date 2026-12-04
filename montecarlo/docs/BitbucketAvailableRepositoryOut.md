# BitbucketAvailableRepositoryOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Repository** | **string** | The repository as &#x60;&lt;workspace&gt;/&lt;repository uuid&gt;&#x60;, the form the settings&#39; &#x60;repositories&#x60; take. | 
**Slug** | **string** | The repository&#39;s slug, as in its Bitbucket address. | 
**Name** | **string** | The repository&#39;s name. | 
**Selected** | **bool** | Whether the repository is in the settings&#39; &#x60;repositories&#x60;. | 

## Methods

### NewBitbucketAvailableRepositoryOut

`func NewBitbucketAvailableRepositoryOut(repository string, slug string, name string, selected bool, ) *BitbucketAvailableRepositoryOut`

NewBitbucketAvailableRepositoryOut instantiates a new BitbucketAvailableRepositoryOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBitbucketAvailableRepositoryOutWithDefaults

`func NewBitbucketAvailableRepositoryOutWithDefaults() *BitbucketAvailableRepositoryOut`

NewBitbucketAvailableRepositoryOutWithDefaults instantiates a new BitbucketAvailableRepositoryOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRepository

`func (o *BitbucketAvailableRepositoryOut) GetRepository() string`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *BitbucketAvailableRepositoryOut) GetRepositoryOk() (*string, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *BitbucketAvailableRepositoryOut) SetRepository(v string)`

SetRepository sets Repository field to given value.


### GetSlug

`func (o *BitbucketAvailableRepositoryOut) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *BitbucketAvailableRepositoryOut) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *BitbucketAvailableRepositoryOut) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetName

`func (o *BitbucketAvailableRepositoryOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BitbucketAvailableRepositoryOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BitbucketAvailableRepositoryOut) SetName(v string)`

SetName sets Name field to given value.


### GetSelected

`func (o *BitbucketAvailableRepositoryOut) GetSelected() bool`

GetSelected returns the Selected field if non-nil, zero value otherwise.

### GetSelectedOk

`func (o *BitbucketAvailableRepositoryOut) GetSelectedOk() (*bool, bool)`

GetSelectedOk returns a tuple with the Selected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelected

`func (o *BitbucketAvailableRepositoryOut) SetSelected(v bool)`

SetSelected sets Selected field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


