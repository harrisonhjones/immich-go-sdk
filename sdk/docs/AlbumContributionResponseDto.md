# AlbumContributionResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssetCount** | **int64** | Number of assets the user added to the album | 
**UserId** | **string** | User ID | 

## Methods

### NewAlbumContributionResponseDto

`func NewAlbumContributionResponseDto(assetCount int64, userId string, ) *AlbumContributionResponseDto`

NewAlbumContributionResponseDto instantiates a new AlbumContributionResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlbumContributionResponseDtoWithDefaults

`func NewAlbumContributionResponseDtoWithDefaults() *AlbumContributionResponseDto`

NewAlbumContributionResponseDtoWithDefaults instantiates a new AlbumContributionResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssetCount

`func (o *AlbumContributionResponseDto) GetAssetCount() int64`

GetAssetCount returns the AssetCount field if non-nil, zero value otherwise.

### GetAssetCountOk

`func (o *AlbumContributionResponseDto) GetAssetCountOk() (*int64, bool)`

GetAssetCountOk returns a tuple with the AssetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetCount

`func (o *AlbumContributionResponseDto) SetAssetCount(v int64)`

SetAssetCount sets AssetCount field to given value.


### GetUserId

`func (o *AlbumContributionResponseDto) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *AlbumContributionResponseDto) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *AlbumContributionResponseDto) SetUserId(v string)`

SetUserId sets UserId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


