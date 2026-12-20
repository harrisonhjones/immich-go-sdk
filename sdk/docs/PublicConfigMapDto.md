# PublicConfigMapDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DarkStyle** | **string** | Dark map style URL | 
**Enabled** | **bool** | Enabled | 
**LightStyle** | **string** | Light map style URL | 

## Methods

### NewPublicConfigMapDto

`func NewPublicConfigMapDto(darkStyle string, enabled bool, lightStyle string, ) *PublicConfigMapDto`

NewPublicConfigMapDto instantiates a new PublicConfigMapDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPublicConfigMapDtoWithDefaults

`func NewPublicConfigMapDtoWithDefaults() *PublicConfigMapDto`

NewPublicConfigMapDtoWithDefaults instantiates a new PublicConfigMapDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDarkStyle

`func (o *PublicConfigMapDto) GetDarkStyle() string`

GetDarkStyle returns the DarkStyle field if non-nil, zero value otherwise.

### GetDarkStyleOk

`func (o *PublicConfigMapDto) GetDarkStyleOk() (*string, bool)`

GetDarkStyleOk returns a tuple with the DarkStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDarkStyle

`func (o *PublicConfigMapDto) SetDarkStyle(v string)`

SetDarkStyle sets DarkStyle field to given value.


### GetEnabled

`func (o *PublicConfigMapDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *PublicConfigMapDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *PublicConfigMapDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetLightStyle

`func (o *PublicConfigMapDto) GetLightStyle() string`

GetLightStyle returns the LightStyle field if non-nil, zero value otherwise.

### GetLightStyleOk

`func (o *PublicConfigMapDto) GetLightStyleOk() (*string, bool)`

GetLightStyleOk returns a tuple with the LightStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLightStyle

`func (o *PublicConfigMapDto) SetLightStyle(v string)`

SetLightStyle sets LightStyle field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


