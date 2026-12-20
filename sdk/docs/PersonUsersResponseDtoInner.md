# PersonUsersResponseDtoInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PersonId** | **string** | Person ID | 
**Role** | [**PersonUserRole**](PersonUserRole.md) | Access role | 
**SharedBy** | [**UserResponseDto**](UserResponseDto.md) | The user that gave access to this person | 
**SharedById** | **string** | User ID of the user that gave access to this person | 
**SharedWith** | [**UserResponseDto**](UserResponseDto.md) | The user that was given access to this person | 
**SharedWithId** | **string** | User ID of the user that was given access to this person | 

## Methods

### NewPersonUsersResponseDtoInner

`func NewPersonUsersResponseDtoInner(personId string, role PersonUserRole, sharedBy UserResponseDto, sharedById string, sharedWith UserResponseDto, sharedWithId string, ) *PersonUsersResponseDtoInner`

NewPersonUsersResponseDtoInner instantiates a new PersonUsersResponseDtoInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPersonUsersResponseDtoInnerWithDefaults

`func NewPersonUsersResponseDtoInnerWithDefaults() *PersonUsersResponseDtoInner`

NewPersonUsersResponseDtoInnerWithDefaults instantiates a new PersonUsersResponseDtoInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPersonId

`func (o *PersonUsersResponseDtoInner) GetPersonId() string`

GetPersonId returns the PersonId field if non-nil, zero value otherwise.

### GetPersonIdOk

`func (o *PersonUsersResponseDtoInner) GetPersonIdOk() (*string, bool)`

GetPersonIdOk returns a tuple with the PersonId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonId

`func (o *PersonUsersResponseDtoInner) SetPersonId(v string)`

SetPersonId sets PersonId field to given value.


### GetRole

`func (o *PersonUsersResponseDtoInner) GetRole() PersonUserRole`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *PersonUsersResponseDtoInner) GetRoleOk() (*PersonUserRole, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *PersonUsersResponseDtoInner) SetRole(v PersonUserRole)`

SetRole sets Role field to given value.


### GetSharedBy

`func (o *PersonUsersResponseDtoInner) GetSharedBy() UserResponseDto`

GetSharedBy returns the SharedBy field if non-nil, zero value otherwise.

### GetSharedByOk

`func (o *PersonUsersResponseDtoInner) GetSharedByOk() (*UserResponseDto, bool)`

GetSharedByOk returns a tuple with the SharedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedBy

`func (o *PersonUsersResponseDtoInner) SetSharedBy(v UserResponseDto)`

SetSharedBy sets SharedBy field to given value.


### GetSharedById

`func (o *PersonUsersResponseDtoInner) GetSharedById() string`

GetSharedById returns the SharedById field if non-nil, zero value otherwise.

### GetSharedByIdOk

`func (o *PersonUsersResponseDtoInner) GetSharedByIdOk() (*string, bool)`

GetSharedByIdOk returns a tuple with the SharedById field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedById

`func (o *PersonUsersResponseDtoInner) SetSharedById(v string)`

SetSharedById sets SharedById field to given value.


### GetSharedWith

`func (o *PersonUsersResponseDtoInner) GetSharedWith() UserResponseDto`

GetSharedWith returns the SharedWith field if non-nil, zero value otherwise.

### GetSharedWithOk

`func (o *PersonUsersResponseDtoInner) GetSharedWithOk() (*UserResponseDto, bool)`

GetSharedWithOk returns a tuple with the SharedWith field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedWith

`func (o *PersonUsersResponseDtoInner) SetSharedWith(v UserResponseDto)`

SetSharedWith sets SharedWith field to given value.


### GetSharedWithId

`func (o *PersonUsersResponseDtoInner) GetSharedWithId() string`

GetSharedWithId returns the SharedWithId field if non-nil, zero value otherwise.

### GetSharedWithIdOk

`func (o *PersonUsersResponseDtoInner) GetSharedWithIdOk() (*string, bool)`

GetSharedWithIdOk returns a tuple with the SharedWithId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedWithId

`func (o *PersonUsersResponseDtoInner) SetSharedWithId(v string)`

SetSharedWithId sets SharedWithId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


