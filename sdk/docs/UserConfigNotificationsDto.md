# UserConfigNotificationsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Apprise** | [**UserConfigAppriseDto**](UserConfigAppriseDto.md) |  | 
**Smtp** | [**UserConfigSmtpDto**](UserConfigSmtpDto.md) |  | 

## Methods

### NewUserConfigNotificationsDto

`func NewUserConfigNotificationsDto(apprise UserConfigAppriseDto, smtp UserConfigSmtpDto, ) *UserConfigNotificationsDto`

NewUserConfigNotificationsDto instantiates a new UserConfigNotificationsDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUserConfigNotificationsDtoWithDefaults

`func NewUserConfigNotificationsDtoWithDefaults() *UserConfigNotificationsDto`

NewUserConfigNotificationsDtoWithDefaults instantiates a new UserConfigNotificationsDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApprise

`func (o *UserConfigNotificationsDto) GetApprise() UserConfigAppriseDto`

GetApprise returns the Apprise field if non-nil, zero value otherwise.

### GetAppriseOk

`func (o *UserConfigNotificationsDto) GetAppriseOk() (*UserConfigAppriseDto, bool)`

GetAppriseOk returns a tuple with the Apprise field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprise

`func (o *UserConfigNotificationsDto) SetApprise(v UserConfigAppriseDto)`

SetApprise sets Apprise field to given value.


### GetSmtp

`func (o *UserConfigNotificationsDto) GetSmtp() UserConfigSmtpDto`

GetSmtp returns the Smtp field if non-nil, zero value otherwise.

### GetSmtpOk

`func (o *UserConfigNotificationsDto) GetSmtpOk() (*UserConfigSmtpDto, bool)`

GetSmtpOk returns a tuple with the Smtp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmtp

`func (o *UserConfigNotificationsDto) SetSmtp(v UserConfigSmtpDto)`

SetSmtp sets Smtp field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


