# UserConfigOAuthDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountManagementUrl** | Pointer to **string** | Account management URL | [optional] [default to ""]
**AutoLaunch** | **bool** | Auto launch | 
**ButtonText** | **string** | Button text | 
**Enabled** | **bool** | Enabled | 

## Methods

### NewUserConfigOAuthDto

`func NewUserConfigOAuthDto(autoLaunch bool, buttonText string, enabled bool, ) *UserConfigOAuthDto`

NewUserConfigOAuthDto instantiates a new UserConfigOAuthDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUserConfigOAuthDtoWithDefaults

`func NewUserConfigOAuthDtoWithDefaults() *UserConfigOAuthDto`

NewUserConfigOAuthDtoWithDefaults instantiates a new UserConfigOAuthDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountManagementUrl

`func (o *UserConfigOAuthDto) GetAccountManagementUrl() string`

GetAccountManagementUrl returns the AccountManagementUrl field if non-nil, zero value otherwise.

### GetAccountManagementUrlOk

`func (o *UserConfigOAuthDto) GetAccountManagementUrlOk() (*string, bool)`

GetAccountManagementUrlOk returns a tuple with the AccountManagementUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountManagementUrl

`func (o *UserConfigOAuthDto) SetAccountManagementUrl(v string)`

SetAccountManagementUrl sets AccountManagementUrl field to given value.

### HasAccountManagementUrl

`func (o *UserConfigOAuthDto) HasAccountManagementUrl() bool`

HasAccountManagementUrl returns a boolean if a field has been set.

### GetAutoLaunch

`func (o *UserConfigOAuthDto) GetAutoLaunch() bool`

GetAutoLaunch returns the AutoLaunch field if non-nil, zero value otherwise.

### GetAutoLaunchOk

`func (o *UserConfigOAuthDto) GetAutoLaunchOk() (*bool, bool)`

GetAutoLaunchOk returns a tuple with the AutoLaunch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoLaunch

`func (o *UserConfigOAuthDto) SetAutoLaunch(v bool)`

SetAutoLaunch sets AutoLaunch field to given value.


### GetButtonText

`func (o *UserConfigOAuthDto) GetButtonText() string`

GetButtonText returns the ButtonText field if non-nil, zero value otherwise.

### GetButtonTextOk

`func (o *UserConfigOAuthDto) GetButtonTextOk() (*string, bool)`

GetButtonTextOk returns a tuple with the ButtonText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetButtonText

`func (o *UserConfigOAuthDto) SetButtonText(v string)`

SetButtonText sets ButtonText field to given value.


### GetEnabled

`func (o *UserConfigOAuthDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UserConfigOAuthDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UserConfigOAuthDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


