# AdminConfigFieldSourceDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Source** | [**ConfigSource**](ConfigSource.md) |  | 
**Value** | **interface{}** | Value defined by this source | 

## Methods

### NewAdminConfigFieldSourceDto

`func NewAdminConfigFieldSourceDto(source ConfigSource, value interface{}, ) *AdminConfigFieldSourceDto`

NewAdminConfigFieldSourceDto instantiates a new AdminConfigFieldSourceDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigFieldSourceDtoWithDefaults

`func NewAdminConfigFieldSourceDtoWithDefaults() *AdminConfigFieldSourceDto`

NewAdminConfigFieldSourceDtoWithDefaults instantiates a new AdminConfigFieldSourceDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSource

`func (o *AdminConfigFieldSourceDto) GetSource() ConfigSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *AdminConfigFieldSourceDto) GetSourceOk() (*ConfigSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *AdminConfigFieldSourceDto) SetSource(v ConfigSource)`

SetSource sets Source field to given value.


### GetValue

`func (o *AdminConfigFieldSourceDto) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AdminConfigFieldSourceDto) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AdminConfigFieldSourceDto) SetValue(v interface{})`

SetValue sets Value field to given value.


### SetValueNil

`func (o *AdminConfigFieldSourceDto) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AdminConfigFieldSourceDto) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


