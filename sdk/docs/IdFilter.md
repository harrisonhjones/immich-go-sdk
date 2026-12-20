# IdFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Eq** | Pointer to **string** |  | [optional] 
**Ne** | Pointer to **string** |  | [optional] 

## Methods

### NewIdFilter

`func NewIdFilter() *IdFilter`

NewIdFilter instantiates a new IdFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIdFilterWithDefaults

`func NewIdFilterWithDefaults() *IdFilter`

NewIdFilterWithDefaults instantiates a new IdFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEq

`func (o *IdFilter) GetEq() string`

GetEq returns the Eq field if non-nil, zero value otherwise.

### GetEqOk

`func (o *IdFilter) GetEqOk() (*string, bool)`

GetEqOk returns a tuple with the Eq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEq

`func (o *IdFilter) SetEq(v string)`

SetEq sets Eq field to given value.

### HasEq

`func (o *IdFilter) HasEq() bool`

HasEq returns a boolean if a field has been set.

### GetNe

`func (o *IdFilter) GetNe() string`

GetNe returns the Ne field if non-nil, zero value otherwise.

### GetNeOk

`func (o *IdFilter) GetNeOk() (*string, bool)`

GetNeOk returns a tuple with the Ne field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNe

`func (o *IdFilter) SetNe(v string)`

SetNe sets Ne field to given value.

### HasNe

`func (o *IdFilter) HasNe() bool`

HasNe returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


