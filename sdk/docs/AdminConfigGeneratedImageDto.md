# AdminConfigGeneratedImageDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Effort** | [**ImageEffort**](ImageEffort.md) |  | 
**Format** | [**ImageFormat**](ImageFormat.md) |  | 
**Progressive** | Pointer to **bool** | Progressive | [optional] 
**Quality** | **int32** | Quality | 
**Size** | **int64** | Size | 

## Methods

### NewAdminConfigGeneratedImageDto

`func NewAdminConfigGeneratedImageDto(effort ImageEffort, format ImageFormat, quality int32, size int64, ) *AdminConfigGeneratedImageDto`

NewAdminConfigGeneratedImageDto instantiates a new AdminConfigGeneratedImageDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigGeneratedImageDtoWithDefaults

`func NewAdminConfigGeneratedImageDtoWithDefaults() *AdminConfigGeneratedImageDto`

NewAdminConfigGeneratedImageDtoWithDefaults instantiates a new AdminConfigGeneratedImageDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEffort

`func (o *AdminConfigGeneratedImageDto) GetEffort() ImageEffort`

GetEffort returns the Effort field if non-nil, zero value otherwise.

### GetEffortOk

`func (o *AdminConfigGeneratedImageDto) GetEffortOk() (*ImageEffort, bool)`

GetEffortOk returns a tuple with the Effort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffort

`func (o *AdminConfigGeneratedImageDto) SetEffort(v ImageEffort)`

SetEffort sets Effort field to given value.


### GetFormat

`func (o *AdminConfigGeneratedImageDto) GetFormat() ImageFormat`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *AdminConfigGeneratedImageDto) GetFormatOk() (*ImageFormat, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *AdminConfigGeneratedImageDto) SetFormat(v ImageFormat)`

SetFormat sets Format field to given value.


### GetProgressive

`func (o *AdminConfigGeneratedImageDto) GetProgressive() bool`

GetProgressive returns the Progressive field if non-nil, zero value otherwise.

### GetProgressiveOk

`func (o *AdminConfigGeneratedImageDto) GetProgressiveOk() (*bool, bool)`

GetProgressiveOk returns a tuple with the Progressive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgressive

`func (o *AdminConfigGeneratedImageDto) SetProgressive(v bool)`

SetProgressive sets Progressive field to given value.

### HasProgressive

`func (o *AdminConfigGeneratedImageDto) HasProgressive() bool`

HasProgressive returns a boolean if a field has been set.

### GetQuality

`func (o *AdminConfigGeneratedImageDto) GetQuality() int32`

GetQuality returns the Quality field if non-nil, zero value otherwise.

### GetQualityOk

`func (o *AdminConfigGeneratedImageDto) GetQualityOk() (*int32, bool)`

GetQualityOk returns a tuple with the Quality field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuality

`func (o *AdminConfigGeneratedImageDto) SetQuality(v int32)`

SetQuality sets Quality field to given value.


### GetSize

`func (o *AdminConfigGeneratedImageDto) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *AdminConfigGeneratedImageDto) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *AdminConfigGeneratedImageDto) SetSize(v int64)`

SetSize sets Size field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


