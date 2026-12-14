# GcpCollectionAgentOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the collection agent. | 
**Name** | Pointer to **NullableString** | Display name of the collection agent. Null when it has no name. | [optional] 
**DeploymentId** | **string** | Identifier of the deployment this collection agent runs on. | 
**AuthenticationType** | [**NullableAuthenticationType**](AuthenticationType.md) | How Monte Carlo authenticates when it calls the collection agent. Null for an agent that connects out instead, such as a generic one. | 
**Enabled** | **bool** | Whether Monte Carlo is using this collection agent. An agent Monte Carlo has not validated is not enabled, either because it has not been registered yet or because validation failed. | 
**CreatedTime** | Pointer to **NullableTime** | When the collection agent was created. That is when its deployment was provisioned, which is before you register the agent. | [optional] 
**LastUpdatedTime** | Pointer to **NullableTime** | When the collection agent was last changed. Registering it, renaming it, changing how Monte Carlo reaches it, and Monte Carlo picking up a new image version all update this. Null until any of those has happened. | [optional] 
**ImageBuild** | Pointer to **NullableString** | Build of the image the collection agent is running. Null until Monte Carlo has contacted the agent. | [optional] 
**ImageVersion** | Pointer to **NullableString** | Version of the image the collection agent is running. Null until Monte Carlo has contacted the agent. | [optional] 
**IsRemoteUpgradeable** | **bool** | Whether Monte Carlo can update the collection agent&#39;s image for you. | 
**CustomBuild** | **bool** | Whether the collection agent runs a custom image, built with only some integrations. Monte Carlo cannot update a custom image for you: build a new one and redeploy it. | 
**CustomBuildIntegrations** | **[]string** | Integrations the collection agent&#39;s custom image was built with, as the agent reports them. Empty for a full image. | 
**CloudRunUrl** | **string** | URL of the Cloud Run service Monte Carlo calls. Empty until the agent has been registered. | 

## Methods

### NewGcpCollectionAgentOut

`func NewGcpCollectionAgentOut(id string, deploymentId string, authenticationType NullableAuthenticationType, enabled bool, isRemoteUpgradeable bool, customBuild bool, customBuildIntegrations []string, cloudRunUrl string, ) *GcpCollectionAgentOut`

NewGcpCollectionAgentOut instantiates a new GcpCollectionAgentOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGcpCollectionAgentOutWithDefaults

`func NewGcpCollectionAgentOutWithDefaults() *GcpCollectionAgentOut`

NewGcpCollectionAgentOutWithDefaults instantiates a new GcpCollectionAgentOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GcpCollectionAgentOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GcpCollectionAgentOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GcpCollectionAgentOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *GcpCollectionAgentOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GcpCollectionAgentOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GcpCollectionAgentOut) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GcpCollectionAgentOut) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *GcpCollectionAgentOut) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *GcpCollectionAgentOut) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetDeploymentId

`func (o *GcpCollectionAgentOut) GetDeploymentId() string`

GetDeploymentId returns the DeploymentId field if non-nil, zero value otherwise.

### GetDeploymentIdOk

`func (o *GcpCollectionAgentOut) GetDeploymentIdOk() (*string, bool)`

GetDeploymentIdOk returns a tuple with the DeploymentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentId

`func (o *GcpCollectionAgentOut) SetDeploymentId(v string)`

SetDeploymentId sets DeploymentId field to given value.


### GetAuthenticationType

`func (o *GcpCollectionAgentOut) GetAuthenticationType() AuthenticationType`

GetAuthenticationType returns the AuthenticationType field if non-nil, zero value otherwise.

### GetAuthenticationTypeOk

`func (o *GcpCollectionAgentOut) GetAuthenticationTypeOk() (*AuthenticationType, bool)`

GetAuthenticationTypeOk returns a tuple with the AuthenticationType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthenticationType

`func (o *GcpCollectionAgentOut) SetAuthenticationType(v AuthenticationType)`

SetAuthenticationType sets AuthenticationType field to given value.


### SetAuthenticationTypeNil

`func (o *GcpCollectionAgentOut) SetAuthenticationTypeNil(b bool)`

 SetAuthenticationTypeNil sets the value for AuthenticationType to be an explicit nil

### UnsetAuthenticationType
`func (o *GcpCollectionAgentOut) UnsetAuthenticationType()`

UnsetAuthenticationType ensures that no value is present for AuthenticationType, not even an explicit nil
### GetEnabled

`func (o *GcpCollectionAgentOut) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *GcpCollectionAgentOut) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *GcpCollectionAgentOut) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetCreatedTime

`func (o *GcpCollectionAgentOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *GcpCollectionAgentOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *GcpCollectionAgentOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.

### HasCreatedTime

`func (o *GcpCollectionAgentOut) HasCreatedTime() bool`

HasCreatedTime returns a boolean if a field has been set.

### SetCreatedTimeNil

`func (o *GcpCollectionAgentOut) SetCreatedTimeNil(b bool)`

 SetCreatedTimeNil sets the value for CreatedTime to be an explicit nil

### UnsetCreatedTime
`func (o *GcpCollectionAgentOut) UnsetCreatedTime()`

UnsetCreatedTime ensures that no value is present for CreatedTime, not even an explicit nil
### GetLastUpdatedTime

`func (o *GcpCollectionAgentOut) GetLastUpdatedTime() time.Time`

GetLastUpdatedTime returns the LastUpdatedTime field if non-nil, zero value otherwise.

### GetLastUpdatedTimeOk

`func (o *GcpCollectionAgentOut) GetLastUpdatedTimeOk() (*time.Time, bool)`

GetLastUpdatedTimeOk returns a tuple with the LastUpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdatedTime

`func (o *GcpCollectionAgentOut) SetLastUpdatedTime(v time.Time)`

SetLastUpdatedTime sets LastUpdatedTime field to given value.

### HasLastUpdatedTime

`func (o *GcpCollectionAgentOut) HasLastUpdatedTime() bool`

HasLastUpdatedTime returns a boolean if a field has been set.

### SetLastUpdatedTimeNil

`func (o *GcpCollectionAgentOut) SetLastUpdatedTimeNil(b bool)`

 SetLastUpdatedTimeNil sets the value for LastUpdatedTime to be an explicit nil

### UnsetLastUpdatedTime
`func (o *GcpCollectionAgentOut) UnsetLastUpdatedTime()`

UnsetLastUpdatedTime ensures that no value is present for LastUpdatedTime, not even an explicit nil
### GetImageBuild

`func (o *GcpCollectionAgentOut) GetImageBuild() string`

GetImageBuild returns the ImageBuild field if non-nil, zero value otherwise.

### GetImageBuildOk

`func (o *GcpCollectionAgentOut) GetImageBuildOk() (*string, bool)`

GetImageBuildOk returns a tuple with the ImageBuild field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageBuild

`func (o *GcpCollectionAgentOut) SetImageBuild(v string)`

SetImageBuild sets ImageBuild field to given value.

### HasImageBuild

`func (o *GcpCollectionAgentOut) HasImageBuild() bool`

HasImageBuild returns a boolean if a field has been set.

### SetImageBuildNil

`func (o *GcpCollectionAgentOut) SetImageBuildNil(b bool)`

 SetImageBuildNil sets the value for ImageBuild to be an explicit nil

### UnsetImageBuild
`func (o *GcpCollectionAgentOut) UnsetImageBuild()`

UnsetImageBuild ensures that no value is present for ImageBuild, not even an explicit nil
### GetImageVersion

`func (o *GcpCollectionAgentOut) GetImageVersion() string`

GetImageVersion returns the ImageVersion field if non-nil, zero value otherwise.

### GetImageVersionOk

`func (o *GcpCollectionAgentOut) GetImageVersionOk() (*string, bool)`

GetImageVersionOk returns a tuple with the ImageVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageVersion

`func (o *GcpCollectionAgentOut) SetImageVersion(v string)`

SetImageVersion sets ImageVersion field to given value.

### HasImageVersion

`func (o *GcpCollectionAgentOut) HasImageVersion() bool`

HasImageVersion returns a boolean if a field has been set.

### SetImageVersionNil

`func (o *GcpCollectionAgentOut) SetImageVersionNil(b bool)`

 SetImageVersionNil sets the value for ImageVersion to be an explicit nil

### UnsetImageVersion
`func (o *GcpCollectionAgentOut) UnsetImageVersion()`

UnsetImageVersion ensures that no value is present for ImageVersion, not even an explicit nil
### GetIsRemoteUpgradeable

`func (o *GcpCollectionAgentOut) GetIsRemoteUpgradeable() bool`

GetIsRemoteUpgradeable returns the IsRemoteUpgradeable field if non-nil, zero value otherwise.

### GetIsRemoteUpgradeableOk

`func (o *GcpCollectionAgentOut) GetIsRemoteUpgradeableOk() (*bool, bool)`

GetIsRemoteUpgradeableOk returns a tuple with the IsRemoteUpgradeable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRemoteUpgradeable

`func (o *GcpCollectionAgentOut) SetIsRemoteUpgradeable(v bool)`

SetIsRemoteUpgradeable sets IsRemoteUpgradeable field to given value.


### GetCustomBuild

`func (o *GcpCollectionAgentOut) GetCustomBuild() bool`

GetCustomBuild returns the CustomBuild field if non-nil, zero value otherwise.

### GetCustomBuildOk

`func (o *GcpCollectionAgentOut) GetCustomBuildOk() (*bool, bool)`

GetCustomBuildOk returns a tuple with the CustomBuild field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomBuild

`func (o *GcpCollectionAgentOut) SetCustomBuild(v bool)`

SetCustomBuild sets CustomBuild field to given value.


### GetCustomBuildIntegrations

`func (o *GcpCollectionAgentOut) GetCustomBuildIntegrations() []string`

GetCustomBuildIntegrations returns the CustomBuildIntegrations field if non-nil, zero value otherwise.

### GetCustomBuildIntegrationsOk

`func (o *GcpCollectionAgentOut) GetCustomBuildIntegrationsOk() (*[]string, bool)`

GetCustomBuildIntegrationsOk returns a tuple with the CustomBuildIntegrations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomBuildIntegrations

`func (o *GcpCollectionAgentOut) SetCustomBuildIntegrations(v []string)`

SetCustomBuildIntegrations sets CustomBuildIntegrations field to given value.


### GetCloudRunUrl

`func (o *GcpCollectionAgentOut) GetCloudRunUrl() string`

GetCloudRunUrl returns the CloudRunUrl field if non-nil, zero value otherwise.

### GetCloudRunUrlOk

`func (o *GcpCollectionAgentOut) GetCloudRunUrlOk() (*string, bool)`

GetCloudRunUrlOk returns a tuple with the CloudRunUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudRunUrl

`func (o *GcpCollectionAgentOut) SetCloudRunUrl(v string)`

SetCloudRunUrl sets CloudRunUrl field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


