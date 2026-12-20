# MemoryDataDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PersonId** | Pointer to **string** | Person ID (birthday memories) | [optional] 
**PersonName** | Pointer to **string** | Name of the person when the memory was created (birthday memories) | [optional] 
**Year** | **int32** | Year of the memory | 

## Methods

### NewMemoryDataDto

`func NewMemoryDataDto(year int32, ) *MemoryDataDto`

NewMemoryDataDto instantiates a new MemoryDataDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMemoryDataDtoWithDefaults

`func NewMemoryDataDtoWithDefaults() *MemoryDataDto`

NewMemoryDataDtoWithDefaults instantiates a new MemoryDataDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPersonId

`func (o *MemoryDataDto) GetPersonId() string`

GetPersonId returns the PersonId field if non-nil, zero value otherwise.

### GetPersonIdOk

`func (o *MemoryDataDto) GetPersonIdOk() (*string, bool)`

GetPersonIdOk returns a tuple with the PersonId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonId

`func (o *MemoryDataDto) SetPersonId(v string)`

SetPersonId sets PersonId field to given value.

### HasPersonId

`func (o *MemoryDataDto) HasPersonId() bool`

HasPersonId returns a boolean if a field has been set.

### GetPersonName

`func (o *MemoryDataDto) GetPersonName() string`

GetPersonName returns the PersonName field if non-nil, zero value otherwise.

### GetPersonNameOk

`func (o *MemoryDataDto) GetPersonNameOk() (*string, bool)`

GetPersonNameOk returns a tuple with the PersonName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonName

`func (o *MemoryDataDto) SetPersonName(v string)`

SetPersonName sets PersonName field to given value.

### HasPersonName

`func (o *MemoryDataDto) HasPersonName() bool`

HasPersonName returns a boolean if a field has been set.

### GetYear

`func (o *MemoryDataDto) GetYear() int32`

GetYear returns the Year field if non-nil, zero value otherwise.

### GetYearOk

`func (o *MemoryDataDto) GetYearOk() (*int32, bool)`

GetYearOk returns a tuple with the Year field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetYear

`func (o *MemoryDataDto) SetYear(v int32)`

SetYear sets Year field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


