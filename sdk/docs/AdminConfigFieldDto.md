# AdminConfigFieldDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EnvName** | **string** | Environment variable that overrides the property | 
**IsEditable** | **bool** | Whether the value can be changed, which is false when the config file or an environment variable sets it | 
**Key** | **string** | Dotted path of the property, for example \&quot;ffmpeg.crf\&quot; | 
**Sources** | [**[]AdminConfigFieldSourceDto**](AdminConfigFieldSourceDto.md) | Every source that defines the property, lowest priority first | 
**Value** | **interface{}** | Effective value | 

## Methods

### NewAdminConfigFieldDto

`func NewAdminConfigFieldDto(envName string, isEditable bool, key string, sources []AdminConfigFieldSourceDto, value interface{}, ) *AdminConfigFieldDto`

NewAdminConfigFieldDto instantiates a new AdminConfigFieldDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigFieldDtoWithDefaults

`func NewAdminConfigFieldDtoWithDefaults() *AdminConfigFieldDto`

NewAdminConfigFieldDtoWithDefaults instantiates a new AdminConfigFieldDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnvName

`func (o *AdminConfigFieldDto) GetEnvName() string`

GetEnvName returns the EnvName field if non-nil, zero value otherwise.

### GetEnvNameOk

`func (o *AdminConfigFieldDto) GetEnvNameOk() (*string, bool)`

GetEnvNameOk returns a tuple with the EnvName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvName

`func (o *AdminConfigFieldDto) SetEnvName(v string)`

SetEnvName sets EnvName field to given value.


### GetIsEditable

`func (o *AdminConfigFieldDto) GetIsEditable() bool`

GetIsEditable returns the IsEditable field if non-nil, zero value otherwise.

### GetIsEditableOk

`func (o *AdminConfigFieldDto) GetIsEditableOk() (*bool, bool)`

GetIsEditableOk returns a tuple with the IsEditable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsEditable

`func (o *AdminConfigFieldDto) SetIsEditable(v bool)`

SetIsEditable sets IsEditable field to given value.


### GetKey

`func (o *AdminConfigFieldDto) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AdminConfigFieldDto) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AdminConfigFieldDto) SetKey(v string)`

SetKey sets Key field to given value.


### GetSources

`func (o *AdminConfigFieldDto) GetSources() []AdminConfigFieldSourceDto`

GetSources returns the Sources field if non-nil, zero value otherwise.

### GetSourcesOk

`func (o *AdminConfigFieldDto) GetSourcesOk() (*[]AdminConfigFieldSourceDto, bool)`

GetSourcesOk returns a tuple with the Sources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSources

`func (o *AdminConfigFieldDto) SetSources(v []AdminConfigFieldSourceDto)`

SetSources sets Sources field to given value.


### GetValue

`func (o *AdminConfigFieldDto) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AdminConfigFieldDto) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AdminConfigFieldDto) SetValue(v interface{})`

SetValue sets Value field to given value.


### SetValueNil

`func (o *AdminConfigFieldDto) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AdminConfigFieldDto) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


