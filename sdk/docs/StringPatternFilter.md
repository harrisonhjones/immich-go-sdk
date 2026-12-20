# StringPatternFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndsWith** | Pointer to **string** |  | [optional] 
**Eq** | Pointer to **NullableString** |  | [optional] 
**In** | Pointer to **[]string** |  | [optional] 
**Like** | Pointer to **string** |  | [optional] 
**Ne** | Pointer to **NullableString** |  | [optional] 
**NotIn** | Pointer to **[]string** |  | [optional] 
**NotLike** | Pointer to **string** |  | [optional] 
**StartsWith** | Pointer to **string** |  | [optional] 

## Methods

### NewStringPatternFilter

`func NewStringPatternFilter() *StringPatternFilter`

NewStringPatternFilter instantiates a new StringPatternFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStringPatternFilterWithDefaults

`func NewStringPatternFilterWithDefaults() *StringPatternFilter`

NewStringPatternFilterWithDefaults instantiates a new StringPatternFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEndsWith

`func (o *StringPatternFilter) GetEndsWith() string`

GetEndsWith returns the EndsWith field if non-nil, zero value otherwise.

### GetEndsWithOk

`func (o *StringPatternFilter) GetEndsWithOk() (*string, bool)`

GetEndsWithOk returns a tuple with the EndsWith field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsWith

`func (o *StringPatternFilter) SetEndsWith(v string)`

SetEndsWith sets EndsWith field to given value.

### HasEndsWith

`func (o *StringPatternFilter) HasEndsWith() bool`

HasEndsWith returns a boolean if a field has been set.

### GetEq

`func (o *StringPatternFilter) GetEq() string`

GetEq returns the Eq field if non-nil, zero value otherwise.

### GetEqOk

`func (o *StringPatternFilter) GetEqOk() (*string, bool)`

GetEqOk returns a tuple with the Eq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEq

`func (o *StringPatternFilter) SetEq(v string)`

SetEq sets Eq field to given value.

### HasEq

`func (o *StringPatternFilter) HasEq() bool`

HasEq returns a boolean if a field has been set.

### SetEqNil

`func (o *StringPatternFilter) SetEqNil(b bool)`

 SetEqNil sets the value for Eq to be an explicit nil

### UnsetEq
`func (o *StringPatternFilter) UnsetEq()`

UnsetEq ensures that no value is present for Eq, not even an explicit nil
### GetIn

`func (o *StringPatternFilter) GetIn() []string`

GetIn returns the In field if non-nil, zero value otherwise.

### GetInOk

`func (o *StringPatternFilter) GetInOk() (*[]string, bool)`

GetInOk returns a tuple with the In field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIn

`func (o *StringPatternFilter) SetIn(v []string)`

SetIn sets In field to given value.

### HasIn

`func (o *StringPatternFilter) HasIn() bool`

HasIn returns a boolean if a field has been set.

### GetLike

`func (o *StringPatternFilter) GetLike() string`

GetLike returns the Like field if non-nil, zero value otherwise.

### GetLikeOk

`func (o *StringPatternFilter) GetLikeOk() (*string, bool)`

GetLikeOk returns a tuple with the Like field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLike

`func (o *StringPatternFilter) SetLike(v string)`

SetLike sets Like field to given value.

### HasLike

`func (o *StringPatternFilter) HasLike() bool`

HasLike returns a boolean if a field has been set.

### GetNe

`func (o *StringPatternFilter) GetNe() string`

GetNe returns the Ne field if non-nil, zero value otherwise.

### GetNeOk

`func (o *StringPatternFilter) GetNeOk() (*string, bool)`

GetNeOk returns a tuple with the Ne field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNe

`func (o *StringPatternFilter) SetNe(v string)`

SetNe sets Ne field to given value.

### HasNe

`func (o *StringPatternFilter) HasNe() bool`

HasNe returns a boolean if a field has been set.

### SetNeNil

`func (o *StringPatternFilter) SetNeNil(b bool)`

 SetNeNil sets the value for Ne to be an explicit nil

### UnsetNe
`func (o *StringPatternFilter) UnsetNe()`

UnsetNe ensures that no value is present for Ne, not even an explicit nil
### GetNotIn

`func (o *StringPatternFilter) GetNotIn() []string`

GetNotIn returns the NotIn field if non-nil, zero value otherwise.

### GetNotInOk

`func (o *StringPatternFilter) GetNotInOk() (*[]string, bool)`

GetNotInOk returns a tuple with the NotIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotIn

`func (o *StringPatternFilter) SetNotIn(v []string)`

SetNotIn sets NotIn field to given value.

### HasNotIn

`func (o *StringPatternFilter) HasNotIn() bool`

HasNotIn returns a boolean if a field has been set.

### GetNotLike

`func (o *StringPatternFilter) GetNotLike() string`

GetNotLike returns the NotLike field if non-nil, zero value otherwise.

### GetNotLikeOk

`func (o *StringPatternFilter) GetNotLikeOk() (*string, bool)`

GetNotLikeOk returns a tuple with the NotLike field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotLike

`func (o *StringPatternFilter) SetNotLike(v string)`

SetNotLike sets NotLike field to given value.

### HasNotLike

`func (o *StringPatternFilter) HasNotLike() bool`

HasNotLike returns a boolean if a field has been set.

### GetStartsWith

`func (o *StringPatternFilter) GetStartsWith() string`

GetStartsWith returns the StartsWith field if non-nil, zero value otherwise.

### GetStartsWithOk

`func (o *StringPatternFilter) GetStartsWithOk() (*string, bool)`

GetStartsWithOk returns a tuple with the StartsWith field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartsWith

`func (o *StringPatternFilter) SetStartsWith(v string)`

SetStartsWith sets StartsWith field to given value.

### HasStartsWith

`func (o *StringPatternFilter) HasStartsWith() bool`

HasStartsWith returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


