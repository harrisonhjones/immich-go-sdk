# AdminConfigLibraryDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Scan** | [**AdminConfigLibraryScanDto**](AdminConfigLibraryScanDto.md) |  | 
**Watch** | [**AdminConfigLibraryWatchDto**](AdminConfigLibraryWatchDto.md) |  | 

## Methods

### NewAdminConfigLibraryDto

`func NewAdminConfigLibraryDto(scan AdminConfigLibraryScanDto, watch AdminConfigLibraryWatchDto, ) *AdminConfigLibraryDto`

NewAdminConfigLibraryDto instantiates a new AdminConfigLibraryDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigLibraryDtoWithDefaults

`func NewAdminConfigLibraryDtoWithDefaults() *AdminConfigLibraryDto`

NewAdminConfigLibraryDtoWithDefaults instantiates a new AdminConfigLibraryDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetScan

`func (o *AdminConfigLibraryDto) GetScan() AdminConfigLibraryScanDto`

GetScan returns the Scan field if non-nil, zero value otherwise.

### GetScanOk

`func (o *AdminConfigLibraryDto) GetScanOk() (*AdminConfigLibraryScanDto, bool)`

GetScanOk returns a tuple with the Scan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScan

`func (o *AdminConfigLibraryDto) SetScan(v AdminConfigLibraryScanDto)`

SetScan sets Scan field to given value.


### GetWatch

`func (o *AdminConfigLibraryDto) GetWatch() AdminConfigLibraryWatchDto`

GetWatch returns the Watch field if non-nil, zero value otherwise.

### GetWatchOk

`func (o *AdminConfigLibraryDto) GetWatchOk() (*AdminConfigLibraryWatchDto, bool)`

GetWatchOk returns a tuple with the Watch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWatch

`func (o *AdminConfigLibraryDto) SetWatch(v AdminConfigLibraryWatchDto)`

SetWatch sets Watch field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


