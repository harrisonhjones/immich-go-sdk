# AdminConfigSmtpDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Whether SMTP email notifications are enabled | 
**From** | **string** | Email address to send from | 
**ReplyTo** | **string** | Email address for replies | 
**Transport** | [**AdminConfigSmtpTransportDto**](AdminConfigSmtpTransportDto.md) |  | 

## Methods

### NewAdminConfigSmtpDto

`func NewAdminConfigSmtpDto(enabled bool, from string, replyTo string, transport AdminConfigSmtpTransportDto, ) *AdminConfigSmtpDto`

NewAdminConfigSmtpDto instantiates a new AdminConfigSmtpDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigSmtpDtoWithDefaults

`func NewAdminConfigSmtpDtoWithDefaults() *AdminConfigSmtpDto`

NewAdminConfigSmtpDtoWithDefaults instantiates a new AdminConfigSmtpDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *AdminConfigSmtpDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigSmtpDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigSmtpDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetFrom

`func (o *AdminConfigSmtpDto) GetFrom() string`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *AdminConfigSmtpDto) GetFromOk() (*string, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *AdminConfigSmtpDto) SetFrom(v string)`

SetFrom sets From field to given value.


### GetReplyTo

`func (o *AdminConfigSmtpDto) GetReplyTo() string`

GetReplyTo returns the ReplyTo field if non-nil, zero value otherwise.

### GetReplyToOk

`func (o *AdminConfigSmtpDto) GetReplyToOk() (*string, bool)`

GetReplyToOk returns a tuple with the ReplyTo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyTo

`func (o *AdminConfigSmtpDto) SetReplyTo(v string)`

SetReplyTo sets ReplyTo field to given value.


### GetTransport

`func (o *AdminConfigSmtpDto) GetTransport() AdminConfigSmtpTransportDto`

GetTransport returns the Transport field if non-nil, zero value otherwise.

### GetTransportOk

`func (o *AdminConfigSmtpDto) GetTransportOk() (*AdminConfigSmtpTransportDto, bool)`

GetTransportOk returns a tuple with the Transport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransport

`func (o *AdminConfigSmtpDto) SetTransport(v AdminConfigSmtpTransportDto)`

SetTransport sets Transport field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


