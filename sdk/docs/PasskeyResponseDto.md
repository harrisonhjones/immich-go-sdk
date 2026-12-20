# PasskeyResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **time.Time** | Creation date | 
**Id** | **string** | Passkey ID | 
**Name** | **NullableString** | Passkey name | 
**UpdatedAt** | **time.Time** | Last update date | 
**UsedAt** | **NullableTime** | Last used date | 

## Methods

### NewPasskeyResponseDto

`func NewPasskeyResponseDto(createdAt time.Time, id string, name NullableString, updatedAt time.Time, usedAt NullableTime, ) *PasskeyResponseDto`

NewPasskeyResponseDto instantiates a new PasskeyResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPasskeyResponseDtoWithDefaults

`func NewPasskeyResponseDtoWithDefaults() *PasskeyResponseDto`

NewPasskeyResponseDtoWithDefaults instantiates a new PasskeyResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreatedAt

`func (o *PasskeyResponseDto) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *PasskeyResponseDto) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *PasskeyResponseDto) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetId

`func (o *PasskeyResponseDto) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PasskeyResponseDto) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PasskeyResponseDto) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *PasskeyResponseDto) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PasskeyResponseDto) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PasskeyResponseDto) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *PasskeyResponseDto) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *PasskeyResponseDto) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetUpdatedAt

`func (o *PasskeyResponseDto) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *PasskeyResponseDto) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *PasskeyResponseDto) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetUsedAt

`func (o *PasskeyResponseDto) GetUsedAt() time.Time`

GetUsedAt returns the UsedAt field if non-nil, zero value otherwise.

### GetUsedAtOk

`func (o *PasskeyResponseDto) GetUsedAtOk() (*time.Time, bool)`

GetUsedAtOk returns a tuple with the UsedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedAt

`func (o *PasskeyResponseDto) SetUsedAt(v time.Time)`

SetUsedAt sets UsedAt field to given value.


### SetUsedAtNil

`func (o *PasskeyResponseDto) SetUsedAtNil(b bool)`

 SetUsedAtNil sets the value for UsedAt to be an explicit nil

### UnsetUsedAt
`func (o *PasskeyResponseDto) UnsetUsedAt()`

UnsetUsedAt ensures that no value is present for UsedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


