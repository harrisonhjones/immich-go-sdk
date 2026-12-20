# AdminConfigImageDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Colorspace** | [**Colorspace**](Colorspace.md) |  | 
**ExtractEmbedded** | **bool** | Extract embedded | 
**Fullsize** | [**AdminConfigGeneratedFullsizeImageDto**](AdminConfigGeneratedFullsizeImageDto.md) |  | 
**Preview** | [**AdminConfigGeneratedImageDto**](AdminConfigGeneratedImageDto.md) |  | 
**Thumbnail** | [**AdminConfigGeneratedImageDto**](AdminConfigGeneratedImageDto.md) |  | 

## Methods

### NewAdminConfigImageDto

`func NewAdminConfigImageDto(colorspace Colorspace, extractEmbedded bool, fullsize AdminConfigGeneratedFullsizeImageDto, preview AdminConfigGeneratedImageDto, thumbnail AdminConfigGeneratedImageDto, ) *AdminConfigImageDto`

NewAdminConfigImageDto instantiates a new AdminConfigImageDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigImageDtoWithDefaults

`func NewAdminConfigImageDtoWithDefaults() *AdminConfigImageDto`

NewAdminConfigImageDtoWithDefaults instantiates a new AdminConfigImageDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetColorspace

`func (o *AdminConfigImageDto) GetColorspace() Colorspace`

GetColorspace returns the Colorspace field if non-nil, zero value otherwise.

### GetColorspaceOk

`func (o *AdminConfigImageDto) GetColorspaceOk() (*Colorspace, bool)`

GetColorspaceOk returns a tuple with the Colorspace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColorspace

`func (o *AdminConfigImageDto) SetColorspace(v Colorspace)`

SetColorspace sets Colorspace field to given value.


### GetExtractEmbedded

`func (o *AdminConfigImageDto) GetExtractEmbedded() bool`

GetExtractEmbedded returns the ExtractEmbedded field if non-nil, zero value otherwise.

### GetExtractEmbeddedOk

`func (o *AdminConfigImageDto) GetExtractEmbeddedOk() (*bool, bool)`

GetExtractEmbeddedOk returns a tuple with the ExtractEmbedded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtractEmbedded

`func (o *AdminConfigImageDto) SetExtractEmbedded(v bool)`

SetExtractEmbedded sets ExtractEmbedded field to given value.


### GetFullsize

`func (o *AdminConfigImageDto) GetFullsize() AdminConfigGeneratedFullsizeImageDto`

GetFullsize returns the Fullsize field if non-nil, zero value otherwise.

### GetFullsizeOk

`func (o *AdminConfigImageDto) GetFullsizeOk() (*AdminConfigGeneratedFullsizeImageDto, bool)`

GetFullsizeOk returns a tuple with the Fullsize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFullsize

`func (o *AdminConfigImageDto) SetFullsize(v AdminConfigGeneratedFullsizeImageDto)`

SetFullsize sets Fullsize field to given value.


### GetPreview

`func (o *AdminConfigImageDto) GetPreview() AdminConfigGeneratedImageDto`

GetPreview returns the Preview field if non-nil, zero value otherwise.

### GetPreviewOk

`func (o *AdminConfigImageDto) GetPreviewOk() (*AdminConfigGeneratedImageDto, bool)`

GetPreviewOk returns a tuple with the Preview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreview

`func (o *AdminConfigImageDto) SetPreview(v AdminConfigGeneratedImageDto)`

SetPreview sets Preview field to given value.


### GetThumbnail

`func (o *AdminConfigImageDto) GetThumbnail() AdminConfigGeneratedImageDto`

GetThumbnail returns the Thumbnail field if non-nil, zero value otherwise.

### GetThumbnailOk

`func (o *AdminConfigImageDto) GetThumbnailOk() (*AdminConfigGeneratedImageDto, bool)`

GetThumbnailOk returns a tuple with the Thumbnail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnail

`func (o *AdminConfigImageDto) SetThumbnail(v AdminConfigGeneratedImageDto)`

SetThumbnail sets Thumbnail field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


