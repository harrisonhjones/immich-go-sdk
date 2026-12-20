# AdminConfigOAuthDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountManagementUrl** | Pointer to **string** | Account management URL | [optional] [default to ""]
**AllowInsecureRequests** | **bool** | Allow insecure requests | 
**AutoLaunch** | **bool** | Auto launch | 
**AutoRegister** | **bool** | Auto register | 
**ButtonText** | **string** | Button text | 
**ClientId** | **string** | Client ID | 
**ClientSecret** | **string** | Client secret | 
**DefaultStorageQuota** | **NullableInt64** | Default storage quota | 
**Enabled** | **bool** | Enabled | 
**EndSessionEndpoint** | **string** | End session endpoint | 
**IssuerUrl** | **string** | Issuer URL | 
**MobileOverrideEnabled** | **bool** | Mobile override enabled | 
**MobileRedirectUri** | **string** | Mobile redirect URI (set to empty string to disable) | 
**ProfileSigningAlgorithm** | **string** | Profile signing algorithm | 
**Prompt** | **string** | OAuth prompt parameter (e.g. select_account, login, consent) | 
**RoleClaim** | **string** | Role claim | 
**Scope** | **string** | Scope | 
**SigningAlgorithm** | **string** | Signing algorithm | 
**StorageLabelClaim** | **string** | Storage label claim | 
**StorageQuotaClaim** | **string** | Storage quota claim | 
**Timeout** | **int64** | Timeout | 
**TokenEndpointAuthMethod** | [**OAuthTokenEndpointAuthMethod**](OAuthTokenEndpointAuthMethod.md) |  | 

## Methods

### NewAdminConfigOAuthDto

`func NewAdminConfigOAuthDto(allowInsecureRequests bool, autoLaunch bool, autoRegister bool, buttonText string, clientId string, clientSecret string, defaultStorageQuota NullableInt64, enabled bool, endSessionEndpoint string, issuerUrl string, mobileOverrideEnabled bool, mobileRedirectUri string, profileSigningAlgorithm string, prompt string, roleClaim string, scope string, signingAlgorithm string, storageLabelClaim string, storageQuotaClaim string, timeout int64, tokenEndpointAuthMethod OAuthTokenEndpointAuthMethod, ) *AdminConfigOAuthDto`

NewAdminConfigOAuthDto instantiates a new AdminConfigOAuthDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigOAuthDtoWithDefaults

`func NewAdminConfigOAuthDtoWithDefaults() *AdminConfigOAuthDto`

NewAdminConfigOAuthDtoWithDefaults instantiates a new AdminConfigOAuthDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountManagementUrl

`func (o *AdminConfigOAuthDto) GetAccountManagementUrl() string`

GetAccountManagementUrl returns the AccountManagementUrl field if non-nil, zero value otherwise.

### GetAccountManagementUrlOk

`func (o *AdminConfigOAuthDto) GetAccountManagementUrlOk() (*string, bool)`

GetAccountManagementUrlOk returns a tuple with the AccountManagementUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountManagementUrl

`func (o *AdminConfigOAuthDto) SetAccountManagementUrl(v string)`

SetAccountManagementUrl sets AccountManagementUrl field to given value.

### HasAccountManagementUrl

`func (o *AdminConfigOAuthDto) HasAccountManagementUrl() bool`

HasAccountManagementUrl returns a boolean if a field has been set.

### GetAllowInsecureRequests

`func (o *AdminConfigOAuthDto) GetAllowInsecureRequests() bool`

GetAllowInsecureRequests returns the AllowInsecureRequests field if non-nil, zero value otherwise.

### GetAllowInsecureRequestsOk

`func (o *AdminConfigOAuthDto) GetAllowInsecureRequestsOk() (*bool, bool)`

GetAllowInsecureRequestsOk returns a tuple with the AllowInsecureRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowInsecureRequests

`func (o *AdminConfigOAuthDto) SetAllowInsecureRequests(v bool)`

SetAllowInsecureRequests sets AllowInsecureRequests field to given value.


### GetAutoLaunch

`func (o *AdminConfigOAuthDto) GetAutoLaunch() bool`

GetAutoLaunch returns the AutoLaunch field if non-nil, zero value otherwise.

### GetAutoLaunchOk

`func (o *AdminConfigOAuthDto) GetAutoLaunchOk() (*bool, bool)`

GetAutoLaunchOk returns a tuple with the AutoLaunch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoLaunch

`func (o *AdminConfigOAuthDto) SetAutoLaunch(v bool)`

SetAutoLaunch sets AutoLaunch field to given value.


### GetAutoRegister

`func (o *AdminConfigOAuthDto) GetAutoRegister() bool`

GetAutoRegister returns the AutoRegister field if non-nil, zero value otherwise.

### GetAutoRegisterOk

`func (o *AdminConfigOAuthDto) GetAutoRegisterOk() (*bool, bool)`

GetAutoRegisterOk returns a tuple with the AutoRegister field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoRegister

`func (o *AdminConfigOAuthDto) SetAutoRegister(v bool)`

SetAutoRegister sets AutoRegister field to given value.


### GetButtonText

`func (o *AdminConfigOAuthDto) GetButtonText() string`

GetButtonText returns the ButtonText field if non-nil, zero value otherwise.

### GetButtonTextOk

`func (o *AdminConfigOAuthDto) GetButtonTextOk() (*string, bool)`

GetButtonTextOk returns a tuple with the ButtonText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetButtonText

`func (o *AdminConfigOAuthDto) SetButtonText(v string)`

SetButtonText sets ButtonText field to given value.


### GetClientId

`func (o *AdminConfigOAuthDto) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *AdminConfigOAuthDto) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *AdminConfigOAuthDto) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *AdminConfigOAuthDto) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *AdminConfigOAuthDto) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *AdminConfigOAuthDto) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.


### GetDefaultStorageQuota

`func (o *AdminConfigOAuthDto) GetDefaultStorageQuota() int64`

GetDefaultStorageQuota returns the DefaultStorageQuota field if non-nil, zero value otherwise.

### GetDefaultStorageQuotaOk

`func (o *AdminConfigOAuthDto) GetDefaultStorageQuotaOk() (*int64, bool)`

GetDefaultStorageQuotaOk returns a tuple with the DefaultStorageQuota field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultStorageQuota

`func (o *AdminConfigOAuthDto) SetDefaultStorageQuota(v int64)`

SetDefaultStorageQuota sets DefaultStorageQuota field to given value.


### SetDefaultStorageQuotaNil

`func (o *AdminConfigOAuthDto) SetDefaultStorageQuotaNil(b bool)`

 SetDefaultStorageQuotaNil sets the value for DefaultStorageQuota to be an explicit nil

### UnsetDefaultStorageQuota
`func (o *AdminConfigOAuthDto) UnsetDefaultStorageQuota()`

UnsetDefaultStorageQuota ensures that no value is present for DefaultStorageQuota, not even an explicit nil
### GetEnabled

`func (o *AdminConfigOAuthDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigOAuthDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigOAuthDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetEndSessionEndpoint

`func (o *AdminConfigOAuthDto) GetEndSessionEndpoint() string`

GetEndSessionEndpoint returns the EndSessionEndpoint field if non-nil, zero value otherwise.

### GetEndSessionEndpointOk

`func (o *AdminConfigOAuthDto) GetEndSessionEndpointOk() (*string, bool)`

GetEndSessionEndpointOk returns a tuple with the EndSessionEndpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndSessionEndpoint

`func (o *AdminConfigOAuthDto) SetEndSessionEndpoint(v string)`

SetEndSessionEndpoint sets EndSessionEndpoint field to given value.


### GetIssuerUrl

`func (o *AdminConfigOAuthDto) GetIssuerUrl() string`

GetIssuerUrl returns the IssuerUrl field if non-nil, zero value otherwise.

### GetIssuerUrlOk

`func (o *AdminConfigOAuthDto) GetIssuerUrlOk() (*string, bool)`

GetIssuerUrlOk returns a tuple with the IssuerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerUrl

`func (o *AdminConfigOAuthDto) SetIssuerUrl(v string)`

SetIssuerUrl sets IssuerUrl field to given value.


### GetMobileOverrideEnabled

`func (o *AdminConfigOAuthDto) GetMobileOverrideEnabled() bool`

GetMobileOverrideEnabled returns the MobileOverrideEnabled field if non-nil, zero value otherwise.

### GetMobileOverrideEnabledOk

`func (o *AdminConfigOAuthDto) GetMobileOverrideEnabledOk() (*bool, bool)`

GetMobileOverrideEnabledOk returns a tuple with the MobileOverrideEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMobileOverrideEnabled

`func (o *AdminConfigOAuthDto) SetMobileOverrideEnabled(v bool)`

SetMobileOverrideEnabled sets MobileOverrideEnabled field to given value.


### GetMobileRedirectUri

`func (o *AdminConfigOAuthDto) GetMobileRedirectUri() string`

GetMobileRedirectUri returns the MobileRedirectUri field if non-nil, zero value otherwise.

### GetMobileRedirectUriOk

`func (o *AdminConfigOAuthDto) GetMobileRedirectUriOk() (*string, bool)`

GetMobileRedirectUriOk returns a tuple with the MobileRedirectUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMobileRedirectUri

`func (o *AdminConfigOAuthDto) SetMobileRedirectUri(v string)`

SetMobileRedirectUri sets MobileRedirectUri field to given value.


### GetProfileSigningAlgorithm

`func (o *AdminConfigOAuthDto) GetProfileSigningAlgorithm() string`

GetProfileSigningAlgorithm returns the ProfileSigningAlgorithm field if non-nil, zero value otherwise.

### GetProfileSigningAlgorithmOk

`func (o *AdminConfigOAuthDto) GetProfileSigningAlgorithmOk() (*string, bool)`

GetProfileSigningAlgorithmOk returns a tuple with the ProfileSigningAlgorithm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileSigningAlgorithm

`func (o *AdminConfigOAuthDto) SetProfileSigningAlgorithm(v string)`

SetProfileSigningAlgorithm sets ProfileSigningAlgorithm field to given value.


### GetPrompt

`func (o *AdminConfigOAuthDto) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *AdminConfigOAuthDto) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *AdminConfigOAuthDto) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetRoleClaim

`func (o *AdminConfigOAuthDto) GetRoleClaim() string`

GetRoleClaim returns the RoleClaim field if non-nil, zero value otherwise.

### GetRoleClaimOk

`func (o *AdminConfigOAuthDto) GetRoleClaimOk() (*string, bool)`

GetRoleClaimOk returns a tuple with the RoleClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleClaim

`func (o *AdminConfigOAuthDto) SetRoleClaim(v string)`

SetRoleClaim sets RoleClaim field to given value.


### GetScope

`func (o *AdminConfigOAuthDto) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *AdminConfigOAuthDto) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *AdminConfigOAuthDto) SetScope(v string)`

SetScope sets Scope field to given value.


### GetSigningAlgorithm

`func (o *AdminConfigOAuthDto) GetSigningAlgorithm() string`

GetSigningAlgorithm returns the SigningAlgorithm field if non-nil, zero value otherwise.

### GetSigningAlgorithmOk

`func (o *AdminConfigOAuthDto) GetSigningAlgorithmOk() (*string, bool)`

GetSigningAlgorithmOk returns a tuple with the SigningAlgorithm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSigningAlgorithm

`func (o *AdminConfigOAuthDto) SetSigningAlgorithm(v string)`

SetSigningAlgorithm sets SigningAlgorithm field to given value.


### GetStorageLabelClaim

`func (o *AdminConfigOAuthDto) GetStorageLabelClaim() string`

GetStorageLabelClaim returns the StorageLabelClaim field if non-nil, zero value otherwise.

### GetStorageLabelClaimOk

`func (o *AdminConfigOAuthDto) GetStorageLabelClaimOk() (*string, bool)`

GetStorageLabelClaimOk returns a tuple with the StorageLabelClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageLabelClaim

`func (o *AdminConfigOAuthDto) SetStorageLabelClaim(v string)`

SetStorageLabelClaim sets StorageLabelClaim field to given value.


### GetStorageQuotaClaim

`func (o *AdminConfigOAuthDto) GetStorageQuotaClaim() string`

GetStorageQuotaClaim returns the StorageQuotaClaim field if non-nil, zero value otherwise.

### GetStorageQuotaClaimOk

`func (o *AdminConfigOAuthDto) GetStorageQuotaClaimOk() (*string, bool)`

GetStorageQuotaClaimOk returns a tuple with the StorageQuotaClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageQuotaClaim

`func (o *AdminConfigOAuthDto) SetStorageQuotaClaim(v string)`

SetStorageQuotaClaim sets StorageQuotaClaim field to given value.


### GetTimeout

`func (o *AdminConfigOAuthDto) GetTimeout() int64`

GetTimeout returns the Timeout field if non-nil, zero value otherwise.

### GetTimeoutOk

`func (o *AdminConfigOAuthDto) GetTimeoutOk() (*int64, bool)`

GetTimeoutOk returns a tuple with the Timeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeout

`func (o *AdminConfigOAuthDto) SetTimeout(v int64)`

SetTimeout sets Timeout field to given value.


### GetTokenEndpointAuthMethod

`func (o *AdminConfigOAuthDto) GetTokenEndpointAuthMethod() OAuthTokenEndpointAuthMethod`

GetTokenEndpointAuthMethod returns the TokenEndpointAuthMethod field if non-nil, zero value otherwise.

### GetTokenEndpointAuthMethodOk

`func (o *AdminConfigOAuthDto) GetTokenEndpointAuthMethodOk() (*OAuthTokenEndpointAuthMethod, bool)`

GetTokenEndpointAuthMethodOk returns a tuple with the TokenEndpointAuthMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenEndpointAuthMethod

`func (o *AdminConfigOAuthDto) SetTokenEndpointAuthMethod(v OAuthTokenEndpointAuthMethod)`

SetTokenEndpointAuthMethod sets TokenEndpointAuthMethod field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


