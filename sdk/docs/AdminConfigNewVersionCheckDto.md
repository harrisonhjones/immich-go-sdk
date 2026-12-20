# AdminConfigNewVersionCheckDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Channel** | [**ReleaseChannel**](ReleaseChannel.md) |  | 
**Enabled** | **bool** | Enabled | 

## Methods

### NewAdminConfigNewVersionCheckDto

`func NewAdminConfigNewVersionCheckDto(channel ReleaseChannel, enabled bool, ) *AdminConfigNewVersionCheckDto`

NewAdminConfigNewVersionCheckDto instantiates a new AdminConfigNewVersionCheckDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigNewVersionCheckDtoWithDefaults

`func NewAdminConfigNewVersionCheckDtoWithDefaults() *AdminConfigNewVersionCheckDto`

NewAdminConfigNewVersionCheckDtoWithDefaults instantiates a new AdminConfigNewVersionCheckDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetChannel

`func (o *AdminConfigNewVersionCheckDto) GetChannel() ReleaseChannel`

GetChannel returns the Channel field if non-nil, zero value otherwise.

### GetChannelOk

`func (o *AdminConfigNewVersionCheckDto) GetChannelOk() (*ReleaseChannel, bool)`

GetChannelOk returns a tuple with the Channel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannel

`func (o *AdminConfigNewVersionCheckDto) SetChannel(v ReleaseChannel)`

SetChannel sets Channel field to given value.


### GetEnabled

`func (o *AdminConfigNewVersionCheckDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigNewVersionCheckDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigNewVersionCheckDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


