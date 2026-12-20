# MemoriesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Duration** | **int64** | Memory duration in seconds | 
**Enabled** | **bool** | Whether memories are enabled | 
**SidebarWeb** | **bool** | Whether memories appear in web sidebar | 

## Methods

### NewMemoriesResponse

`func NewMemoriesResponse(duration int64, enabled bool, sidebarWeb bool, ) *MemoriesResponse`

NewMemoriesResponse instantiates a new MemoriesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMemoriesResponseWithDefaults

`func NewMemoriesResponseWithDefaults() *MemoriesResponse`

NewMemoriesResponseWithDefaults instantiates a new MemoriesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDuration

`func (o *MemoriesResponse) GetDuration() int64`

GetDuration returns the Duration field if non-nil, zero value otherwise.

### GetDurationOk

`func (o *MemoriesResponse) GetDurationOk() (*int64, bool)`

GetDurationOk returns a tuple with the Duration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuration

`func (o *MemoriesResponse) SetDuration(v int64)`

SetDuration sets Duration field to given value.


### GetEnabled

`func (o *MemoriesResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *MemoriesResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *MemoriesResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetSidebarWeb

`func (o *MemoriesResponse) GetSidebarWeb() bool`

GetSidebarWeb returns the SidebarWeb field if non-nil, zero value otherwise.

### GetSidebarWebOk

`func (o *MemoriesResponse) GetSidebarWebOk() (*bool, bool)`

GetSidebarWebOk returns a tuple with the SidebarWeb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSidebarWeb

`func (o *MemoriesResponse) SetSidebarWeb(v bool)`

SetSidebarWeb sets SidebarWeb field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


