# ServerVersionResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FeatureLevel** | **int64** | Highest feature level supported by the server, which increments independently of the release version | 
**Major** | **int64** | Major version number | 
**Minor** | **int64** | Minor version number | 
**Patch** | **int64** | Patch version number | 
**Prerelease** | **NullableInt64** | Pre-release version number | 

## Methods

### NewServerVersionResponseDto

`func NewServerVersionResponseDto(featureLevel int64, major int64, minor int64, patch int64, prerelease NullableInt64, ) *ServerVersionResponseDto`

NewServerVersionResponseDto instantiates a new ServerVersionResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerVersionResponseDtoWithDefaults

`func NewServerVersionResponseDtoWithDefaults() *ServerVersionResponseDto`

NewServerVersionResponseDtoWithDefaults instantiates a new ServerVersionResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFeatureLevel

`func (o *ServerVersionResponseDto) GetFeatureLevel() int64`

GetFeatureLevel returns the FeatureLevel field if non-nil, zero value otherwise.

### GetFeatureLevelOk

`func (o *ServerVersionResponseDto) GetFeatureLevelOk() (*int64, bool)`

GetFeatureLevelOk returns a tuple with the FeatureLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatureLevel

`func (o *ServerVersionResponseDto) SetFeatureLevel(v int64)`

SetFeatureLevel sets FeatureLevel field to given value.


### GetMajor

`func (o *ServerVersionResponseDto) GetMajor() int64`

GetMajor returns the Major field if non-nil, zero value otherwise.

### GetMajorOk

`func (o *ServerVersionResponseDto) GetMajorOk() (*int64, bool)`

GetMajorOk returns a tuple with the Major field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMajor

`func (o *ServerVersionResponseDto) SetMajor(v int64)`

SetMajor sets Major field to given value.


### GetMinor

`func (o *ServerVersionResponseDto) GetMinor() int64`

GetMinor returns the Minor field if non-nil, zero value otherwise.

### GetMinorOk

`func (o *ServerVersionResponseDto) GetMinorOk() (*int64, bool)`

GetMinorOk returns a tuple with the Minor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinor

`func (o *ServerVersionResponseDto) SetMinor(v int64)`

SetMinor sets Minor field to given value.


### GetPatch

`func (o *ServerVersionResponseDto) GetPatch() int64`

GetPatch returns the Patch field if non-nil, zero value otherwise.

### GetPatchOk

`func (o *ServerVersionResponseDto) GetPatchOk() (*int64, bool)`

GetPatchOk returns a tuple with the Patch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatch

`func (o *ServerVersionResponseDto) SetPatch(v int64)`

SetPatch sets Patch field to given value.


### GetPrerelease

`func (o *ServerVersionResponseDto) GetPrerelease() int64`

GetPrerelease returns the Prerelease field if non-nil, zero value otherwise.

### GetPrereleaseOk

`func (o *ServerVersionResponseDto) GetPrereleaseOk() (*int64, bool)`

GetPrereleaseOk returns a tuple with the Prerelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrerelease

`func (o *ServerVersionResponseDto) SetPrerelease(v int64)`

SetPrerelease sets Prerelease field to given value.


### SetPrereleaseNil

`func (o *ServerVersionResponseDto) SetPrereleaseNil(b bool)`

 SetPrereleaseNil sets the value for Prerelease to be an explicit nil

### UnsetPrerelease
`func (o *ServerVersionResponseDto) UnsetPrerelease()`

UnsetPrerelease ensures that no value is present for Prerelease, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


