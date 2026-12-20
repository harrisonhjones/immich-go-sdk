# PersonUsersDeleteDtoInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PersonId** | **string** | Person ID | 
**SharedById** | Pointer to **string** | User ID of the user that gave access to the person | [optional] 
**SharedWithId** | **string** | User ID of the user that was given access to the person | 

## Methods

### NewPersonUsersDeleteDtoInner

`func NewPersonUsersDeleteDtoInner(personId string, sharedWithId string, ) *PersonUsersDeleteDtoInner`

NewPersonUsersDeleteDtoInner instantiates a new PersonUsersDeleteDtoInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPersonUsersDeleteDtoInnerWithDefaults

`func NewPersonUsersDeleteDtoInnerWithDefaults() *PersonUsersDeleteDtoInner`

NewPersonUsersDeleteDtoInnerWithDefaults instantiates a new PersonUsersDeleteDtoInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPersonId

`func (o *PersonUsersDeleteDtoInner) GetPersonId() string`

GetPersonId returns the PersonId field if non-nil, zero value otherwise.

### GetPersonIdOk

`func (o *PersonUsersDeleteDtoInner) GetPersonIdOk() (*string, bool)`

GetPersonIdOk returns a tuple with the PersonId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonId

`func (o *PersonUsersDeleteDtoInner) SetPersonId(v string)`

SetPersonId sets PersonId field to given value.


### GetSharedById

`func (o *PersonUsersDeleteDtoInner) GetSharedById() string`

GetSharedById returns the SharedById field if non-nil, zero value otherwise.

### GetSharedByIdOk

`func (o *PersonUsersDeleteDtoInner) GetSharedByIdOk() (*string, bool)`

GetSharedByIdOk returns a tuple with the SharedById field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedById

`func (o *PersonUsersDeleteDtoInner) SetSharedById(v string)`

SetSharedById sets SharedById field to given value.

### HasSharedById

`func (o *PersonUsersDeleteDtoInner) HasSharedById() bool`

HasSharedById returns a boolean if a field has been set.

### GetSharedWithId

`func (o *PersonUsersDeleteDtoInner) GetSharedWithId() string`

GetSharedWithId returns the SharedWithId field if non-nil, zero value otherwise.

### GetSharedWithIdOk

`func (o *PersonUsersDeleteDtoInner) GetSharedWithIdOk() (*string, bool)`

GetSharedWithIdOk returns a tuple with the SharedWithId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedWithId

`func (o *PersonUsersDeleteDtoInner) SetSharedWithId(v string)`

SetSharedWithId sets SharedWithId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


