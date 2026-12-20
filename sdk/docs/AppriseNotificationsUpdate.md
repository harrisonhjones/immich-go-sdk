# AppriseNotificationsUpdate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlbumInvite** | Pointer to **bool** | Whether to receive Apprise notifications for album invites | [optional] 
**AlbumUpdate** | Pointer to **bool** | Whether to receive Apprise notifications for album updates | [optional] 
**Enabled** | Pointer to **bool** | Whether Apprise notifications are enabled | [optional] 
**Tag** | Pointer to **string** | Tag to notify in that configuration | [optional] 
**Urls** | Pointer to **[]string** | Apprise URLs to notify | [optional] 
**UseServerConfig** | Pointer to **bool** | Whether to notify through the Apprise configuration set by the administrator instead of the URLs | [optional] 

## Methods

### NewAppriseNotificationsUpdate

`func NewAppriseNotificationsUpdate() *AppriseNotificationsUpdate`

NewAppriseNotificationsUpdate instantiates a new AppriseNotificationsUpdate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAppriseNotificationsUpdateWithDefaults

`func NewAppriseNotificationsUpdateWithDefaults() *AppriseNotificationsUpdate`

NewAppriseNotificationsUpdateWithDefaults instantiates a new AppriseNotificationsUpdate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlbumInvite

`func (o *AppriseNotificationsUpdate) GetAlbumInvite() bool`

GetAlbumInvite returns the AlbumInvite field if non-nil, zero value otherwise.

### GetAlbumInviteOk

`func (o *AppriseNotificationsUpdate) GetAlbumInviteOk() (*bool, bool)`

GetAlbumInviteOk returns a tuple with the AlbumInvite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlbumInvite

`func (o *AppriseNotificationsUpdate) SetAlbumInvite(v bool)`

SetAlbumInvite sets AlbumInvite field to given value.

### HasAlbumInvite

`func (o *AppriseNotificationsUpdate) HasAlbumInvite() bool`

HasAlbumInvite returns a boolean if a field has been set.

### GetAlbumUpdate

`func (o *AppriseNotificationsUpdate) GetAlbumUpdate() bool`

GetAlbumUpdate returns the AlbumUpdate field if non-nil, zero value otherwise.

### GetAlbumUpdateOk

`func (o *AppriseNotificationsUpdate) GetAlbumUpdateOk() (*bool, bool)`

GetAlbumUpdateOk returns a tuple with the AlbumUpdate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlbumUpdate

`func (o *AppriseNotificationsUpdate) SetAlbumUpdate(v bool)`

SetAlbumUpdate sets AlbumUpdate field to given value.

### HasAlbumUpdate

`func (o *AppriseNotificationsUpdate) HasAlbumUpdate() bool`

HasAlbumUpdate returns a boolean if a field has been set.

### GetEnabled

`func (o *AppriseNotificationsUpdate) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AppriseNotificationsUpdate) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AppriseNotificationsUpdate) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *AppriseNotificationsUpdate) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetTag

`func (o *AppriseNotificationsUpdate) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *AppriseNotificationsUpdate) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *AppriseNotificationsUpdate) SetTag(v string)`

SetTag sets Tag field to given value.

### HasTag

`func (o *AppriseNotificationsUpdate) HasTag() bool`

HasTag returns a boolean if a field has been set.

### GetUrls

`func (o *AppriseNotificationsUpdate) GetUrls() []string`

GetUrls returns the Urls field if non-nil, zero value otherwise.

### GetUrlsOk

`func (o *AppriseNotificationsUpdate) GetUrlsOk() (*[]string, bool)`

GetUrlsOk returns a tuple with the Urls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrls

`func (o *AppriseNotificationsUpdate) SetUrls(v []string)`

SetUrls sets Urls field to given value.

### HasUrls

`func (o *AppriseNotificationsUpdate) HasUrls() bool`

HasUrls returns a boolean if a field has been set.

### GetUseServerConfig

`func (o *AppriseNotificationsUpdate) GetUseServerConfig() bool`

GetUseServerConfig returns the UseServerConfig field if non-nil, zero value otherwise.

### GetUseServerConfigOk

`func (o *AppriseNotificationsUpdate) GetUseServerConfigOk() (*bool, bool)`

GetUseServerConfigOk returns a tuple with the UseServerConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseServerConfig

`func (o *AppriseNotificationsUpdate) SetUseServerConfig(v bool)`

SetUseServerConfig sets UseServerConfig field to given value.

### HasUseServerConfig

`func (o *AppriseNotificationsUpdate) HasUseServerConfig() bool`

HasUseServerConfig returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


