# AppriseNotificationsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlbumInvite** | **bool** | Whether to receive Apprise notifications for album invites | 
**AlbumUpdate** | **bool** | Whether to receive Apprise notifications for album updates | 
**Enabled** | **bool** | Whether Apprise notifications are enabled | 
**Tag** | **string** | Tag to notify in that configuration | 
**Urls** | **[]string** | Apprise URLs to notify | 
**UseServerConfig** | **bool** | Whether to notify through the Apprise configuration set by the administrator instead of the URLs | 

## Methods

### NewAppriseNotificationsResponse

`func NewAppriseNotificationsResponse(albumInvite bool, albumUpdate bool, enabled bool, tag string, urls []string, useServerConfig bool, ) *AppriseNotificationsResponse`

NewAppriseNotificationsResponse instantiates a new AppriseNotificationsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAppriseNotificationsResponseWithDefaults

`func NewAppriseNotificationsResponseWithDefaults() *AppriseNotificationsResponse`

NewAppriseNotificationsResponseWithDefaults instantiates a new AppriseNotificationsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlbumInvite

`func (o *AppriseNotificationsResponse) GetAlbumInvite() bool`

GetAlbumInvite returns the AlbumInvite field if non-nil, zero value otherwise.

### GetAlbumInviteOk

`func (o *AppriseNotificationsResponse) GetAlbumInviteOk() (*bool, bool)`

GetAlbumInviteOk returns a tuple with the AlbumInvite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlbumInvite

`func (o *AppriseNotificationsResponse) SetAlbumInvite(v bool)`

SetAlbumInvite sets AlbumInvite field to given value.


### GetAlbumUpdate

`func (o *AppriseNotificationsResponse) GetAlbumUpdate() bool`

GetAlbumUpdate returns the AlbumUpdate field if non-nil, zero value otherwise.

### GetAlbumUpdateOk

`func (o *AppriseNotificationsResponse) GetAlbumUpdateOk() (*bool, bool)`

GetAlbumUpdateOk returns a tuple with the AlbumUpdate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlbumUpdate

`func (o *AppriseNotificationsResponse) SetAlbumUpdate(v bool)`

SetAlbumUpdate sets AlbumUpdate field to given value.


### GetEnabled

`func (o *AppriseNotificationsResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AppriseNotificationsResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AppriseNotificationsResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetTag

`func (o *AppriseNotificationsResponse) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *AppriseNotificationsResponse) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *AppriseNotificationsResponse) SetTag(v string)`

SetTag sets Tag field to given value.


### GetUrls

`func (o *AppriseNotificationsResponse) GetUrls() []string`

GetUrls returns the Urls field if non-nil, zero value otherwise.

### GetUrlsOk

`func (o *AppriseNotificationsResponse) GetUrlsOk() (*[]string, bool)`

GetUrlsOk returns a tuple with the Urls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrls

`func (o *AppriseNotificationsResponse) SetUrls(v []string)`

SetUrls sets Urls field to given value.


### GetUseServerConfig

`func (o *AppriseNotificationsResponse) GetUseServerConfig() bool`

GetUseServerConfig returns the UseServerConfig field if non-nil, zero value otherwise.

### GetUseServerConfigOk

`func (o *AppriseNotificationsResponse) GetUseServerConfigOk() (*bool, bool)`

GetUseServerConfigOk returns a tuple with the UseServerConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseServerConfig

`func (o *AppriseNotificationsResponse) SetUseServerConfig(v bool)`

SetUseServerConfig sets UseServerConfig field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


