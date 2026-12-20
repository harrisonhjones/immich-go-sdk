# ApiKeyCreateResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ApiKeyResponseDto**](ApiKeyResponseDto.md) |  | 
**CreatedAt** | **time.Time** | Creation date | 
**Id** | **string** | API key ID | 
**Name** | **string** | API key name | 
**Permissions** | [**[]Permission**](Permission.md) | List of permissions | 
**Secret** | **string** | API key secret (only shown once) | 
**UpdatedAt** | **time.Time** | Last update date | 

## Methods

### NewApiKeyCreateResponseDto

`func NewApiKeyCreateResponseDto(apiKey ApiKeyResponseDto, createdAt time.Time, id string, name string, permissions []Permission, secret string, updatedAt time.Time, ) *ApiKeyCreateResponseDto`

NewApiKeyCreateResponseDto instantiates a new ApiKeyCreateResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiKeyCreateResponseDtoWithDefaults

`func NewApiKeyCreateResponseDtoWithDefaults() *ApiKeyCreateResponseDto`

NewApiKeyCreateResponseDtoWithDefaults instantiates a new ApiKeyCreateResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *ApiKeyCreateResponseDto) GetApiKey() ApiKeyResponseDto`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *ApiKeyCreateResponseDto) GetApiKeyOk() (*ApiKeyResponseDto, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *ApiKeyCreateResponseDto) SetApiKey(v ApiKeyResponseDto)`

SetApiKey sets ApiKey field to given value.


### GetCreatedAt

`func (o *ApiKeyCreateResponseDto) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ApiKeyCreateResponseDto) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ApiKeyCreateResponseDto) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetId

`func (o *ApiKeyCreateResponseDto) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ApiKeyCreateResponseDto) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ApiKeyCreateResponseDto) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *ApiKeyCreateResponseDto) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ApiKeyCreateResponseDto) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ApiKeyCreateResponseDto) SetName(v string)`

SetName sets Name field to given value.


### GetPermissions

`func (o *ApiKeyCreateResponseDto) GetPermissions() []Permission`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *ApiKeyCreateResponseDto) GetPermissionsOk() (*[]Permission, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *ApiKeyCreateResponseDto) SetPermissions(v []Permission)`

SetPermissions sets Permissions field to given value.


### GetSecret

`func (o *ApiKeyCreateResponseDto) GetSecret() string`

GetSecret returns the Secret field if non-nil, zero value otherwise.

### GetSecretOk

`func (o *ApiKeyCreateResponseDto) GetSecretOk() (*string, bool)`

GetSecretOk returns a tuple with the Secret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecret

`func (o *ApiKeyCreateResponseDto) SetSecret(v string)`

SetSecret sets Secret field to given value.


### GetUpdatedAt

`func (o *ApiKeyCreateResponseDto) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ApiKeyCreateResponseDto) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ApiKeyCreateResponseDto) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


