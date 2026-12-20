# PersonOtherResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BirthDate** | **NullableString** |  | 
**Name** | **NullableString** |  | 
**Role** | [**PersonUserRole**](PersonUserRole.md) |  | 
**SharedById** | **string** |  | 

## Methods

### NewPersonOtherResponseDto

`func NewPersonOtherResponseDto(birthDate NullableString, name NullableString, role PersonUserRole, sharedById string, ) *PersonOtherResponseDto`

NewPersonOtherResponseDto instantiates a new PersonOtherResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPersonOtherResponseDtoWithDefaults

`func NewPersonOtherResponseDtoWithDefaults() *PersonOtherResponseDto`

NewPersonOtherResponseDtoWithDefaults instantiates a new PersonOtherResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBirthDate

`func (o *PersonOtherResponseDto) GetBirthDate() string`

GetBirthDate returns the BirthDate field if non-nil, zero value otherwise.

### GetBirthDateOk

`func (o *PersonOtherResponseDto) GetBirthDateOk() (*string, bool)`

GetBirthDateOk returns a tuple with the BirthDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBirthDate

`func (o *PersonOtherResponseDto) SetBirthDate(v string)`

SetBirthDate sets BirthDate field to given value.


### SetBirthDateNil

`func (o *PersonOtherResponseDto) SetBirthDateNil(b bool)`

 SetBirthDateNil sets the value for BirthDate to be an explicit nil

### UnsetBirthDate
`func (o *PersonOtherResponseDto) UnsetBirthDate()`

UnsetBirthDate ensures that no value is present for BirthDate, not even an explicit nil
### GetName

`func (o *PersonOtherResponseDto) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PersonOtherResponseDto) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PersonOtherResponseDto) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *PersonOtherResponseDto) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *PersonOtherResponseDto) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetRole

`func (o *PersonOtherResponseDto) GetRole() PersonUserRole`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *PersonOtherResponseDto) GetRoleOk() (*PersonUserRole, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *PersonOtherResponseDto) SetRole(v PersonUserRole)`

SetRole sets Role field to given value.


### GetSharedById

`func (o *PersonOtherResponseDto) GetSharedById() string`

GetSharedById returns the SharedById field if non-nil, zero value otherwise.

### GetSharedByIdOk

`func (o *PersonOtherResponseDto) GetSharedByIdOk() (*string, bool)`

GetSharedByIdOk returns a tuple with the SharedById field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedById

`func (o *PersonOtherResponseDto) SetSharedById(v string)`

SetSharedById sets SharedById field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


