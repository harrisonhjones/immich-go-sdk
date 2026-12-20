# PasskeyRegistrationFinishDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Passkey name | [optional] 
**Response** | **interface{}** | Response returned by @simplewebauthn/browser&#39;s &#x60;startAuthentication()&#x60; | 

## Methods

### NewPasskeyRegistrationFinishDto

`func NewPasskeyRegistrationFinishDto(response interface{}, ) *PasskeyRegistrationFinishDto`

NewPasskeyRegistrationFinishDto instantiates a new PasskeyRegistrationFinishDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPasskeyRegistrationFinishDtoWithDefaults

`func NewPasskeyRegistrationFinishDtoWithDefaults() *PasskeyRegistrationFinishDto`

NewPasskeyRegistrationFinishDtoWithDefaults instantiates a new PasskeyRegistrationFinishDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PasskeyRegistrationFinishDto) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PasskeyRegistrationFinishDto) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PasskeyRegistrationFinishDto) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PasskeyRegistrationFinishDto) HasName() bool`

HasName returns a boolean if a field has been set.

### GetResponse

`func (o *PasskeyRegistrationFinishDto) GetResponse() interface{}`

GetResponse returns the Response field if non-nil, zero value otherwise.

### GetResponseOk

`func (o *PasskeyRegistrationFinishDto) GetResponseOk() (*interface{}, bool)`

GetResponseOk returns a tuple with the Response field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponse

`func (o *PasskeyRegistrationFinishDto) SetResponse(v interface{})`

SetResponse sets Response field to given value.


### SetResponseNil

`func (o *PasskeyRegistrationFinishDto) SetResponseNil(b bool)`

 SetResponseNil sets the value for Response to be an explicit nil

### UnsetResponse
`func (o *PasskeyRegistrationFinishDto) UnsetResponse()`

UnsetResponse ensures that no value is present for Response, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


