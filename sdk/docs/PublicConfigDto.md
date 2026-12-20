# PublicConfigDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ffmpeg** | [**PublicConfigFFmpegDto**](PublicConfigFFmpegDto.md) |  | 
**Map** | [**PublicConfigMapDto**](PublicConfigMapDto.md) |  | 
**Oauth** | [**PublicConfigOAuthDto**](PublicConfigOAuthDto.md) |  | 
**Passkey** | [**PublicConfigPasskeyDto**](PublicConfigPasskeyDto.md) |  | 
**PasswordLogin** | [**PublicConfigPasswordLoginDto**](PublicConfigPasswordLoginDto.md) |  | 
**Server** | [**PublicConfigServerDto**](PublicConfigServerDto.md) |  | 

## Methods

### NewPublicConfigDto

`func NewPublicConfigDto(ffmpeg PublicConfigFFmpegDto, map_ PublicConfigMapDto, oauth PublicConfigOAuthDto, passkey PublicConfigPasskeyDto, passwordLogin PublicConfigPasswordLoginDto, server PublicConfigServerDto, ) *PublicConfigDto`

NewPublicConfigDto instantiates a new PublicConfigDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPublicConfigDtoWithDefaults

`func NewPublicConfigDtoWithDefaults() *PublicConfigDto`

NewPublicConfigDtoWithDefaults instantiates a new PublicConfigDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFfmpeg

`func (o *PublicConfigDto) GetFfmpeg() PublicConfigFFmpegDto`

GetFfmpeg returns the Ffmpeg field if non-nil, zero value otherwise.

### GetFfmpegOk

`func (o *PublicConfigDto) GetFfmpegOk() (*PublicConfigFFmpegDto, bool)`

GetFfmpegOk returns a tuple with the Ffmpeg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFfmpeg

`func (o *PublicConfigDto) SetFfmpeg(v PublicConfigFFmpegDto)`

SetFfmpeg sets Ffmpeg field to given value.


### GetMap

`func (o *PublicConfigDto) GetMap() PublicConfigMapDto`

GetMap returns the Map field if non-nil, zero value otherwise.

### GetMapOk

`func (o *PublicConfigDto) GetMapOk() (*PublicConfigMapDto, bool)`

GetMapOk returns a tuple with the Map field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMap

`func (o *PublicConfigDto) SetMap(v PublicConfigMapDto)`

SetMap sets Map field to given value.


### GetOauth

`func (o *PublicConfigDto) GetOauth() PublicConfigOAuthDto`

GetOauth returns the Oauth field if non-nil, zero value otherwise.

### GetOauthOk

`func (o *PublicConfigDto) GetOauthOk() (*PublicConfigOAuthDto, bool)`

GetOauthOk returns a tuple with the Oauth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauth

`func (o *PublicConfigDto) SetOauth(v PublicConfigOAuthDto)`

SetOauth sets Oauth field to given value.


### GetPasskey

`func (o *PublicConfigDto) GetPasskey() PublicConfigPasskeyDto`

GetPasskey returns the Passkey field if non-nil, zero value otherwise.

### GetPasskeyOk

`func (o *PublicConfigDto) GetPasskeyOk() (*PublicConfigPasskeyDto, bool)`

GetPasskeyOk returns a tuple with the Passkey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasskey

`func (o *PublicConfigDto) SetPasskey(v PublicConfigPasskeyDto)`

SetPasskey sets Passkey field to given value.


### GetPasswordLogin

`func (o *PublicConfigDto) GetPasswordLogin() PublicConfigPasswordLoginDto`

GetPasswordLogin returns the PasswordLogin field if non-nil, zero value otherwise.

### GetPasswordLoginOk

`func (o *PublicConfigDto) GetPasswordLoginOk() (*PublicConfigPasswordLoginDto, bool)`

GetPasswordLoginOk returns a tuple with the PasswordLogin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordLogin

`func (o *PublicConfigDto) SetPasswordLogin(v PublicConfigPasswordLoginDto)`

SetPasswordLogin sets PasswordLogin field to given value.


### GetServer

`func (o *PublicConfigDto) GetServer() PublicConfigServerDto`

GetServer returns the Server field if non-nil, zero value otherwise.

### GetServerOk

`func (o *PublicConfigDto) GetServerOk() (*PublicConfigServerDto, bool)`

GetServerOk returns a tuple with the Server field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServer

`func (o *PublicConfigDto) SetServer(v PublicConfigServerDto)`

SetServer sets Server field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


