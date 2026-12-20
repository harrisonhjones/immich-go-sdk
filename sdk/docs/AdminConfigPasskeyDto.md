# AdminConfigPasskeyDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdditionalDomains** | **[]string** | Additional domains | 
**Domain** | **NullableString** | Passkey domain | 
**Enabled** | **bool** | Enabled | 

## Methods

### NewAdminConfigPasskeyDto

`func NewAdminConfigPasskeyDto(additionalDomains []string, domain NullableString, enabled bool, ) *AdminConfigPasskeyDto`

NewAdminConfigPasskeyDto instantiates a new AdminConfigPasskeyDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigPasskeyDtoWithDefaults

`func NewAdminConfigPasskeyDtoWithDefaults() *AdminConfigPasskeyDto`

NewAdminConfigPasskeyDtoWithDefaults instantiates a new AdminConfigPasskeyDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdditionalDomains

`func (o *AdminConfigPasskeyDto) GetAdditionalDomains() []string`

GetAdditionalDomains returns the AdditionalDomains field if non-nil, zero value otherwise.

### GetAdditionalDomainsOk

`func (o *AdminConfigPasskeyDto) GetAdditionalDomainsOk() (*[]string, bool)`

GetAdditionalDomainsOk returns a tuple with the AdditionalDomains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalDomains

`func (o *AdminConfigPasskeyDto) SetAdditionalDomains(v []string)`

SetAdditionalDomains sets AdditionalDomains field to given value.


### GetDomain

`func (o *AdminConfigPasskeyDto) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *AdminConfigPasskeyDto) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *AdminConfigPasskeyDto) SetDomain(v string)`

SetDomain sets Domain field to given value.


### SetDomainNil

`func (o *AdminConfigPasskeyDto) SetDomainNil(b bool)`

 SetDomainNil sets the value for Domain to be an explicit nil

### UnsetDomain
`func (o *AdminConfigPasskeyDto) UnsetDomain()`

UnsetDomain ensures that no value is present for Domain, not even an explicit nil
### GetEnabled

`func (o *AdminConfigPasskeyDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigPasskeyDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigPasskeyDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


