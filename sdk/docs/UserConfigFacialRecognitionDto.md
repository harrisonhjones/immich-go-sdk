# UserConfigFacialRecognitionDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Whether the task is enabled | 
**MinFaces** | **int64** | Minimum number of faces required for recognition | 

## Methods

### NewUserConfigFacialRecognitionDto

`func NewUserConfigFacialRecognitionDto(enabled bool, minFaces int64, ) *UserConfigFacialRecognitionDto`

NewUserConfigFacialRecognitionDto instantiates a new UserConfigFacialRecognitionDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUserConfigFacialRecognitionDtoWithDefaults

`func NewUserConfigFacialRecognitionDtoWithDefaults() *UserConfigFacialRecognitionDto`

NewUserConfigFacialRecognitionDtoWithDefaults instantiates a new UserConfigFacialRecognitionDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *UserConfigFacialRecognitionDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UserConfigFacialRecognitionDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UserConfigFacialRecognitionDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetMinFaces

`func (o *UserConfigFacialRecognitionDto) GetMinFaces() int64`

GetMinFaces returns the MinFaces field if non-nil, zero value otherwise.

### GetMinFacesOk

`func (o *UserConfigFacialRecognitionDto) GetMinFacesOk() (*int64, bool)`

GetMinFacesOk returns a tuple with the MinFaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinFaces

`func (o *UserConfigFacialRecognitionDto) SetMinFaces(v int64)`

SetMinFaces sets MinFaces field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


