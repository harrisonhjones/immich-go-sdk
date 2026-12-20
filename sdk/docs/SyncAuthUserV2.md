# SyncAuthUserV2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AvatarColor** | Pointer to [**NullableUserAvatarColor**](UserAvatarColor.md) |  | [optional] 
**DeletedAt** | **NullableTime** | User deleted at | 
**Email** | **string** | User email | 
**HasProfileImage** | **bool** | User has profile image | 
**Id** | **string** | User ID | 
**IsAdmin** | **bool** | User is admin | 
**Name** | **string** | User name | 
**OauthId** | **NullableString** | User OAuth ID | 
**PinCode** | **NullableString** | User pin code | 
**ProfileChangedAt** | **time.Time** | User profile changed at | 
**QuotaSizeInBytes** | **NullableInt64** | Quota size in bytes | 
**QuotaUsageInBytes** | **int64** | Quota usage in bytes | 
**StorageLabel** | **NullableString** | User storage label | 

## Methods

### NewSyncAuthUserV2

`func NewSyncAuthUserV2(deletedAt NullableTime, email string, hasProfileImage bool, id string, isAdmin bool, name string, oauthId NullableString, pinCode NullableString, profileChangedAt time.Time, quotaSizeInBytes NullableInt64, quotaUsageInBytes int64, storageLabel NullableString, ) *SyncAuthUserV2`

NewSyncAuthUserV2 instantiates a new SyncAuthUserV2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyncAuthUserV2WithDefaults

`func NewSyncAuthUserV2WithDefaults() *SyncAuthUserV2`

NewSyncAuthUserV2WithDefaults instantiates a new SyncAuthUserV2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAvatarColor

`func (o *SyncAuthUserV2) GetAvatarColor() UserAvatarColor`

GetAvatarColor returns the AvatarColor field if non-nil, zero value otherwise.

### GetAvatarColorOk

`func (o *SyncAuthUserV2) GetAvatarColorOk() (*UserAvatarColor, bool)`

GetAvatarColorOk returns a tuple with the AvatarColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarColor

`func (o *SyncAuthUserV2) SetAvatarColor(v UserAvatarColor)`

SetAvatarColor sets AvatarColor field to given value.

### HasAvatarColor

`func (o *SyncAuthUserV2) HasAvatarColor() bool`

HasAvatarColor returns a boolean if a field has been set.

### SetAvatarColorNil

`func (o *SyncAuthUserV2) SetAvatarColorNil(b bool)`

 SetAvatarColorNil sets the value for AvatarColor to be an explicit nil

### UnsetAvatarColor
`func (o *SyncAuthUserV2) UnsetAvatarColor()`

UnsetAvatarColor ensures that no value is present for AvatarColor, not even an explicit nil
### GetDeletedAt

`func (o *SyncAuthUserV2) GetDeletedAt() time.Time`

GetDeletedAt returns the DeletedAt field if non-nil, zero value otherwise.

### GetDeletedAtOk

`func (o *SyncAuthUserV2) GetDeletedAtOk() (*time.Time, bool)`

GetDeletedAtOk returns a tuple with the DeletedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedAt

`func (o *SyncAuthUserV2) SetDeletedAt(v time.Time)`

SetDeletedAt sets DeletedAt field to given value.


### SetDeletedAtNil

`func (o *SyncAuthUserV2) SetDeletedAtNil(b bool)`

 SetDeletedAtNil sets the value for DeletedAt to be an explicit nil

### UnsetDeletedAt
`func (o *SyncAuthUserV2) UnsetDeletedAt()`

UnsetDeletedAt ensures that no value is present for DeletedAt, not even an explicit nil
### GetEmail

`func (o *SyncAuthUserV2) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *SyncAuthUserV2) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *SyncAuthUserV2) SetEmail(v string)`

SetEmail sets Email field to given value.


### GetHasProfileImage

`func (o *SyncAuthUserV2) GetHasProfileImage() bool`

GetHasProfileImage returns the HasProfileImage field if non-nil, zero value otherwise.

### GetHasProfileImageOk

`func (o *SyncAuthUserV2) GetHasProfileImageOk() (*bool, bool)`

GetHasProfileImageOk returns a tuple with the HasProfileImage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasProfileImage

`func (o *SyncAuthUserV2) SetHasProfileImage(v bool)`

SetHasProfileImage sets HasProfileImage field to given value.


### GetId

`func (o *SyncAuthUserV2) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SyncAuthUserV2) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SyncAuthUserV2) SetId(v string)`

SetId sets Id field to given value.


### GetIsAdmin

`func (o *SyncAuthUserV2) GetIsAdmin() bool`

GetIsAdmin returns the IsAdmin field if non-nil, zero value otherwise.

### GetIsAdminOk

`func (o *SyncAuthUserV2) GetIsAdminOk() (*bool, bool)`

GetIsAdminOk returns a tuple with the IsAdmin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAdmin

`func (o *SyncAuthUserV2) SetIsAdmin(v bool)`

SetIsAdmin sets IsAdmin field to given value.


### GetName

`func (o *SyncAuthUserV2) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SyncAuthUserV2) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SyncAuthUserV2) SetName(v string)`

SetName sets Name field to given value.


### GetOauthId

`func (o *SyncAuthUserV2) GetOauthId() string`

GetOauthId returns the OauthId field if non-nil, zero value otherwise.

### GetOauthIdOk

`func (o *SyncAuthUserV2) GetOauthIdOk() (*string, bool)`

GetOauthIdOk returns a tuple with the OauthId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthId

`func (o *SyncAuthUserV2) SetOauthId(v string)`

SetOauthId sets OauthId field to given value.


### SetOauthIdNil

`func (o *SyncAuthUserV2) SetOauthIdNil(b bool)`

 SetOauthIdNil sets the value for OauthId to be an explicit nil

### UnsetOauthId
`func (o *SyncAuthUserV2) UnsetOauthId()`

UnsetOauthId ensures that no value is present for OauthId, not even an explicit nil
### GetPinCode

`func (o *SyncAuthUserV2) GetPinCode() string`

GetPinCode returns the PinCode field if non-nil, zero value otherwise.

### GetPinCodeOk

`func (o *SyncAuthUserV2) GetPinCodeOk() (*string, bool)`

GetPinCodeOk returns a tuple with the PinCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPinCode

`func (o *SyncAuthUserV2) SetPinCode(v string)`

SetPinCode sets PinCode field to given value.


### SetPinCodeNil

`func (o *SyncAuthUserV2) SetPinCodeNil(b bool)`

 SetPinCodeNil sets the value for PinCode to be an explicit nil

### UnsetPinCode
`func (o *SyncAuthUserV2) UnsetPinCode()`

UnsetPinCode ensures that no value is present for PinCode, not even an explicit nil
### GetProfileChangedAt

`func (o *SyncAuthUserV2) GetProfileChangedAt() time.Time`

GetProfileChangedAt returns the ProfileChangedAt field if non-nil, zero value otherwise.

### GetProfileChangedAtOk

`func (o *SyncAuthUserV2) GetProfileChangedAtOk() (*time.Time, bool)`

GetProfileChangedAtOk returns a tuple with the ProfileChangedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileChangedAt

`func (o *SyncAuthUserV2) SetProfileChangedAt(v time.Time)`

SetProfileChangedAt sets ProfileChangedAt field to given value.


### GetQuotaSizeInBytes

`func (o *SyncAuthUserV2) GetQuotaSizeInBytes() int64`

GetQuotaSizeInBytes returns the QuotaSizeInBytes field if non-nil, zero value otherwise.

### GetQuotaSizeInBytesOk

`func (o *SyncAuthUserV2) GetQuotaSizeInBytesOk() (*int64, bool)`

GetQuotaSizeInBytesOk returns a tuple with the QuotaSizeInBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuotaSizeInBytes

`func (o *SyncAuthUserV2) SetQuotaSizeInBytes(v int64)`

SetQuotaSizeInBytes sets QuotaSizeInBytes field to given value.


### SetQuotaSizeInBytesNil

`func (o *SyncAuthUserV2) SetQuotaSizeInBytesNil(b bool)`

 SetQuotaSizeInBytesNil sets the value for QuotaSizeInBytes to be an explicit nil

### UnsetQuotaSizeInBytes
`func (o *SyncAuthUserV2) UnsetQuotaSizeInBytes()`

UnsetQuotaSizeInBytes ensures that no value is present for QuotaSizeInBytes, not even an explicit nil
### GetQuotaUsageInBytes

`func (o *SyncAuthUserV2) GetQuotaUsageInBytes() int64`

GetQuotaUsageInBytes returns the QuotaUsageInBytes field if non-nil, zero value otherwise.

### GetQuotaUsageInBytesOk

`func (o *SyncAuthUserV2) GetQuotaUsageInBytesOk() (*int64, bool)`

GetQuotaUsageInBytesOk returns a tuple with the QuotaUsageInBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuotaUsageInBytes

`func (o *SyncAuthUserV2) SetQuotaUsageInBytes(v int64)`

SetQuotaUsageInBytes sets QuotaUsageInBytes field to given value.


### GetStorageLabel

`func (o *SyncAuthUserV2) GetStorageLabel() string`

GetStorageLabel returns the StorageLabel field if non-nil, zero value otherwise.

### GetStorageLabelOk

`func (o *SyncAuthUserV2) GetStorageLabelOk() (*string, bool)`

GetStorageLabelOk returns a tuple with the StorageLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageLabel

`func (o *SyncAuthUserV2) SetStorageLabel(v string)`

SetStorageLabel sets StorageLabel field to given value.


### SetStorageLabelNil

`func (o *SyncAuthUserV2) SetStorageLabelNil(b bool)`

 SetStorageLabelNil sets the value for StorageLabel to be an explicit nil

### UnsetStorageLabel
`func (o *SyncAuthUserV2) UnsetStorageLabel()`

UnsetStorageLabel ensures that no value is present for StorageLabel, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


