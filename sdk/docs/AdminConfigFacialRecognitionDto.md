# AdminConfigFacialRecognitionDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Whether the task is enabled | 
**MaxDistance** | **float64** | Maximum distance threshold for face recognition | 
**MinFaces** | **int64** | Minimum number of faces required for recognition | 
**MinScore** | **float64** | Minimum confidence score for face detection | 
**ModelName** | **string** | Name of the model to use | 

## Methods

### NewAdminConfigFacialRecognitionDto

`func NewAdminConfigFacialRecognitionDto(enabled bool, maxDistance float64, minFaces int64, minScore float64, modelName string, ) *AdminConfigFacialRecognitionDto`

NewAdminConfigFacialRecognitionDto instantiates a new AdminConfigFacialRecognitionDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigFacialRecognitionDtoWithDefaults

`func NewAdminConfigFacialRecognitionDtoWithDefaults() *AdminConfigFacialRecognitionDto`

NewAdminConfigFacialRecognitionDtoWithDefaults instantiates a new AdminConfigFacialRecognitionDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *AdminConfigFacialRecognitionDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigFacialRecognitionDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigFacialRecognitionDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetMaxDistance

`func (o *AdminConfigFacialRecognitionDto) GetMaxDistance() float64`

GetMaxDistance returns the MaxDistance field if non-nil, zero value otherwise.

### GetMaxDistanceOk

`func (o *AdminConfigFacialRecognitionDto) GetMaxDistanceOk() (*float64, bool)`

GetMaxDistanceOk returns a tuple with the MaxDistance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxDistance

`func (o *AdminConfigFacialRecognitionDto) SetMaxDistance(v float64)`

SetMaxDistance sets MaxDistance field to given value.


### GetMinFaces

`func (o *AdminConfigFacialRecognitionDto) GetMinFaces() int64`

GetMinFaces returns the MinFaces field if non-nil, zero value otherwise.

### GetMinFacesOk

`func (o *AdminConfigFacialRecognitionDto) GetMinFacesOk() (*int64, bool)`

GetMinFacesOk returns a tuple with the MinFaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinFaces

`func (o *AdminConfigFacialRecognitionDto) SetMinFaces(v int64)`

SetMinFaces sets MinFaces field to given value.


### GetMinScore

`func (o *AdminConfigFacialRecognitionDto) GetMinScore() float64`

GetMinScore returns the MinScore field if non-nil, zero value otherwise.

### GetMinScoreOk

`func (o *AdminConfigFacialRecognitionDto) GetMinScoreOk() (*float64, bool)`

GetMinScoreOk returns a tuple with the MinScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinScore

`func (o *AdminConfigFacialRecognitionDto) SetMinScore(v float64)`

SetMinScore sets MinScore field to given value.


### GetModelName

`func (o *AdminConfigFacialRecognitionDto) GetModelName() string`

GetModelName returns the ModelName field if non-nil, zero value otherwise.

### GetModelNameOk

`func (o *AdminConfigFacialRecognitionDto) GetModelNameOk() (*string, bool)`

GetModelNameOk returns a tuple with the ModelName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelName

`func (o *AdminConfigFacialRecognitionDto) SetModelName(v string)`

SetModelName sets ModelName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


