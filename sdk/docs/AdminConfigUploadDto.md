# AdminConfigUploadDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MaxAge** | **int64** | Lifetime of an incomplete upload in seconds | 
**MaxAppendSize** | **NullableInt64** | Maximum content size of a single upload request in bytes | 
**MaxSize** | **NullableInt64** | Maximum upload size in bytes | 
**MinAppendSize** | **NullableInt64** | Minimum content size of a single upload request in bytes | 
**MinSize** | **int64** | Minimum size in bytes of an upload that is not sent in one request | 

## Methods

### NewAdminConfigUploadDto

`func NewAdminConfigUploadDto(maxAge int64, maxAppendSize NullableInt64, maxSize NullableInt64, minAppendSize NullableInt64, minSize int64, ) *AdminConfigUploadDto`

NewAdminConfigUploadDto instantiates a new AdminConfigUploadDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigUploadDtoWithDefaults

`func NewAdminConfigUploadDtoWithDefaults() *AdminConfigUploadDto`

NewAdminConfigUploadDtoWithDefaults instantiates a new AdminConfigUploadDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMaxAge

`func (o *AdminConfigUploadDto) GetMaxAge() int64`

GetMaxAge returns the MaxAge field if non-nil, zero value otherwise.

### GetMaxAgeOk

`func (o *AdminConfigUploadDto) GetMaxAgeOk() (*int64, bool)`

GetMaxAgeOk returns a tuple with the MaxAge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAge

`func (o *AdminConfigUploadDto) SetMaxAge(v int64)`

SetMaxAge sets MaxAge field to given value.


### GetMaxAppendSize

`func (o *AdminConfigUploadDto) GetMaxAppendSize() int64`

GetMaxAppendSize returns the MaxAppendSize field if non-nil, zero value otherwise.

### GetMaxAppendSizeOk

`func (o *AdminConfigUploadDto) GetMaxAppendSizeOk() (*int64, bool)`

GetMaxAppendSizeOk returns a tuple with the MaxAppendSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAppendSize

`func (o *AdminConfigUploadDto) SetMaxAppendSize(v int64)`

SetMaxAppendSize sets MaxAppendSize field to given value.


### SetMaxAppendSizeNil

`func (o *AdminConfigUploadDto) SetMaxAppendSizeNil(b bool)`

 SetMaxAppendSizeNil sets the value for MaxAppendSize to be an explicit nil

### UnsetMaxAppendSize
`func (o *AdminConfigUploadDto) UnsetMaxAppendSize()`

UnsetMaxAppendSize ensures that no value is present for MaxAppendSize, not even an explicit nil
### GetMaxSize

`func (o *AdminConfigUploadDto) GetMaxSize() int64`

GetMaxSize returns the MaxSize field if non-nil, zero value otherwise.

### GetMaxSizeOk

`func (o *AdminConfigUploadDto) GetMaxSizeOk() (*int64, bool)`

GetMaxSizeOk returns a tuple with the MaxSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxSize

`func (o *AdminConfigUploadDto) SetMaxSize(v int64)`

SetMaxSize sets MaxSize field to given value.


### SetMaxSizeNil

`func (o *AdminConfigUploadDto) SetMaxSizeNil(b bool)`

 SetMaxSizeNil sets the value for MaxSize to be an explicit nil

### UnsetMaxSize
`func (o *AdminConfigUploadDto) UnsetMaxSize()`

UnsetMaxSize ensures that no value is present for MaxSize, not even an explicit nil
### GetMinAppendSize

`func (o *AdminConfigUploadDto) GetMinAppendSize() int64`

GetMinAppendSize returns the MinAppendSize field if non-nil, zero value otherwise.

### GetMinAppendSizeOk

`func (o *AdminConfigUploadDto) GetMinAppendSizeOk() (*int64, bool)`

GetMinAppendSizeOk returns a tuple with the MinAppendSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinAppendSize

`func (o *AdminConfigUploadDto) SetMinAppendSize(v int64)`

SetMinAppendSize sets MinAppendSize field to given value.


### SetMinAppendSizeNil

`func (o *AdminConfigUploadDto) SetMinAppendSizeNil(b bool)`

 SetMinAppendSizeNil sets the value for MinAppendSize to be an explicit nil

### UnsetMinAppendSize
`func (o *AdminConfigUploadDto) UnsetMinAppendSize()`

UnsetMinAppendSize ensures that no value is present for MinAppendSize, not even an explicit nil
### GetMinSize

`func (o *AdminConfigUploadDto) GetMinSize() int64`

GetMinSize returns the MinSize field if non-nil, zero value otherwise.

### GetMinSizeOk

`func (o *AdminConfigUploadDto) GetMinSizeOk() (*int64, bool)`

GetMinSizeOk returns a tuple with the MinSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinSize

`func (o *AdminConfigUploadDto) SetMinSize(v int64)`

SetMinSize sets MinSize field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


