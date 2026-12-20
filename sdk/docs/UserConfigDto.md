# UserConfigDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ffmpeg** | [**UserConfigFFmpegDto**](UserConfigFFmpegDto.md) |  | 
**Image** | [**UserConfigImageDto**](UserConfigImageDto.md) |  | 
**MachineLearning** | [**UserConfigMachineLearningDto**](UserConfigMachineLearningDto.md) |  | 
**Map** | [**UserConfigMapDto**](UserConfigMapDto.md) |  | 
**Notifications** | [**UserConfigNotificationsDto**](UserConfigNotificationsDto.md) |  | 
**Oauth** | [**UserConfigOAuthDto**](UserConfigOAuthDto.md) |  | 
**Passkey** | [**UserConfigPasskeyDto**](UserConfigPasskeyDto.md) |  | 
**PasswordLogin** | [**UserConfigPasswordLoginDto**](UserConfigPasswordLoginDto.md) |  | 
**ReverseGeocoding** | [**UserConfigReverseGeocodingDto**](UserConfigReverseGeocodingDto.md) |  | 
**Server** | [**UserConfigServerDto**](UserConfigServerDto.md) |  | 
**Trash** | [**UserConfigTrashDto**](UserConfigTrashDto.md) |  | 
**User** | [**UserConfigUserDto**](UserConfigUserDto.md) |  | 

## Methods

### NewUserConfigDto

`func NewUserConfigDto(ffmpeg UserConfigFFmpegDto, image UserConfigImageDto, machineLearning UserConfigMachineLearningDto, map_ UserConfigMapDto, notifications UserConfigNotificationsDto, oauth UserConfigOAuthDto, passkey UserConfigPasskeyDto, passwordLogin UserConfigPasswordLoginDto, reverseGeocoding UserConfigReverseGeocodingDto, server UserConfigServerDto, trash UserConfigTrashDto, user UserConfigUserDto, ) *UserConfigDto`

NewUserConfigDto instantiates a new UserConfigDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUserConfigDtoWithDefaults

`func NewUserConfigDtoWithDefaults() *UserConfigDto`

NewUserConfigDtoWithDefaults instantiates a new UserConfigDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFfmpeg

`func (o *UserConfigDto) GetFfmpeg() UserConfigFFmpegDto`

GetFfmpeg returns the Ffmpeg field if non-nil, zero value otherwise.

### GetFfmpegOk

`func (o *UserConfigDto) GetFfmpegOk() (*UserConfigFFmpegDto, bool)`

GetFfmpegOk returns a tuple with the Ffmpeg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFfmpeg

`func (o *UserConfigDto) SetFfmpeg(v UserConfigFFmpegDto)`

SetFfmpeg sets Ffmpeg field to given value.


### GetImage

`func (o *UserConfigDto) GetImage() UserConfigImageDto`

GetImage returns the Image field if non-nil, zero value otherwise.

### GetImageOk

`func (o *UserConfigDto) GetImageOk() (*UserConfigImageDto, bool)`

GetImageOk returns a tuple with the Image field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImage

`func (o *UserConfigDto) SetImage(v UserConfigImageDto)`

SetImage sets Image field to given value.


### GetMachineLearning

`func (o *UserConfigDto) GetMachineLearning() UserConfigMachineLearningDto`

GetMachineLearning returns the MachineLearning field if non-nil, zero value otherwise.

### GetMachineLearningOk

`func (o *UserConfigDto) GetMachineLearningOk() (*UserConfigMachineLearningDto, bool)`

GetMachineLearningOk returns a tuple with the MachineLearning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachineLearning

`func (o *UserConfigDto) SetMachineLearning(v UserConfigMachineLearningDto)`

SetMachineLearning sets MachineLearning field to given value.


### GetMap

`func (o *UserConfigDto) GetMap() UserConfigMapDto`

GetMap returns the Map field if non-nil, zero value otherwise.

### GetMapOk

`func (o *UserConfigDto) GetMapOk() (*UserConfigMapDto, bool)`

GetMapOk returns a tuple with the Map field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMap

`func (o *UserConfigDto) SetMap(v UserConfigMapDto)`

SetMap sets Map field to given value.


### GetNotifications

`func (o *UserConfigDto) GetNotifications() UserConfigNotificationsDto`

GetNotifications returns the Notifications field if non-nil, zero value otherwise.

### GetNotificationsOk

`func (o *UserConfigDto) GetNotificationsOk() (*UserConfigNotificationsDto, bool)`

GetNotificationsOk returns a tuple with the Notifications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotifications

`func (o *UserConfigDto) SetNotifications(v UserConfigNotificationsDto)`

SetNotifications sets Notifications field to given value.


### GetOauth

`func (o *UserConfigDto) GetOauth() UserConfigOAuthDto`

GetOauth returns the Oauth field if non-nil, zero value otherwise.

### GetOauthOk

`func (o *UserConfigDto) GetOauthOk() (*UserConfigOAuthDto, bool)`

GetOauthOk returns a tuple with the Oauth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauth

`func (o *UserConfigDto) SetOauth(v UserConfigOAuthDto)`

SetOauth sets Oauth field to given value.


### GetPasskey

`func (o *UserConfigDto) GetPasskey() UserConfigPasskeyDto`

GetPasskey returns the Passkey field if non-nil, zero value otherwise.

### GetPasskeyOk

`func (o *UserConfigDto) GetPasskeyOk() (*UserConfigPasskeyDto, bool)`

GetPasskeyOk returns a tuple with the Passkey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasskey

`func (o *UserConfigDto) SetPasskey(v UserConfigPasskeyDto)`

SetPasskey sets Passkey field to given value.


### GetPasswordLogin

`func (o *UserConfigDto) GetPasswordLogin() UserConfigPasswordLoginDto`

GetPasswordLogin returns the PasswordLogin field if non-nil, zero value otherwise.

### GetPasswordLoginOk

`func (o *UserConfigDto) GetPasswordLoginOk() (*UserConfigPasswordLoginDto, bool)`

GetPasswordLoginOk returns a tuple with the PasswordLogin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordLogin

`func (o *UserConfigDto) SetPasswordLogin(v UserConfigPasswordLoginDto)`

SetPasswordLogin sets PasswordLogin field to given value.


### GetReverseGeocoding

`func (o *UserConfigDto) GetReverseGeocoding() UserConfigReverseGeocodingDto`

GetReverseGeocoding returns the ReverseGeocoding field if non-nil, zero value otherwise.

### GetReverseGeocodingOk

`func (o *UserConfigDto) GetReverseGeocodingOk() (*UserConfigReverseGeocodingDto, bool)`

GetReverseGeocodingOk returns a tuple with the ReverseGeocoding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReverseGeocoding

`func (o *UserConfigDto) SetReverseGeocoding(v UserConfigReverseGeocodingDto)`

SetReverseGeocoding sets ReverseGeocoding field to given value.


### GetServer

`func (o *UserConfigDto) GetServer() UserConfigServerDto`

GetServer returns the Server field if non-nil, zero value otherwise.

### GetServerOk

`func (o *UserConfigDto) GetServerOk() (*UserConfigServerDto, bool)`

GetServerOk returns a tuple with the Server field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServer

`func (o *UserConfigDto) SetServer(v UserConfigServerDto)`

SetServer sets Server field to given value.


### GetTrash

`func (o *UserConfigDto) GetTrash() UserConfigTrashDto`

GetTrash returns the Trash field if non-nil, zero value otherwise.

### GetTrashOk

`func (o *UserConfigDto) GetTrashOk() (*UserConfigTrashDto, bool)`

GetTrashOk returns a tuple with the Trash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrash

`func (o *UserConfigDto) SetTrash(v UserConfigTrashDto)`

SetTrash sets Trash field to given value.


### GetUser

`func (o *UserConfigDto) GetUser() UserConfigUserDto`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *UserConfigDto) GetUserOk() (*UserConfigUserDto, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *UserConfigDto) SetUser(v UserConfigUserDto)`

SetUser sets User field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


