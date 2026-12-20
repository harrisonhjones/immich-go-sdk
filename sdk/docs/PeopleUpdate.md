# PeopleUpdate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | Whether people are enabled | [optional] 
**MinimumFaces** | Pointer to **int64** | People face threshold | [optional] 
**SidebarWeb** | Pointer to **bool** | Whether people appear in web sidebar | [optional] 
**UpdateStrategy** | Pointer to [**PersonUpdateStrategy**](PersonUpdateStrategy.md) |  | [optional] 

## Methods

### NewPeopleUpdate

`func NewPeopleUpdate() *PeopleUpdate`

NewPeopleUpdate instantiates a new PeopleUpdate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPeopleUpdateWithDefaults

`func NewPeopleUpdateWithDefaults() *PeopleUpdate`

NewPeopleUpdateWithDefaults instantiates a new PeopleUpdate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *PeopleUpdate) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *PeopleUpdate) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *PeopleUpdate) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *PeopleUpdate) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetMinimumFaces

`func (o *PeopleUpdate) GetMinimumFaces() int64`

GetMinimumFaces returns the MinimumFaces field if non-nil, zero value otherwise.

### GetMinimumFacesOk

`func (o *PeopleUpdate) GetMinimumFacesOk() (*int64, bool)`

GetMinimumFacesOk returns a tuple with the MinimumFaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimumFaces

`func (o *PeopleUpdate) SetMinimumFaces(v int64)`

SetMinimumFaces sets MinimumFaces field to given value.

### HasMinimumFaces

`func (o *PeopleUpdate) HasMinimumFaces() bool`

HasMinimumFaces returns a boolean if a field has been set.

### GetSidebarWeb

`func (o *PeopleUpdate) GetSidebarWeb() bool`

GetSidebarWeb returns the SidebarWeb field if non-nil, zero value otherwise.

### GetSidebarWebOk

`func (o *PeopleUpdate) GetSidebarWebOk() (*bool, bool)`

GetSidebarWebOk returns a tuple with the SidebarWeb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSidebarWeb

`func (o *PeopleUpdate) SetSidebarWeb(v bool)`

SetSidebarWeb sets SidebarWeb field to given value.

### HasSidebarWeb

`func (o *PeopleUpdate) HasSidebarWeb() bool`

HasSidebarWeb returns a boolean if a field has been set.

### GetUpdateStrategy

`func (o *PeopleUpdate) GetUpdateStrategy() PersonUpdateStrategy`

GetUpdateStrategy returns the UpdateStrategy field if non-nil, zero value otherwise.

### GetUpdateStrategyOk

`func (o *PeopleUpdate) GetUpdateStrategyOk() (*PersonUpdateStrategy, bool)`

GetUpdateStrategyOk returns a tuple with the UpdateStrategy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdateStrategy

`func (o *PeopleUpdate) SetUpdateStrategy(v PersonUpdateStrategy)`

SetUpdateStrategy sets UpdateStrategy field to given value.

### HasUpdateStrategy

`func (o *PeopleUpdate) HasUpdateStrategy() bool`

HasUpdateStrategy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


