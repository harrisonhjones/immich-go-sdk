# SyncAssetFaceV3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssetId** | **string** | Asset ID | 
**BoundingBoxX1** | **int64** | Bounding box X1 | 
**BoundingBoxX2** | **int64** | Bounding box X2 | 
**BoundingBoxY1** | **int64** | Bounding box Y1 | 
**BoundingBoxY2** | **int64** | Bounding box Y2 | 
**DeletedAt** | **NullableTime** | Face deleted at | 
**Id** | **string** | Asset face ID | 
**ImageHeight** | **int64** | Image height | 
**ImageWidth** | **int64** | Image width | 
**IsVisible** | **bool** | Is the face visible in the asset | 
**PersonId** | **NullableString** | Person ID | 
**SourceType** | **string** | Source type | 

## Methods

### NewSyncAssetFaceV3

`func NewSyncAssetFaceV3(assetId string, boundingBoxX1 int64, boundingBoxX2 int64, boundingBoxY1 int64, boundingBoxY2 int64, deletedAt NullableTime, id string, imageHeight int64, imageWidth int64, isVisible bool, personId NullableString, sourceType string, ) *SyncAssetFaceV3`

NewSyncAssetFaceV3 instantiates a new SyncAssetFaceV3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyncAssetFaceV3WithDefaults

`func NewSyncAssetFaceV3WithDefaults() *SyncAssetFaceV3`

NewSyncAssetFaceV3WithDefaults instantiates a new SyncAssetFaceV3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssetId

`func (o *SyncAssetFaceV3) GetAssetId() string`

GetAssetId returns the AssetId field if non-nil, zero value otherwise.

### GetAssetIdOk

`func (o *SyncAssetFaceV3) GetAssetIdOk() (*string, bool)`

GetAssetIdOk returns a tuple with the AssetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetId

`func (o *SyncAssetFaceV3) SetAssetId(v string)`

SetAssetId sets AssetId field to given value.


### GetBoundingBoxX1

`func (o *SyncAssetFaceV3) GetBoundingBoxX1() int64`

GetBoundingBoxX1 returns the BoundingBoxX1 field if non-nil, zero value otherwise.

### GetBoundingBoxX1Ok

`func (o *SyncAssetFaceV3) GetBoundingBoxX1Ok() (*int64, bool)`

GetBoundingBoxX1Ok returns a tuple with the BoundingBoxX1 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBoundingBoxX1

`func (o *SyncAssetFaceV3) SetBoundingBoxX1(v int64)`

SetBoundingBoxX1 sets BoundingBoxX1 field to given value.


### GetBoundingBoxX2

`func (o *SyncAssetFaceV3) GetBoundingBoxX2() int64`

GetBoundingBoxX2 returns the BoundingBoxX2 field if non-nil, zero value otherwise.

### GetBoundingBoxX2Ok

`func (o *SyncAssetFaceV3) GetBoundingBoxX2Ok() (*int64, bool)`

GetBoundingBoxX2Ok returns a tuple with the BoundingBoxX2 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBoundingBoxX2

`func (o *SyncAssetFaceV3) SetBoundingBoxX2(v int64)`

SetBoundingBoxX2 sets BoundingBoxX2 field to given value.


### GetBoundingBoxY1

`func (o *SyncAssetFaceV3) GetBoundingBoxY1() int64`

GetBoundingBoxY1 returns the BoundingBoxY1 field if non-nil, zero value otherwise.

### GetBoundingBoxY1Ok

`func (o *SyncAssetFaceV3) GetBoundingBoxY1Ok() (*int64, bool)`

GetBoundingBoxY1Ok returns a tuple with the BoundingBoxY1 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBoundingBoxY1

`func (o *SyncAssetFaceV3) SetBoundingBoxY1(v int64)`

SetBoundingBoxY1 sets BoundingBoxY1 field to given value.


### GetBoundingBoxY2

`func (o *SyncAssetFaceV3) GetBoundingBoxY2() int64`

GetBoundingBoxY2 returns the BoundingBoxY2 field if non-nil, zero value otherwise.

### GetBoundingBoxY2Ok

`func (o *SyncAssetFaceV3) GetBoundingBoxY2Ok() (*int64, bool)`

GetBoundingBoxY2Ok returns a tuple with the BoundingBoxY2 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBoundingBoxY2

`func (o *SyncAssetFaceV3) SetBoundingBoxY2(v int64)`

SetBoundingBoxY2 sets BoundingBoxY2 field to given value.


### GetDeletedAt

`func (o *SyncAssetFaceV3) GetDeletedAt() time.Time`

GetDeletedAt returns the DeletedAt field if non-nil, zero value otherwise.

### GetDeletedAtOk

`func (o *SyncAssetFaceV3) GetDeletedAtOk() (*time.Time, bool)`

GetDeletedAtOk returns a tuple with the DeletedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedAt

`func (o *SyncAssetFaceV3) SetDeletedAt(v time.Time)`

SetDeletedAt sets DeletedAt field to given value.


### SetDeletedAtNil

`func (o *SyncAssetFaceV3) SetDeletedAtNil(b bool)`

 SetDeletedAtNil sets the value for DeletedAt to be an explicit nil

### UnsetDeletedAt
`func (o *SyncAssetFaceV3) UnsetDeletedAt()`

UnsetDeletedAt ensures that no value is present for DeletedAt, not even an explicit nil
### GetId

`func (o *SyncAssetFaceV3) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SyncAssetFaceV3) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SyncAssetFaceV3) SetId(v string)`

SetId sets Id field to given value.


### GetImageHeight

`func (o *SyncAssetFaceV3) GetImageHeight() int64`

GetImageHeight returns the ImageHeight field if non-nil, zero value otherwise.

### GetImageHeightOk

`func (o *SyncAssetFaceV3) GetImageHeightOk() (*int64, bool)`

GetImageHeightOk returns a tuple with the ImageHeight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageHeight

`func (o *SyncAssetFaceV3) SetImageHeight(v int64)`

SetImageHeight sets ImageHeight field to given value.


### GetImageWidth

`func (o *SyncAssetFaceV3) GetImageWidth() int64`

GetImageWidth returns the ImageWidth field if non-nil, zero value otherwise.

### GetImageWidthOk

`func (o *SyncAssetFaceV3) GetImageWidthOk() (*int64, bool)`

GetImageWidthOk returns a tuple with the ImageWidth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageWidth

`func (o *SyncAssetFaceV3) SetImageWidth(v int64)`

SetImageWidth sets ImageWidth field to given value.


### GetIsVisible

`func (o *SyncAssetFaceV3) GetIsVisible() bool`

GetIsVisible returns the IsVisible field if non-nil, zero value otherwise.

### GetIsVisibleOk

`func (o *SyncAssetFaceV3) GetIsVisibleOk() (*bool, bool)`

GetIsVisibleOk returns a tuple with the IsVisible field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsVisible

`func (o *SyncAssetFaceV3) SetIsVisible(v bool)`

SetIsVisible sets IsVisible field to given value.


### GetPersonId

`func (o *SyncAssetFaceV3) GetPersonId() string`

GetPersonId returns the PersonId field if non-nil, zero value otherwise.

### GetPersonIdOk

`func (o *SyncAssetFaceV3) GetPersonIdOk() (*string, bool)`

GetPersonIdOk returns a tuple with the PersonId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonId

`func (o *SyncAssetFaceV3) SetPersonId(v string)`

SetPersonId sets PersonId field to given value.


### SetPersonIdNil

`func (o *SyncAssetFaceV3) SetPersonIdNil(b bool)`

 SetPersonIdNil sets the value for PersonId to be an explicit nil

### UnsetPersonId
`func (o *SyncAssetFaceV3) UnsetPersonId()`

UnsetPersonId ensures that no value is present for PersonId, not even an explicit nil
### GetSourceType

`func (o *SyncAssetFaceV3) GetSourceType() string`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *SyncAssetFaceV3) GetSourceTypeOk() (*string, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *SyncAssetFaceV3) SetSourceType(v string)`

SetSourceType sets SourceType field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


