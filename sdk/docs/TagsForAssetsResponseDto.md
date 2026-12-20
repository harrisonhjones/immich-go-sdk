# TagsForAssetsResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssetIds** | Pointer to **[]string** | Asset IDs associated with the tag | [optional] 
**TagId** | **string** | Tag ID | 

## Methods

### NewTagsForAssetsResponseDto

`func NewTagsForAssetsResponseDto(tagId string, ) *TagsForAssetsResponseDto`

NewTagsForAssetsResponseDto instantiates a new TagsForAssetsResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTagsForAssetsResponseDtoWithDefaults

`func NewTagsForAssetsResponseDtoWithDefaults() *TagsForAssetsResponseDto`

NewTagsForAssetsResponseDtoWithDefaults instantiates a new TagsForAssetsResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssetIds

`func (o *TagsForAssetsResponseDto) GetAssetIds() []string`

GetAssetIds returns the AssetIds field if non-nil, zero value otherwise.

### GetAssetIdsOk

`func (o *TagsForAssetsResponseDto) GetAssetIdsOk() (*[]string, bool)`

GetAssetIdsOk returns a tuple with the AssetIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetIds

`func (o *TagsForAssetsResponseDto) SetAssetIds(v []string)`

SetAssetIds sets AssetIds field to given value.

### HasAssetIds

`func (o *TagsForAssetsResponseDto) HasAssetIds() bool`

HasAssetIds returns a boolean if a field has been set.

### GetTagId

`func (o *TagsForAssetsResponseDto) GetTagId() string`

GetTagId returns the TagId field if non-nil, zero value otherwise.

### GetTagIdOk

`func (o *TagsForAssetsResponseDto) GetTagIdOk() (*string, bool)`

GetTagIdOk returns a tuple with the TagId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagId

`func (o *TagsForAssetsResponseDto) SetTagId(v string)`

SetTagId sets TagId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


