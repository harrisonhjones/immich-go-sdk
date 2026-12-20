# UserConfigMapDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DarkStyle** | **string** | Dark map style URL | 
**Enabled** | **bool** | Enabled | 
**LightStyle** | **string** | Light map style URL | 

## Methods

### NewUserConfigMapDto

`func NewUserConfigMapDto(darkStyle string, enabled bool, lightStyle string, ) *UserConfigMapDto`

NewUserConfigMapDto instantiates a new UserConfigMapDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUserConfigMapDtoWithDefaults

`func NewUserConfigMapDtoWithDefaults() *UserConfigMapDto`

NewUserConfigMapDtoWithDefaults instantiates a new UserConfigMapDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDarkStyle

`func (o *UserConfigMapDto) GetDarkStyle() string`

GetDarkStyle returns the DarkStyle field if non-nil, zero value otherwise.

### GetDarkStyleOk

`func (o *UserConfigMapDto) GetDarkStyleOk() (*string, bool)`

GetDarkStyleOk returns a tuple with the DarkStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDarkStyle

`func (o *UserConfigMapDto) SetDarkStyle(v string)`

SetDarkStyle sets DarkStyle field to given value.


### GetEnabled

`func (o *UserConfigMapDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UserConfigMapDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UserConfigMapDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetLightStyle

`func (o *UserConfigMapDto) GetLightStyle() string`

GetLightStyle returns the LightStyle field if non-nil, zero value otherwise.

### GetLightStyleOk

`func (o *UserConfigMapDto) GetLightStyleOk() (*string, bool)`

GetLightStyleOk returns a tuple with the LightStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLightStyle

`func (o *UserConfigMapDto) SetLightStyle(v string)`

SetLightStyle sets LightStyle field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


