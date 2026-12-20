# SyncAssetOcrDeleteV1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssetId** | **string** | Original asset ID of the deleted OCR entry | 
**DeletedAt** | **time.Time** | Timestamp when the OCR entry was deleted | 
**Id** | **string** | Audit row ID of the deleted OCR entry | 

## Methods

### NewSyncAssetOcrDeleteV1

`func NewSyncAssetOcrDeleteV1(assetId string, deletedAt time.Time, id string, ) *SyncAssetOcrDeleteV1`

NewSyncAssetOcrDeleteV1 instantiates a new SyncAssetOcrDeleteV1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyncAssetOcrDeleteV1WithDefaults

`func NewSyncAssetOcrDeleteV1WithDefaults() *SyncAssetOcrDeleteV1`

NewSyncAssetOcrDeleteV1WithDefaults instantiates a new SyncAssetOcrDeleteV1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssetId

`func (o *SyncAssetOcrDeleteV1) GetAssetId() string`

GetAssetId returns the AssetId field if non-nil, zero value otherwise.

### GetAssetIdOk

`func (o *SyncAssetOcrDeleteV1) GetAssetIdOk() (*string, bool)`

GetAssetIdOk returns a tuple with the AssetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetId

`func (o *SyncAssetOcrDeleteV1) SetAssetId(v string)`

SetAssetId sets AssetId field to given value.


### GetDeletedAt

`func (o *SyncAssetOcrDeleteV1) GetDeletedAt() time.Time`

GetDeletedAt returns the DeletedAt field if non-nil, zero value otherwise.

### GetDeletedAtOk

`func (o *SyncAssetOcrDeleteV1) GetDeletedAtOk() (*time.Time, bool)`

GetDeletedAtOk returns a tuple with the DeletedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedAt

`func (o *SyncAssetOcrDeleteV1) SetDeletedAt(v time.Time)`

SetDeletedAt sets DeletedAt field to given value.


### GetId

`func (o *SyncAssetOcrDeleteV1) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SyncAssetOcrDeleteV1) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SyncAssetOcrDeleteV1) SetId(v string)`

SetId sets Id field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


