# AuthCodeCreateDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CodeChallenge** | **string** | PKCE code challenge (S256, base64url) | 

## Methods

### NewAuthCodeCreateDto

`func NewAuthCodeCreateDto(codeChallenge string, ) *AuthCodeCreateDto`

NewAuthCodeCreateDto instantiates a new AuthCodeCreateDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuthCodeCreateDtoWithDefaults

`func NewAuthCodeCreateDtoWithDefaults() *AuthCodeCreateDto`

NewAuthCodeCreateDtoWithDefaults instantiates a new AuthCodeCreateDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCodeChallenge

`func (o *AuthCodeCreateDto) GetCodeChallenge() string`

GetCodeChallenge returns the CodeChallenge field if non-nil, zero value otherwise.

### GetCodeChallengeOk

`func (o *AuthCodeCreateDto) GetCodeChallengeOk() (*string, bool)`

GetCodeChallengeOk returns a tuple with the CodeChallenge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCodeChallenge

`func (o *AuthCodeCreateDto) SetCodeChallenge(v string)`

SetCodeChallenge sets CodeChallenge field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


