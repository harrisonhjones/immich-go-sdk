# SyncAlbumV3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **time.Time** | Created at | 
**Description** | **string** | Album description | 
**Id** | **string** | Album ID | 
**IsActivityEnabled** | **bool** | Is activity enabled | 
**IsPinned** | **bool** | Is album pinned | 
**Name** | **string** | Album name | 
**Order** | [**AssetOrder**](AssetOrder.md) |  | 
**ThumbnailAssetId** | **NullableString** | Thumbnail asset ID | 
**UpdatedAt** | **time.Time** | Updated at | 

## Methods

### NewSyncAlbumV3

`func NewSyncAlbumV3(createdAt time.Time, description string, id string, isActivityEnabled bool, isPinned bool, name string, order AssetOrder, thumbnailAssetId NullableString, updatedAt time.Time, ) *SyncAlbumV3`

NewSyncAlbumV3 instantiates a new SyncAlbumV3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyncAlbumV3WithDefaults

`func NewSyncAlbumV3WithDefaults() *SyncAlbumV3`

NewSyncAlbumV3WithDefaults instantiates a new SyncAlbumV3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreatedAt

`func (o *SyncAlbumV3) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *SyncAlbumV3) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *SyncAlbumV3) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetDescription

`func (o *SyncAlbumV3) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SyncAlbumV3) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SyncAlbumV3) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetId

`func (o *SyncAlbumV3) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SyncAlbumV3) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SyncAlbumV3) SetId(v string)`

SetId sets Id field to given value.


### GetIsActivityEnabled

`func (o *SyncAlbumV3) GetIsActivityEnabled() bool`

GetIsActivityEnabled returns the IsActivityEnabled field if non-nil, zero value otherwise.

### GetIsActivityEnabledOk

`func (o *SyncAlbumV3) GetIsActivityEnabledOk() (*bool, bool)`

GetIsActivityEnabledOk returns a tuple with the IsActivityEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActivityEnabled

`func (o *SyncAlbumV3) SetIsActivityEnabled(v bool)`

SetIsActivityEnabled sets IsActivityEnabled field to given value.


### GetIsPinned

`func (o *SyncAlbumV3) GetIsPinned() bool`

GetIsPinned returns the IsPinned field if non-nil, zero value otherwise.

### GetIsPinnedOk

`func (o *SyncAlbumV3) GetIsPinnedOk() (*bool, bool)`

GetIsPinnedOk returns a tuple with the IsPinned field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsPinned

`func (o *SyncAlbumV3) SetIsPinned(v bool)`

SetIsPinned sets IsPinned field to given value.


### GetName

`func (o *SyncAlbumV3) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SyncAlbumV3) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SyncAlbumV3) SetName(v string)`

SetName sets Name field to given value.


### GetOrder

`func (o *SyncAlbumV3) GetOrder() AssetOrder`

GetOrder returns the Order field if non-nil, zero value otherwise.

### GetOrderOk

`func (o *SyncAlbumV3) GetOrderOk() (*AssetOrder, bool)`

GetOrderOk returns a tuple with the Order field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrder

`func (o *SyncAlbumV3) SetOrder(v AssetOrder)`

SetOrder sets Order field to given value.


### GetThumbnailAssetId

`func (o *SyncAlbumV3) GetThumbnailAssetId() string`

GetThumbnailAssetId returns the ThumbnailAssetId field if non-nil, zero value otherwise.

### GetThumbnailAssetIdOk

`func (o *SyncAlbumV3) GetThumbnailAssetIdOk() (*string, bool)`

GetThumbnailAssetIdOk returns a tuple with the ThumbnailAssetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailAssetId

`func (o *SyncAlbumV3) SetThumbnailAssetId(v string)`

SetThumbnailAssetId sets ThumbnailAssetId field to given value.


### SetThumbnailAssetIdNil

`func (o *SyncAlbumV3) SetThumbnailAssetIdNil(b bool)`

 SetThumbnailAssetIdNil sets the value for ThumbnailAssetId to be an explicit nil

### UnsetThumbnailAssetId
`func (o *SyncAlbumV3) UnsetThumbnailAssetId()`

UnsetThumbnailAssetId ensures that no value is present for ThumbnailAssetId, not even an explicit nil
### GetUpdatedAt

`func (o *SyncAlbumV3) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *SyncAlbumV3) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *SyncAlbumV3) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


