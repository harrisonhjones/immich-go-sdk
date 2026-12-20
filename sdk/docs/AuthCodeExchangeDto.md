# AuthCodeExchangeDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | One-time code | 
**CodeVerifier** | **string** | PKCE code verifier (base64url) | 

## Methods

### NewAuthCodeExchangeDto

`func NewAuthCodeExchangeDto(code string, codeVerifier string, ) *AuthCodeExchangeDto`

NewAuthCodeExchangeDto instantiates a new AuthCodeExchangeDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuthCodeExchangeDtoWithDefaults

`func NewAuthCodeExchangeDtoWithDefaults() *AuthCodeExchangeDto`

NewAuthCodeExchangeDtoWithDefaults instantiates a new AuthCodeExchangeDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *AuthCodeExchangeDto) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *AuthCodeExchangeDto) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *AuthCodeExchangeDto) SetCode(v string)`

SetCode sets Code field to given value.


### GetCodeVerifier

`func (o *AuthCodeExchangeDto) GetCodeVerifier() string`

GetCodeVerifier returns the CodeVerifier field if non-nil, zero value otherwise.

### GetCodeVerifierOk

`func (o *AuthCodeExchangeDto) GetCodeVerifierOk() (*string, bool)`

GetCodeVerifierOk returns a tuple with the CodeVerifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCodeVerifier

`func (o *AuthCodeExchangeDto) SetCodeVerifier(v string)`

SetCodeVerifier sets CodeVerifier field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


