# AdminConfigNotificationsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Apprise** | [**AdminConfigAppriseDto**](AdminConfigAppriseDto.md) |  | 
**Smtp** | [**AdminConfigSmtpDto**](AdminConfigSmtpDto.md) |  | 

## Methods

### NewAdminConfigNotificationsDto

`func NewAdminConfigNotificationsDto(apprise AdminConfigAppriseDto, smtp AdminConfigSmtpDto, ) *AdminConfigNotificationsDto`

NewAdminConfigNotificationsDto instantiates a new AdminConfigNotificationsDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigNotificationsDtoWithDefaults

`func NewAdminConfigNotificationsDtoWithDefaults() *AdminConfigNotificationsDto`

NewAdminConfigNotificationsDtoWithDefaults instantiates a new AdminConfigNotificationsDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApprise

`func (o *AdminConfigNotificationsDto) GetApprise() AdminConfigAppriseDto`

GetApprise returns the Apprise field if non-nil, zero value otherwise.

### GetAppriseOk

`func (o *AdminConfigNotificationsDto) GetAppriseOk() (*AdminConfigAppriseDto, bool)`

GetAppriseOk returns a tuple with the Apprise field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprise

`func (o *AdminConfigNotificationsDto) SetApprise(v AdminConfigAppriseDto)`

SetApprise sets Apprise field to given value.


### GetSmtp

`func (o *AdminConfigNotificationsDto) GetSmtp() AdminConfigSmtpDto`

GetSmtp returns the Smtp field if non-nil, zero value otherwise.

### GetSmtpOk

`func (o *AdminConfigNotificationsDto) GetSmtpOk() (*AdminConfigSmtpDto, bool)`

GetSmtpOk returns a tuple with the Smtp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmtp

`func (o *AdminConfigNotificationsDto) SetSmtp(v AdminConfigSmtpDto)`

SetSmtp sets Smtp field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


