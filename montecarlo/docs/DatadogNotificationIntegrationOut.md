# DatadogNotificationIntegrationOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the integration. | 
**Name** | **string** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**Site** | **string** | Your Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;datadoghq.eu&#x60; or &#x60;us5.datadoghq.com&#x60;. | 
**DefaultIncidentFields** | **NullableString** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Null when none are set. | 
**DefaultIncidentTypeId** | **NullableString** | The id of the Datadog incident type Monte Carlo gives the incidents it creates. Null uses Datadog&#39;s default type. | 
**CreatedBy** | **NullableString** | Email of the person who added the integration. Null when unknown. | 
**CreatedTime** | **time.Time** | When the integration was added. | 
**UpdatedBy** | **NullableString** | Email of the person who last changed the integration. Null when unknown. | 
**UpdatedTime** | **time.Time** | When Monte Carlo last updated the integration&#39;s record. | 

## Methods

### NewDatadogNotificationIntegrationOut

`func NewDatadogNotificationIntegrationOut(id string, name string, site string, defaultIncidentFields NullableString, defaultIncidentTypeId NullableString, createdBy NullableString, createdTime time.Time, updatedBy NullableString, updatedTime time.Time, ) *DatadogNotificationIntegrationOut`

NewDatadogNotificationIntegrationOut instantiates a new DatadogNotificationIntegrationOut object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDatadogNotificationIntegrationOutWithDefaults

`func NewDatadogNotificationIntegrationOutWithDefaults() *DatadogNotificationIntegrationOut`

NewDatadogNotificationIntegrationOutWithDefaults instantiates a new DatadogNotificationIntegrationOut object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *DatadogNotificationIntegrationOut) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *DatadogNotificationIntegrationOut) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *DatadogNotificationIntegrationOut) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *DatadogNotificationIntegrationOut) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DatadogNotificationIntegrationOut) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DatadogNotificationIntegrationOut) SetName(v string)`

SetName sets Name field to given value.


### GetSite

`func (o *DatadogNotificationIntegrationOut) GetSite() string`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *DatadogNotificationIntegrationOut) GetSiteOk() (*string, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *DatadogNotificationIntegrationOut) SetSite(v string)`

SetSite sets Site field to given value.


### GetDefaultIncidentFields

`func (o *DatadogNotificationIntegrationOut) GetDefaultIncidentFields() string`

GetDefaultIncidentFields returns the DefaultIncidentFields field if non-nil, zero value otherwise.

### GetDefaultIncidentFieldsOk

`func (o *DatadogNotificationIntegrationOut) GetDefaultIncidentFieldsOk() (*string, bool)`

GetDefaultIncidentFieldsOk returns a tuple with the DefaultIncidentFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentFields

`func (o *DatadogNotificationIntegrationOut) SetDefaultIncidentFields(v string)`

SetDefaultIncidentFields sets DefaultIncidentFields field to given value.


### SetDefaultIncidentFieldsNil

`func (o *DatadogNotificationIntegrationOut) SetDefaultIncidentFieldsNil(b bool)`

 SetDefaultIncidentFieldsNil sets the value for DefaultIncidentFields to be an explicit nil

### UnsetDefaultIncidentFields
`func (o *DatadogNotificationIntegrationOut) UnsetDefaultIncidentFields()`

UnsetDefaultIncidentFields ensures that no value is present for DefaultIncidentFields, not even an explicit nil
### GetDefaultIncidentTypeId

`func (o *DatadogNotificationIntegrationOut) GetDefaultIncidentTypeId() string`

GetDefaultIncidentTypeId returns the DefaultIncidentTypeId field if non-nil, zero value otherwise.

### GetDefaultIncidentTypeIdOk

`func (o *DatadogNotificationIntegrationOut) GetDefaultIncidentTypeIdOk() (*string, bool)`

GetDefaultIncidentTypeIdOk returns a tuple with the DefaultIncidentTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultIncidentTypeId

`func (o *DatadogNotificationIntegrationOut) SetDefaultIncidentTypeId(v string)`

SetDefaultIncidentTypeId sets DefaultIncidentTypeId field to given value.


### SetDefaultIncidentTypeIdNil

`func (o *DatadogNotificationIntegrationOut) SetDefaultIncidentTypeIdNil(b bool)`

 SetDefaultIncidentTypeIdNil sets the value for DefaultIncidentTypeId to be an explicit nil

### UnsetDefaultIncidentTypeId
`func (o *DatadogNotificationIntegrationOut) UnsetDefaultIncidentTypeId()`

UnsetDefaultIncidentTypeId ensures that no value is present for DefaultIncidentTypeId, not even an explicit nil
### GetCreatedBy

`func (o *DatadogNotificationIntegrationOut) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *DatadogNotificationIntegrationOut) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *DatadogNotificationIntegrationOut) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *DatadogNotificationIntegrationOut) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *DatadogNotificationIntegrationOut) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedTime

`func (o *DatadogNotificationIntegrationOut) GetCreatedTime() time.Time`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *DatadogNotificationIntegrationOut) GetCreatedTimeOk() (*time.Time, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *DatadogNotificationIntegrationOut) SetCreatedTime(v time.Time)`

SetCreatedTime sets CreatedTime field to given value.


### GetUpdatedBy

`func (o *DatadogNotificationIntegrationOut) GetUpdatedBy() string`

GetUpdatedBy returns the UpdatedBy field if non-nil, zero value otherwise.

### GetUpdatedByOk

`func (o *DatadogNotificationIntegrationOut) GetUpdatedByOk() (*string, bool)`

GetUpdatedByOk returns a tuple with the UpdatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedBy

`func (o *DatadogNotificationIntegrationOut) SetUpdatedBy(v string)`

SetUpdatedBy sets UpdatedBy field to given value.


### SetUpdatedByNil

`func (o *DatadogNotificationIntegrationOut) SetUpdatedByNil(b bool)`

 SetUpdatedByNil sets the value for UpdatedBy to be an explicit nil

### UnsetUpdatedBy
`func (o *DatadogNotificationIntegrationOut) UnsetUpdatedBy()`

UnsetUpdatedBy ensures that no value is present for UpdatedBy, not even an explicit nil
### GetUpdatedTime

`func (o *DatadogNotificationIntegrationOut) GetUpdatedTime() time.Time`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *DatadogNotificationIntegrationOut) GetUpdatedTimeOk() (*time.Time, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *DatadogNotificationIntegrationOut) SetUpdatedTime(v time.Time)`

SetUpdatedTime sets UpdatedTime field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


