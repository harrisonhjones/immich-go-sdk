# UserConfigMachineLearningDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Clip** | [**UserConfigClipDto**](UserConfigClipDto.md) |  | 
**DuplicateDetection** | [**UserConfigDuplicateDetectionDto**](UserConfigDuplicateDetectionDto.md) |  | 
**Enabled** | **bool** | Enabled | 
**FacialRecognition** | [**UserConfigFacialRecognitionDto**](UserConfigFacialRecognitionDto.md) |  | 
**Ocr** | [**UserConfigOcrDto**](UserConfigOcrDto.md) |  | 

## Methods

### NewUserConfigMachineLearningDto

`func NewUserConfigMachineLearningDto(clip UserConfigClipDto, duplicateDetection UserConfigDuplicateDetectionDto, enabled bool, facialRecognition UserConfigFacialRecognitionDto, ocr UserConfigOcrDto, ) *UserConfigMachineLearningDto`

NewUserConfigMachineLearningDto instantiates a new UserConfigMachineLearningDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUserConfigMachineLearningDtoWithDefaults

`func NewUserConfigMachineLearningDtoWithDefaults() *UserConfigMachineLearningDto`

NewUserConfigMachineLearningDtoWithDefaults instantiates a new UserConfigMachineLearningDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClip

`func (o *UserConfigMachineLearningDto) GetClip() UserConfigClipDto`

GetClip returns the Clip field if non-nil, zero value otherwise.

### GetClipOk

`func (o *UserConfigMachineLearningDto) GetClipOk() (*UserConfigClipDto, bool)`

GetClipOk returns a tuple with the Clip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClip

`func (o *UserConfigMachineLearningDto) SetClip(v UserConfigClipDto)`

SetClip sets Clip field to given value.


### GetDuplicateDetection

`func (o *UserConfigMachineLearningDto) GetDuplicateDetection() UserConfigDuplicateDetectionDto`

GetDuplicateDetection returns the DuplicateDetection field if non-nil, zero value otherwise.

### GetDuplicateDetectionOk

`func (o *UserConfigMachineLearningDto) GetDuplicateDetectionOk() (*UserConfigDuplicateDetectionDto, bool)`

GetDuplicateDetectionOk returns a tuple with the DuplicateDetection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuplicateDetection

`func (o *UserConfigMachineLearningDto) SetDuplicateDetection(v UserConfigDuplicateDetectionDto)`

SetDuplicateDetection sets DuplicateDetection field to given value.


### GetEnabled

`func (o *UserConfigMachineLearningDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UserConfigMachineLearningDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UserConfigMachineLearningDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetFacialRecognition

`func (o *UserConfigMachineLearningDto) GetFacialRecognition() UserConfigFacialRecognitionDto`

GetFacialRecognition returns the FacialRecognition field if non-nil, zero value otherwise.

### GetFacialRecognitionOk

`func (o *UserConfigMachineLearningDto) GetFacialRecognitionOk() (*UserConfigFacialRecognitionDto, bool)`

GetFacialRecognitionOk returns a tuple with the FacialRecognition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFacialRecognition

`func (o *UserConfigMachineLearningDto) SetFacialRecognition(v UserConfigFacialRecognitionDto)`

SetFacialRecognition sets FacialRecognition field to given value.


### GetOcr

`func (o *UserConfigMachineLearningDto) GetOcr() UserConfigOcrDto`

GetOcr returns the Ocr field if non-nil, zero value otherwise.

### GetOcrOk

`func (o *UserConfigMachineLearningDto) GetOcrOk() (*UserConfigOcrDto, bool)`

GetOcrOk returns a tuple with the Ocr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOcr

`func (o *UserConfigMachineLearningDto) SetOcr(v UserConfigOcrDto)`

SetOcr sets Ocr field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


