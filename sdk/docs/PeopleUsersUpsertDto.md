# PeopleUsersUpsertDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PersonIds** | Pointer to **[]string** | Person IDs, required when type is omitted | [optional] 
**Role** | [**PersonUserRole**](PersonUserRole.md) | Role that should be applied | 
**SharedWithIds** | **[]string** | User IDs that should be given access to the person | 
**Type** | Pointer to [**PeopleUsersUpsertType**](PeopleUsersUpsertType.md) |  | [optional] 

## Methods

### NewPeopleUsersUpsertDto

`func NewPeopleUsersUpsertDto(role PersonUserRole, sharedWithIds []string, ) *PeopleUsersUpsertDto`

NewPeopleUsersUpsertDto instantiates a new PeopleUsersUpsertDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPeopleUsersUpsertDtoWithDefaults

`func NewPeopleUsersUpsertDtoWithDefaults() *PeopleUsersUpsertDto`

NewPeopleUsersUpsertDtoWithDefaults instantiates a new PeopleUsersUpsertDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPersonIds

`func (o *PeopleUsersUpsertDto) GetPersonIds() []string`

GetPersonIds returns the PersonIds field if non-nil, zero value otherwise.

### GetPersonIdsOk

`func (o *PeopleUsersUpsertDto) GetPersonIdsOk() (*[]string, bool)`

GetPersonIdsOk returns a tuple with the PersonIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonIds

`func (o *PeopleUsersUpsertDto) SetPersonIds(v []string)`

SetPersonIds sets PersonIds field to given value.

### HasPersonIds

`func (o *PeopleUsersUpsertDto) HasPersonIds() bool`

HasPersonIds returns a boolean if a field has been set.

### GetRole

`func (o *PeopleUsersUpsertDto) GetRole() PersonUserRole`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *PeopleUsersUpsertDto) GetRoleOk() (*PersonUserRole, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *PeopleUsersUpsertDto) SetRole(v PersonUserRole)`

SetRole sets Role field to given value.


### GetSharedWithIds

`func (o *PeopleUsersUpsertDto) GetSharedWithIds() []string`

GetSharedWithIds returns the SharedWithIds field if non-nil, zero value otherwise.

### GetSharedWithIdsOk

`func (o *PeopleUsersUpsertDto) GetSharedWithIdsOk() (*[]string, bool)`

GetSharedWithIdsOk returns a tuple with the SharedWithIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedWithIds

`func (o *PeopleUsersUpsertDto) SetSharedWithIds(v []string)`

SetSharedWithIds sets SharedWithIds field to given value.


### GetType

`func (o *PeopleUsersUpsertDto) GetType() PeopleUsersUpsertType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PeopleUsersUpsertDto) GetTypeOk() (*PeopleUsersUpsertType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PeopleUsersUpsertDto) SetType(v PeopleUsersUpsertType)`

SetType sets Type field to given value.

### HasType

`func (o *PeopleUsersUpsertDto) HasType() bool`

HasType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


