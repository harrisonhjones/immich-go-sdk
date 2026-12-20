# PeopleResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Whether people are enabled | 
**MinimumFaces** | Pointer to **int64** | People face threshold | [optional] 
**SidebarWeb** | **bool** | Whether people appear in web sidebar | 
**UpdateStrategy** | [**PersonUpdateStrategy**](PersonUpdateStrategy.md) |  | 

## Methods

### NewPeopleResponse

`func NewPeopleResponse(enabled bool, sidebarWeb bool, updateStrategy PersonUpdateStrategy, ) *PeopleResponse`

NewPeopleResponse instantiates a new PeopleResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPeopleResponseWithDefaults

`func NewPeopleResponseWithDefaults() *PeopleResponse`

NewPeopleResponseWithDefaults instantiates a new PeopleResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *PeopleResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *PeopleResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *PeopleResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetMinimumFaces

`func (o *PeopleResponse) GetMinimumFaces() int64`

GetMinimumFaces returns the MinimumFaces field if non-nil, zero value otherwise.

### GetMinimumFacesOk

`func (o *PeopleResponse) GetMinimumFacesOk() (*int64, bool)`

GetMinimumFacesOk returns a tuple with the MinimumFaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimumFaces

`func (o *PeopleResponse) SetMinimumFaces(v int64)`

SetMinimumFaces sets MinimumFaces field to given value.

### HasMinimumFaces

`func (o *PeopleResponse) HasMinimumFaces() bool`

HasMinimumFaces returns a boolean if a field has been set.

### GetSidebarWeb

`func (o *PeopleResponse) GetSidebarWeb() bool`

GetSidebarWeb returns the SidebarWeb field if non-nil, zero value otherwise.

### GetSidebarWebOk

`func (o *PeopleResponse) GetSidebarWebOk() (*bool, bool)`

GetSidebarWebOk returns a tuple with the SidebarWeb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSidebarWeb

`func (o *PeopleResponse) SetSidebarWeb(v bool)`

SetSidebarWeb sets SidebarWeb field to given value.


### GetUpdateStrategy

`func (o *PeopleResponse) GetUpdateStrategy() PersonUpdateStrategy`

GetUpdateStrategy returns the UpdateStrategy field if non-nil, zero value otherwise.

### GetUpdateStrategyOk

`func (o *PeopleResponse) GetUpdateStrategyOk() (*PersonUpdateStrategy, bool)`

GetUpdateStrategyOk returns a tuple with the UpdateStrategy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdateStrategy

`func (o *PeopleResponse) SetUpdateStrategy(v PersonUpdateStrategy)`

SetUpdateStrategy sets UpdateStrategy field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


