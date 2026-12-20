# TagUpdateDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Color** | Pointer to **NullableString** | Tag color (hex) | [optional] 
**Name** | Pointer to **string** | Tag name | [optional] 

## Methods

### NewTagUpdateDto

`func NewTagUpdateDto() *TagUpdateDto`

NewTagUpdateDto instantiates a new TagUpdateDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTagUpdateDtoWithDefaults

`func NewTagUpdateDtoWithDefaults() *TagUpdateDto`

NewTagUpdateDtoWithDefaults instantiates a new TagUpdateDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetColor

`func (o *TagUpdateDto) GetColor() string`

GetColor returns the Color field if non-nil, zero value otherwise.

### GetColorOk

`func (o *TagUpdateDto) GetColorOk() (*string, bool)`

GetColorOk returns a tuple with the Color field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColor

`func (o *TagUpdateDto) SetColor(v string)`

SetColor sets Color field to given value.

### HasColor

`func (o *TagUpdateDto) HasColor() bool`

HasColor returns a boolean if a field has been set.

### SetColorNil

`func (o *TagUpdateDto) SetColorNil(b bool)`

 SetColorNil sets the value for Color to be an explicit nil

### UnsetColor
`func (o *TagUpdateDto) UnsetColor()`

UnsetColor ensures that no value is present for Color, not even an explicit nil
### GetName

`func (o *TagUpdateDto) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TagUpdateDto) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TagUpdateDto) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *TagUpdateDto) HasName() bool`

HasName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


