# AdminConfigMachineLearningDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AvailabilityChecks** | [**AdminConfigMachineLearningAvailabilityChecksDto**](AdminConfigMachineLearningAvailabilityChecksDto.md) |  | 
**Clip** | [**AdminConfigClipDto**](AdminConfigClipDto.md) |  | 
**DuplicateDetection** | [**AdminConfigDuplicateDetectionDto**](AdminConfigDuplicateDetectionDto.md) |  | 
**Enabled** | **bool** | Enabled | 
**FacialRecognition** | [**AdminConfigFacialRecognitionDto**](AdminConfigFacialRecognitionDto.md) |  | 
**Ocr** | [**AdminConfigOcrDto**](AdminConfigOcrDto.md) |  | 
**Urls** | **[]string** | ML service URLs | 

## Methods

### NewAdminConfigMachineLearningDto

`func NewAdminConfigMachineLearningDto(availabilityChecks AdminConfigMachineLearningAvailabilityChecksDto, clip AdminConfigClipDto, duplicateDetection AdminConfigDuplicateDetectionDto, enabled bool, facialRecognition AdminConfigFacialRecognitionDto, ocr AdminConfigOcrDto, urls []string, ) *AdminConfigMachineLearningDto`

NewAdminConfigMachineLearningDto instantiates a new AdminConfigMachineLearningDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigMachineLearningDtoWithDefaults

`func NewAdminConfigMachineLearningDtoWithDefaults() *AdminConfigMachineLearningDto`

NewAdminConfigMachineLearningDtoWithDefaults instantiates a new AdminConfigMachineLearningDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAvailabilityChecks

`func (o *AdminConfigMachineLearningDto) GetAvailabilityChecks() AdminConfigMachineLearningAvailabilityChecksDto`

GetAvailabilityChecks returns the AvailabilityChecks field if non-nil, zero value otherwise.

### GetAvailabilityChecksOk

`func (o *AdminConfigMachineLearningDto) GetAvailabilityChecksOk() (*AdminConfigMachineLearningAvailabilityChecksDto, bool)`

GetAvailabilityChecksOk returns a tuple with the AvailabilityChecks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailabilityChecks

`func (o *AdminConfigMachineLearningDto) SetAvailabilityChecks(v AdminConfigMachineLearningAvailabilityChecksDto)`

SetAvailabilityChecks sets AvailabilityChecks field to given value.


### GetClip

`func (o *AdminConfigMachineLearningDto) GetClip() AdminConfigClipDto`

GetClip returns the Clip field if non-nil, zero value otherwise.

### GetClipOk

`func (o *AdminConfigMachineLearningDto) GetClipOk() (*AdminConfigClipDto, bool)`

GetClipOk returns a tuple with the Clip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClip

`func (o *AdminConfigMachineLearningDto) SetClip(v AdminConfigClipDto)`

SetClip sets Clip field to given value.


### GetDuplicateDetection

`func (o *AdminConfigMachineLearningDto) GetDuplicateDetection() AdminConfigDuplicateDetectionDto`

GetDuplicateDetection returns the DuplicateDetection field if non-nil, zero value otherwise.

### GetDuplicateDetectionOk

`func (o *AdminConfigMachineLearningDto) GetDuplicateDetectionOk() (*AdminConfigDuplicateDetectionDto, bool)`

GetDuplicateDetectionOk returns a tuple with the DuplicateDetection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuplicateDetection

`func (o *AdminConfigMachineLearningDto) SetDuplicateDetection(v AdminConfigDuplicateDetectionDto)`

SetDuplicateDetection sets DuplicateDetection field to given value.


### GetEnabled

`func (o *AdminConfigMachineLearningDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigMachineLearningDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigMachineLearningDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetFacialRecognition

`func (o *AdminConfigMachineLearningDto) GetFacialRecognition() AdminConfigFacialRecognitionDto`

GetFacialRecognition returns the FacialRecognition field if non-nil, zero value otherwise.

### GetFacialRecognitionOk

`func (o *AdminConfigMachineLearningDto) GetFacialRecognitionOk() (*AdminConfigFacialRecognitionDto, bool)`

GetFacialRecognitionOk returns a tuple with the FacialRecognition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFacialRecognition

`func (o *AdminConfigMachineLearningDto) SetFacialRecognition(v AdminConfigFacialRecognitionDto)`

SetFacialRecognition sets FacialRecognition field to given value.


### GetOcr

`func (o *AdminConfigMachineLearningDto) GetOcr() AdminConfigOcrDto`

GetOcr returns the Ocr field if non-nil, zero value otherwise.

### GetOcrOk

`func (o *AdminConfigMachineLearningDto) GetOcrOk() (*AdminConfigOcrDto, bool)`

GetOcrOk returns a tuple with the Ocr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOcr

`func (o *AdminConfigMachineLearningDto) SetOcr(v AdminConfigOcrDto)`

SetOcr sets Ocr field to given value.


### GetUrls

`func (o *AdminConfigMachineLearningDto) GetUrls() []string`

GetUrls returns the Urls field if non-nil, zero value otherwise.

### GetUrlsOk

`func (o *AdminConfigMachineLearningDto) GetUrlsOk() (*[]string, bool)`

GetUrlsOk returns a tuple with the Urls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrls

`func (o *AdminConfigMachineLearningDto) SetUrls(v []string)`

SetUrls sets Urls field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


