# AdminConfigFFmpegRealtimeDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Enable real-time HLS transcoding (alpha) | 
**Resolutions** | [**[]HlsVideoResolution**](HlsVideoResolution.md) | Resolutions to use for real-time HLS transcoding | 
**VideoCodecs** | [**[]VideoCodec**](VideoCodec.md) | Video codecs to use for real-time HLS transcoding | 

## Methods

### NewAdminConfigFFmpegRealtimeDto

`func NewAdminConfigFFmpegRealtimeDto(enabled bool, resolutions []HlsVideoResolution, videoCodecs []VideoCodec, ) *AdminConfigFFmpegRealtimeDto`

NewAdminConfigFFmpegRealtimeDto instantiates a new AdminConfigFFmpegRealtimeDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigFFmpegRealtimeDtoWithDefaults

`func NewAdminConfigFFmpegRealtimeDtoWithDefaults() *AdminConfigFFmpegRealtimeDto`

NewAdminConfigFFmpegRealtimeDtoWithDefaults instantiates a new AdminConfigFFmpegRealtimeDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *AdminConfigFFmpegRealtimeDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigFFmpegRealtimeDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigFFmpegRealtimeDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetResolutions

`func (o *AdminConfigFFmpegRealtimeDto) GetResolutions() []HlsVideoResolution`

GetResolutions returns the Resolutions field if non-nil, zero value otherwise.

### GetResolutionsOk

`func (o *AdminConfigFFmpegRealtimeDto) GetResolutionsOk() (*[]HlsVideoResolution, bool)`

GetResolutionsOk returns a tuple with the Resolutions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolutions

`func (o *AdminConfigFFmpegRealtimeDto) SetResolutions(v []HlsVideoResolution)`

SetResolutions sets Resolutions field to given value.


### GetVideoCodecs

`func (o *AdminConfigFFmpegRealtimeDto) GetVideoCodecs() []VideoCodec`

GetVideoCodecs returns the VideoCodecs field if non-nil, zero value otherwise.

### GetVideoCodecsOk

`func (o *AdminConfigFFmpegRealtimeDto) GetVideoCodecsOk() (*[]VideoCodec, bool)`

GetVideoCodecsOk returns a tuple with the VideoCodecs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVideoCodecs

`func (o *AdminConfigFFmpegRealtimeDto) SetVideoCodecs(v []VideoCodec)`

SetVideoCodecs sets VideoCodecs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


