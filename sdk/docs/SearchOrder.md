# SearchOrder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Direction** | Pointer to [**AssetOrder**](AssetOrder.md) |  | [optional] [default to ASSETORDER_DESC]
**Field** | Pointer to [**SearchOrderField**](SearchOrderField.md) |  | [optional] [default to SEARCHORDERFIELD_FILE_CREATED_AT]

## Methods

### NewSearchOrder

`func NewSearchOrder() *SearchOrder`

NewSearchOrder instantiates a new SearchOrder object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchOrderWithDefaults

`func NewSearchOrderWithDefaults() *SearchOrder`

NewSearchOrderWithDefaults instantiates a new SearchOrder object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDirection

`func (o *SearchOrder) GetDirection() AssetOrder`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *SearchOrder) GetDirectionOk() (*AssetOrder, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *SearchOrder) SetDirection(v AssetOrder)`

SetDirection sets Direction field to given value.

### HasDirection

`func (o *SearchOrder) HasDirection() bool`

HasDirection returns a boolean if a field has been set.

### GetField

`func (o *SearchOrder) GetField() SearchOrderField`

GetField returns the Field field if non-nil, zero value otherwise.

### GetFieldOk

`func (o *SearchOrder) GetFieldOk() (*SearchOrderField, bool)`

GetFieldOk returns a tuple with the Field field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetField

`func (o *SearchOrder) SetField(v SearchOrderField)`

SetField sets Field field to given value.

### HasField

`func (o *SearchOrder) HasField() bool`

HasField returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


