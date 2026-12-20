# UploadAssetData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FileCreatedAt** | **time.Time** | File creation date | 
**FileModifiedAt** | **time.Time** | File modification date | 
**ICloudId** | Pointer to **string** | iCloud identifier for assets from iOS devices | [optional] 
**IsFavorite** | Pointer to **bool** | Favorite status | [optional] 
**LivePhotoVideoId** | Pointer to **string** | Live photo ID for assets from iOS devices | [optional] 
**OriginalFileName** | **string** | Original filename; non-ASCII names must be sent as a display string | 
**Visibility** | Pointer to [**AssetVisibility**](AssetVisibility.md) |  | [optional] 

## Methods

### NewUploadAssetData

`func NewUploadAssetData(fileCreatedAt time.Time, fileModifiedAt time.Time, originalFileName string, ) *UploadAssetData`

NewUploadAssetData instantiates a new UploadAssetData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUploadAssetDataWithDefaults

`func NewUploadAssetDataWithDefaults() *UploadAssetData`

NewUploadAssetDataWithDefaults instantiates a new UploadAssetData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFileCreatedAt

`func (o *UploadAssetData) GetFileCreatedAt() time.Time`

GetFileCreatedAt returns the FileCreatedAt field if non-nil, zero value otherwise.

### GetFileCreatedAtOk

`func (o *UploadAssetData) GetFileCreatedAtOk() (*time.Time, bool)`

GetFileCreatedAtOk returns a tuple with the FileCreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileCreatedAt

`func (o *UploadAssetData) SetFileCreatedAt(v time.Time)`

SetFileCreatedAt sets FileCreatedAt field to given value.


### GetFileModifiedAt

`func (o *UploadAssetData) GetFileModifiedAt() time.Time`

GetFileModifiedAt returns the FileModifiedAt field if non-nil, zero value otherwise.

### GetFileModifiedAtOk

`func (o *UploadAssetData) GetFileModifiedAtOk() (*time.Time, bool)`

GetFileModifiedAtOk returns a tuple with the FileModifiedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileModifiedAt

`func (o *UploadAssetData) SetFileModifiedAt(v time.Time)`

SetFileModifiedAt sets FileModifiedAt field to given value.


### GetICloudId

`func (o *UploadAssetData) GetICloudId() string`

GetICloudId returns the ICloudId field if non-nil, zero value otherwise.

### GetICloudIdOk

`func (o *UploadAssetData) GetICloudIdOk() (*string, bool)`

GetICloudIdOk returns a tuple with the ICloudId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetICloudId

`func (o *UploadAssetData) SetICloudId(v string)`

SetICloudId sets ICloudId field to given value.

### HasICloudId

`func (o *UploadAssetData) HasICloudId() bool`

HasICloudId returns a boolean if a field has been set.

### GetIsFavorite

`func (o *UploadAssetData) GetIsFavorite() bool`

GetIsFavorite returns the IsFavorite field if non-nil, zero value otherwise.

### GetIsFavoriteOk

`func (o *UploadAssetData) GetIsFavoriteOk() (*bool, bool)`

GetIsFavoriteOk returns a tuple with the IsFavorite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsFavorite

`func (o *UploadAssetData) SetIsFavorite(v bool)`

SetIsFavorite sets IsFavorite field to given value.

### HasIsFavorite

`func (o *UploadAssetData) HasIsFavorite() bool`

HasIsFavorite returns a boolean if a field has been set.

### GetLivePhotoVideoId

`func (o *UploadAssetData) GetLivePhotoVideoId() string`

GetLivePhotoVideoId returns the LivePhotoVideoId field if non-nil, zero value otherwise.

### GetLivePhotoVideoIdOk

`func (o *UploadAssetData) GetLivePhotoVideoIdOk() (*string, bool)`

GetLivePhotoVideoIdOk returns a tuple with the LivePhotoVideoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLivePhotoVideoId

`func (o *UploadAssetData) SetLivePhotoVideoId(v string)`

SetLivePhotoVideoId sets LivePhotoVideoId field to given value.

### HasLivePhotoVideoId

`func (o *UploadAssetData) HasLivePhotoVideoId() bool`

HasLivePhotoVideoId returns a boolean if a field has been set.

### GetOriginalFileName

`func (o *UploadAssetData) GetOriginalFileName() string`

GetOriginalFileName returns the OriginalFileName field if non-nil, zero value otherwise.

### GetOriginalFileNameOk

`func (o *UploadAssetData) GetOriginalFileNameOk() (*string, bool)`

GetOriginalFileNameOk returns a tuple with the OriginalFileName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalFileName

`func (o *UploadAssetData) SetOriginalFileName(v string)`

SetOriginalFileName sets OriginalFileName field to given value.


### GetVisibility

`func (o *UploadAssetData) GetVisibility() AssetVisibility`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *UploadAssetData) GetVisibilityOk() (*AssetVisibility, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *UploadAssetData) SetVisibility(v AssetVisibility)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *UploadAssetData) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


