# AdminConfigAppriseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConfigId** | **string** | Apprise configuration ID the username and password belong to | 
**Enabled** | **bool** | Whether Apprise notifications are enabled | 
**Password** | **string** | Apprise API password | 
**Timeout** | **int32** | Request timeout in seconds | 
**Url** | **string** | Apprise API server URL | 
**Username** | **string** | Apprise API username | 

## Methods

### NewAdminConfigAppriseDto

`func NewAdminConfigAppriseDto(configId string, enabled bool, password string, timeout int32, url string, username string, ) *AdminConfigAppriseDto`

NewAdminConfigAppriseDto instantiates a new AdminConfigAppriseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigAppriseDtoWithDefaults

`func NewAdminConfigAppriseDtoWithDefaults() *AdminConfigAppriseDto`

NewAdminConfigAppriseDtoWithDefaults instantiates a new AdminConfigAppriseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetConfigId

`func (o *AdminConfigAppriseDto) GetConfigId() string`

GetConfigId returns the ConfigId field if non-nil, zero value otherwise.

### GetConfigIdOk

`func (o *AdminConfigAppriseDto) GetConfigIdOk() (*string, bool)`

GetConfigIdOk returns a tuple with the ConfigId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfigId

`func (o *AdminConfigAppriseDto) SetConfigId(v string)`

SetConfigId sets ConfigId field to given value.


### GetEnabled

`func (o *AdminConfigAppriseDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigAppriseDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigAppriseDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetPassword

`func (o *AdminConfigAppriseDto) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *AdminConfigAppriseDto) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *AdminConfigAppriseDto) SetPassword(v string)`

SetPassword sets Password field to given value.


### GetTimeout

`func (o *AdminConfigAppriseDto) GetTimeout() int32`

GetTimeout returns the Timeout field if non-nil, zero value otherwise.

### GetTimeoutOk

`func (o *AdminConfigAppriseDto) GetTimeoutOk() (*int32, bool)`

GetTimeoutOk returns a tuple with the Timeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeout

`func (o *AdminConfigAppriseDto) SetTimeout(v int32)`

SetTimeout sets Timeout field to given value.


### GetUrl

`func (o *AdminConfigAppriseDto) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *AdminConfigAppriseDto) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *AdminConfigAppriseDto) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetUsername

`func (o *AdminConfigAppriseDto) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *AdminConfigAppriseDto) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *AdminConfigAppriseDto) SetUsername(v string)`

SetUsername sets Username field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


