# AssetFileResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **time.Time** | Creation date | 
**Id** | **string** | Asset file ID | 
**IsEdited** | **bool** | The file was generated from an edit | 
**IsProgressive** | **bool** | The file is a progressively encoded JPEG | 
**IsTransparent** | **bool** | The file is transparent | 
**Path** | **string** | File path | 
**Type** | [**AssetFileType**](AssetFileType.md) |  | 
**UpdatedAt** | **time.Time** | Update date | 

## Methods

### NewAssetFileResponseDto

`func NewAssetFileResponseDto(createdAt time.Time, id string, isEdited bool, isProgressive bool, isTransparent bool, path string, type_ AssetFileType, updatedAt time.Time, ) *AssetFileResponseDto`

NewAssetFileResponseDto instantiates a new AssetFileResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAssetFileResponseDtoWithDefaults

`func NewAssetFileResponseDtoWithDefaults() *AssetFileResponseDto`

NewAssetFileResponseDtoWithDefaults instantiates a new AssetFileResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreatedAt

`func (o *AssetFileResponseDto) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AssetFileResponseDto) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AssetFileResponseDto) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetId

`func (o *AssetFileResponseDto) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AssetFileResponseDto) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AssetFileResponseDto) SetId(v string)`

SetId sets Id field to given value.


### GetIsEdited

`func (o *AssetFileResponseDto) GetIsEdited() bool`

GetIsEdited returns the IsEdited field if non-nil, zero value otherwise.

### GetIsEditedOk

`func (o *AssetFileResponseDto) GetIsEditedOk() (*bool, bool)`

GetIsEditedOk returns a tuple with the IsEdited field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsEdited

`func (o *AssetFileResponseDto) SetIsEdited(v bool)`

SetIsEdited sets IsEdited field to given value.


### GetIsProgressive

`func (o *AssetFileResponseDto) GetIsProgressive() bool`

GetIsProgressive returns the IsProgressive field if non-nil, zero value otherwise.

### GetIsProgressiveOk

`func (o *AssetFileResponseDto) GetIsProgressiveOk() (*bool, bool)`

GetIsProgressiveOk returns a tuple with the IsProgressive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsProgressive

`func (o *AssetFileResponseDto) SetIsProgressive(v bool)`

SetIsProgressive sets IsProgressive field to given value.


### GetIsTransparent

`func (o *AssetFileResponseDto) GetIsTransparent() bool`

GetIsTransparent returns the IsTransparent field if non-nil, zero value otherwise.

### GetIsTransparentOk

`func (o *AssetFileResponseDto) GetIsTransparentOk() (*bool, bool)`

GetIsTransparentOk returns a tuple with the IsTransparent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsTransparent

`func (o *AssetFileResponseDto) SetIsTransparent(v bool)`

SetIsTransparent sets IsTransparent field to given value.


### GetPath

`func (o *AssetFileResponseDto) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *AssetFileResponseDto) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *AssetFileResponseDto) SetPath(v string)`

SetPath sets Path field to given value.


### GetType

`func (o *AssetFileResponseDto) GetType() AssetFileType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AssetFileResponseDto) GetTypeOk() (*AssetFileType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AssetFileResponseDto) SetType(v AssetFileType)`

SetType sets Type field to given value.


### GetUpdatedAt

`func (o *AssetFileResponseDto) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *AssetFileResponseDto) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *AssetFileResponseDto) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


