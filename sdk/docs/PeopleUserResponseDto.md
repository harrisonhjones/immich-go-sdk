# PeopleUserResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AvatarColor** | [**UserAvatarColor**](UserAvatarColor.md) |  | 
**Email** | **string** | User email | 
**Id** | **string** | User ID | 
**Name** | **NullableString** | User name | 
**ProfileChangedAt** | **time.Time** | Profile change date | 
**ProfileImagePath** | **NullableString** | Profile image path | 
**Role** | [**PersonUserRole**](PersonUserRole.md) | Access role | 

## Methods

### NewPeopleUserResponseDto

`func NewPeopleUserResponseDto(avatarColor UserAvatarColor, email string, id string, name NullableString, profileChangedAt time.Time, profileImagePath NullableString, role PersonUserRole, ) *PeopleUserResponseDto`

NewPeopleUserResponseDto instantiates a new PeopleUserResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPeopleUserResponseDtoWithDefaults

`func NewPeopleUserResponseDtoWithDefaults() *PeopleUserResponseDto`

NewPeopleUserResponseDtoWithDefaults instantiates a new PeopleUserResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAvatarColor

`func (o *PeopleUserResponseDto) GetAvatarColor() UserAvatarColor`

GetAvatarColor returns the AvatarColor field if non-nil, zero value otherwise.

### GetAvatarColorOk

`func (o *PeopleUserResponseDto) GetAvatarColorOk() (*UserAvatarColor, bool)`

GetAvatarColorOk returns a tuple with the AvatarColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarColor

`func (o *PeopleUserResponseDto) SetAvatarColor(v UserAvatarColor)`

SetAvatarColor sets AvatarColor field to given value.


### GetEmail

`func (o *PeopleUserResponseDto) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *PeopleUserResponseDto) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *PeopleUserResponseDto) SetEmail(v string)`

SetEmail sets Email field to given value.


### GetId

`func (o *PeopleUserResponseDto) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PeopleUserResponseDto) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PeopleUserResponseDto) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *PeopleUserResponseDto) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PeopleUserResponseDto) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PeopleUserResponseDto) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *PeopleUserResponseDto) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *PeopleUserResponseDto) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetProfileChangedAt

`func (o *PeopleUserResponseDto) GetProfileChangedAt() time.Time`

GetProfileChangedAt returns the ProfileChangedAt field if non-nil, zero value otherwise.

### GetProfileChangedAtOk

`func (o *PeopleUserResponseDto) GetProfileChangedAtOk() (*time.Time, bool)`

GetProfileChangedAtOk returns a tuple with the ProfileChangedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileChangedAt

`func (o *PeopleUserResponseDto) SetProfileChangedAt(v time.Time)`

SetProfileChangedAt sets ProfileChangedAt field to given value.


### GetProfileImagePath

`func (o *PeopleUserResponseDto) GetProfileImagePath() string`

GetProfileImagePath returns the ProfileImagePath field if non-nil, zero value otherwise.

### GetProfileImagePathOk

`func (o *PeopleUserResponseDto) GetProfileImagePathOk() (*string, bool)`

GetProfileImagePathOk returns a tuple with the ProfileImagePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileImagePath

`func (o *PeopleUserResponseDto) SetProfileImagePath(v string)`

SetProfileImagePath sets ProfileImagePath field to given value.


### SetProfileImagePathNil

`func (o *PeopleUserResponseDto) SetProfileImagePathNil(b bool)`

 SetProfileImagePathNil sets the value for ProfileImagePath to be an explicit nil

### UnsetProfileImagePath
`func (o *PeopleUserResponseDto) UnsetProfileImagePath()`

UnsetProfileImagePath ensures that no value is present for ProfileImagePath, not even an explicit nil
### GetRole

`func (o *PeopleUserResponseDto) GetRole() PersonUserRole`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *PeopleUserResponseDto) GetRoleOk() (*PersonUserRole, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *PeopleUserResponseDto) SetRole(v PersonUserRole)`

SetRole sets Role field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


