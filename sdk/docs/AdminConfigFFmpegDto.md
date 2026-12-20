# AdminConfigFFmpegDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Accel** | [**TranscodeHWAccel**](TranscodeHWAccel.md) |  | 
**AccelDecode** | **bool** | Accelerated decode | 
**AcceptedAudioCodecs** | [**[]AudioCodec**](AudioCodec.md) | Accepted audio codecs | 
**AcceptedContainers** | [**[]VideoContainer**](VideoContainer.md) | Accepted containers | 
**AcceptedVideoCodecs** | [**[]VideoCodec**](VideoCodec.md) | Accepted video codecs | 
**Bframes** | **int32** | B-frames | 
**CqMode** | [**CQMode**](CQMode.md) |  | 
**Crf** | **int32** | CRF | 
**GopSize** | **int64** | GOP size | 
**MaxBitrate** | **string** | Max bitrate | 
**PreferredHwDevice** | **string** | Preferred hardware device | 
**Preset** | **string** | Preset | 
**Realtime** | [**AdminConfigFFmpegRealtimeDto**](AdminConfigFFmpegRealtimeDto.md) |  | 
**Refs** | **int32** | References | 
**TargetAudioCodec** | [**AudioCodec**](AudioCodec.md) |  | 
**TargetResolution** | **string** | Target resolution | 
**TargetVideoCodec** | [**VideoCodec**](VideoCodec.md) |  | 
**TemporalAQ** | **bool** | Temporal AQ | 
**Threads** | **int64** | Threads | 
**Tonemap** | [**ToneMapping**](ToneMapping.md) |  | 
**Transcode** | [**TranscodePolicy**](TranscodePolicy.md) |  | 
**TwoPass** | **bool** | Two pass | 

## Methods

### NewAdminConfigFFmpegDto

`func NewAdminConfigFFmpegDto(accel TranscodeHWAccel, accelDecode bool, acceptedAudioCodecs []AudioCodec, acceptedContainers []VideoContainer, acceptedVideoCodecs []VideoCodec, bframes int32, cqMode CQMode, crf int32, gopSize int64, maxBitrate string, preferredHwDevice string, preset string, realtime AdminConfigFFmpegRealtimeDto, refs int32, targetAudioCodec AudioCodec, targetResolution string, targetVideoCodec VideoCodec, temporalAQ bool, threads int64, tonemap ToneMapping, transcode TranscodePolicy, twoPass bool, ) *AdminConfigFFmpegDto`

NewAdminConfigFFmpegDto instantiates a new AdminConfigFFmpegDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigFFmpegDtoWithDefaults

`func NewAdminConfigFFmpegDtoWithDefaults() *AdminConfigFFmpegDto`

NewAdminConfigFFmpegDtoWithDefaults instantiates a new AdminConfigFFmpegDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccel

`func (o *AdminConfigFFmpegDto) GetAccel() TranscodeHWAccel`

GetAccel returns the Accel field if non-nil, zero value otherwise.

### GetAccelOk

`func (o *AdminConfigFFmpegDto) GetAccelOk() (*TranscodeHWAccel, bool)`

GetAccelOk returns a tuple with the Accel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccel

`func (o *AdminConfigFFmpegDto) SetAccel(v TranscodeHWAccel)`

SetAccel sets Accel field to given value.


### GetAccelDecode

`func (o *AdminConfigFFmpegDto) GetAccelDecode() bool`

GetAccelDecode returns the AccelDecode field if non-nil, zero value otherwise.

### GetAccelDecodeOk

`func (o *AdminConfigFFmpegDto) GetAccelDecodeOk() (*bool, bool)`

GetAccelDecodeOk returns a tuple with the AccelDecode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccelDecode

`func (o *AdminConfigFFmpegDto) SetAccelDecode(v bool)`

SetAccelDecode sets AccelDecode field to given value.


### GetAcceptedAudioCodecs

`func (o *AdminConfigFFmpegDto) GetAcceptedAudioCodecs() []AudioCodec`

GetAcceptedAudioCodecs returns the AcceptedAudioCodecs field if non-nil, zero value otherwise.

### GetAcceptedAudioCodecsOk

`func (o *AdminConfigFFmpegDto) GetAcceptedAudioCodecsOk() (*[]AudioCodec, bool)`

GetAcceptedAudioCodecsOk returns a tuple with the AcceptedAudioCodecs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAudioCodecs

`func (o *AdminConfigFFmpegDto) SetAcceptedAudioCodecs(v []AudioCodec)`

SetAcceptedAudioCodecs sets AcceptedAudioCodecs field to given value.


### GetAcceptedContainers

`func (o *AdminConfigFFmpegDto) GetAcceptedContainers() []VideoContainer`

GetAcceptedContainers returns the AcceptedContainers field if non-nil, zero value otherwise.

### GetAcceptedContainersOk

`func (o *AdminConfigFFmpegDto) GetAcceptedContainersOk() (*[]VideoContainer, bool)`

GetAcceptedContainersOk returns a tuple with the AcceptedContainers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedContainers

`func (o *AdminConfigFFmpegDto) SetAcceptedContainers(v []VideoContainer)`

SetAcceptedContainers sets AcceptedContainers field to given value.


### GetAcceptedVideoCodecs

`func (o *AdminConfigFFmpegDto) GetAcceptedVideoCodecs() []VideoCodec`

GetAcceptedVideoCodecs returns the AcceptedVideoCodecs field if non-nil, zero value otherwise.

### GetAcceptedVideoCodecsOk

`func (o *AdminConfigFFmpegDto) GetAcceptedVideoCodecsOk() (*[]VideoCodec, bool)`

GetAcceptedVideoCodecsOk returns a tuple with the AcceptedVideoCodecs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedVideoCodecs

`func (o *AdminConfigFFmpegDto) SetAcceptedVideoCodecs(v []VideoCodec)`

SetAcceptedVideoCodecs sets AcceptedVideoCodecs field to given value.


### GetBframes

`func (o *AdminConfigFFmpegDto) GetBframes() int32`

GetBframes returns the Bframes field if non-nil, zero value otherwise.

### GetBframesOk

`func (o *AdminConfigFFmpegDto) GetBframesOk() (*int32, bool)`

GetBframesOk returns a tuple with the Bframes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBframes

`func (o *AdminConfigFFmpegDto) SetBframes(v int32)`

SetBframes sets Bframes field to given value.


### GetCqMode

`func (o *AdminConfigFFmpegDto) GetCqMode() CQMode`

GetCqMode returns the CqMode field if non-nil, zero value otherwise.

### GetCqModeOk

`func (o *AdminConfigFFmpegDto) GetCqModeOk() (*CQMode, bool)`

GetCqModeOk returns a tuple with the CqMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCqMode

`func (o *AdminConfigFFmpegDto) SetCqMode(v CQMode)`

SetCqMode sets CqMode field to given value.


### GetCrf

`func (o *AdminConfigFFmpegDto) GetCrf() int32`

GetCrf returns the Crf field if non-nil, zero value otherwise.

### GetCrfOk

`func (o *AdminConfigFFmpegDto) GetCrfOk() (*int32, bool)`

GetCrfOk returns a tuple with the Crf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCrf

`func (o *AdminConfigFFmpegDto) SetCrf(v int32)`

SetCrf sets Crf field to given value.


### GetGopSize

`func (o *AdminConfigFFmpegDto) GetGopSize() int64`

GetGopSize returns the GopSize field if non-nil, zero value otherwise.

### GetGopSizeOk

`func (o *AdminConfigFFmpegDto) GetGopSizeOk() (*int64, bool)`

GetGopSizeOk returns a tuple with the GopSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGopSize

`func (o *AdminConfigFFmpegDto) SetGopSize(v int64)`

SetGopSize sets GopSize field to given value.


### GetMaxBitrate

`func (o *AdminConfigFFmpegDto) GetMaxBitrate() string`

GetMaxBitrate returns the MaxBitrate field if non-nil, zero value otherwise.

### GetMaxBitrateOk

`func (o *AdminConfigFFmpegDto) GetMaxBitrateOk() (*string, bool)`

GetMaxBitrateOk returns a tuple with the MaxBitrate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxBitrate

`func (o *AdminConfigFFmpegDto) SetMaxBitrate(v string)`

SetMaxBitrate sets MaxBitrate field to given value.


### GetPreferredHwDevice

`func (o *AdminConfigFFmpegDto) GetPreferredHwDevice() string`

GetPreferredHwDevice returns the PreferredHwDevice field if non-nil, zero value otherwise.

### GetPreferredHwDeviceOk

`func (o *AdminConfigFFmpegDto) GetPreferredHwDeviceOk() (*string, bool)`

GetPreferredHwDeviceOk returns a tuple with the PreferredHwDevice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferredHwDevice

`func (o *AdminConfigFFmpegDto) SetPreferredHwDevice(v string)`

SetPreferredHwDevice sets PreferredHwDevice field to given value.


### GetPreset

`func (o *AdminConfigFFmpegDto) GetPreset() string`

GetPreset returns the Preset field if non-nil, zero value otherwise.

### GetPresetOk

`func (o *AdminConfigFFmpegDto) GetPresetOk() (*string, bool)`

GetPresetOk returns a tuple with the Preset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreset

`func (o *AdminConfigFFmpegDto) SetPreset(v string)`

SetPreset sets Preset field to given value.


### GetRealtime

`func (o *AdminConfigFFmpegDto) GetRealtime() AdminConfigFFmpegRealtimeDto`

GetRealtime returns the Realtime field if non-nil, zero value otherwise.

### GetRealtimeOk

`func (o *AdminConfigFFmpegDto) GetRealtimeOk() (*AdminConfigFFmpegRealtimeDto, bool)`

GetRealtimeOk returns a tuple with the Realtime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRealtime

`func (o *AdminConfigFFmpegDto) SetRealtime(v AdminConfigFFmpegRealtimeDto)`

SetRealtime sets Realtime field to given value.


### GetRefs

`func (o *AdminConfigFFmpegDto) GetRefs() int32`

GetRefs returns the Refs field if non-nil, zero value otherwise.

### GetRefsOk

`func (o *AdminConfigFFmpegDto) GetRefsOk() (*int32, bool)`

GetRefsOk returns a tuple with the Refs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefs

`func (o *AdminConfigFFmpegDto) SetRefs(v int32)`

SetRefs sets Refs field to given value.


### GetTargetAudioCodec

`func (o *AdminConfigFFmpegDto) GetTargetAudioCodec() AudioCodec`

GetTargetAudioCodec returns the TargetAudioCodec field if non-nil, zero value otherwise.

### GetTargetAudioCodecOk

`func (o *AdminConfigFFmpegDto) GetTargetAudioCodecOk() (*AudioCodec, bool)`

GetTargetAudioCodecOk returns a tuple with the TargetAudioCodec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetAudioCodec

`func (o *AdminConfigFFmpegDto) SetTargetAudioCodec(v AudioCodec)`

SetTargetAudioCodec sets TargetAudioCodec field to given value.


### GetTargetResolution

`func (o *AdminConfigFFmpegDto) GetTargetResolution() string`

GetTargetResolution returns the TargetResolution field if non-nil, zero value otherwise.

### GetTargetResolutionOk

`func (o *AdminConfigFFmpegDto) GetTargetResolutionOk() (*string, bool)`

GetTargetResolutionOk returns a tuple with the TargetResolution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetResolution

`func (o *AdminConfigFFmpegDto) SetTargetResolution(v string)`

SetTargetResolution sets TargetResolution field to given value.


### GetTargetVideoCodec

`func (o *AdminConfigFFmpegDto) GetTargetVideoCodec() VideoCodec`

GetTargetVideoCodec returns the TargetVideoCodec field if non-nil, zero value otherwise.

### GetTargetVideoCodecOk

`func (o *AdminConfigFFmpegDto) GetTargetVideoCodecOk() (*VideoCodec, bool)`

GetTargetVideoCodecOk returns a tuple with the TargetVideoCodec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetVideoCodec

`func (o *AdminConfigFFmpegDto) SetTargetVideoCodec(v VideoCodec)`

SetTargetVideoCodec sets TargetVideoCodec field to given value.


### GetTemporalAQ

`func (o *AdminConfigFFmpegDto) GetTemporalAQ() bool`

GetTemporalAQ returns the TemporalAQ field if non-nil, zero value otherwise.

### GetTemporalAQOk

`func (o *AdminConfigFFmpegDto) GetTemporalAQOk() (*bool, bool)`

GetTemporalAQOk returns a tuple with the TemporalAQ field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemporalAQ

`func (o *AdminConfigFFmpegDto) SetTemporalAQ(v bool)`

SetTemporalAQ sets TemporalAQ field to given value.


### GetThreads

`func (o *AdminConfigFFmpegDto) GetThreads() int64`

GetThreads returns the Threads field if non-nil, zero value otherwise.

### GetThreadsOk

`func (o *AdminConfigFFmpegDto) GetThreadsOk() (*int64, bool)`

GetThreadsOk returns a tuple with the Threads field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreads

`func (o *AdminConfigFFmpegDto) SetThreads(v int64)`

SetThreads sets Threads field to given value.


### GetTonemap

`func (o *AdminConfigFFmpegDto) GetTonemap() ToneMapping`

GetTonemap returns the Tonemap field if non-nil, zero value otherwise.

### GetTonemapOk

`func (o *AdminConfigFFmpegDto) GetTonemapOk() (*ToneMapping, bool)`

GetTonemapOk returns a tuple with the Tonemap field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTonemap

`func (o *AdminConfigFFmpegDto) SetTonemap(v ToneMapping)`

SetTonemap sets Tonemap field to given value.


### GetTranscode

`func (o *AdminConfigFFmpegDto) GetTranscode() TranscodePolicy`

GetTranscode returns the Transcode field if non-nil, zero value otherwise.

### GetTranscodeOk

`func (o *AdminConfigFFmpegDto) GetTranscodeOk() (*TranscodePolicy, bool)`

GetTranscodeOk returns a tuple with the Transcode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranscode

`func (o *AdminConfigFFmpegDto) SetTranscode(v TranscodePolicy)`

SetTranscode sets Transcode field to given value.


### GetTwoPass

`func (o *AdminConfigFFmpegDto) GetTwoPass() bool`

GetTwoPass returns the TwoPass field if non-nil, zero value otherwise.

### GetTwoPassOk

`func (o *AdminConfigFFmpegDto) GetTwoPassOk() (*bool, bool)`

GetTwoPassOk returns a tuple with the TwoPass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTwoPass

`func (o *AdminConfigFFmpegDto) SetTwoPass(v bool)`

SetTwoPass sets TwoPass field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


