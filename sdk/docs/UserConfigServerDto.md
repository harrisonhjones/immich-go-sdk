# UserConfigServerDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExternalDomain** | **string** | External domain | 
**LoginPageMessage** | **string** | Login page message | 
**PublicUsers** | **bool** | Public users | 

## Methods

### NewUserConfigServerDto

`func NewUserConfigServerDto(externalDomain string, loginPageMessage string, publicUsers bool, ) *UserConfigServerDto`

NewUserConfigServerDto instantiates a new UserConfigServerDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUserConfigServerDtoWithDefaults

`func NewUserConfigServerDtoWithDefaults() *UserConfigServerDto`

NewUserConfigServerDtoWithDefaults instantiates a new UserConfigServerDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetExternalDomain

`func (o *UserConfigServerDto) GetExternalDomain() string`

GetExternalDomain returns the ExternalDomain field if non-nil, zero value otherwise.

### GetExternalDomainOk

`func (o *UserConfigServerDto) GetExternalDomainOk() (*string, bool)`

GetExternalDomainOk returns a tuple with the ExternalDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalDomain

`func (o *UserConfigServerDto) SetExternalDomain(v string)`

SetExternalDomain sets ExternalDomain field to given value.


### GetLoginPageMessage

`func (o *UserConfigServerDto) GetLoginPageMessage() string`

GetLoginPageMessage returns the LoginPageMessage field if non-nil, zero value otherwise.

### GetLoginPageMessageOk

`func (o *UserConfigServerDto) GetLoginPageMessageOk() (*string, bool)`

GetLoginPageMessageOk returns a tuple with the LoginPageMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoginPageMessage

`func (o *UserConfigServerDto) SetLoginPageMessage(v string)`

SetLoginPageMessage sets LoginPageMessage field to given value.


### GetPublicUsers

`func (o *UserConfigServerDto) GetPublicUsers() bool`

GetPublicUsers returns the PublicUsers field if non-nil, zero value otherwise.

### GetPublicUsersOk

`func (o *UserConfigServerDto) GetPublicUsersOk() (*bool, bool)`

GetPublicUsersOk returns a tuple with the PublicUsers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublicUsers

`func (o *UserConfigServerDto) SetPublicUsers(v bool)`

SetPublicUsers sets PublicUsers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


