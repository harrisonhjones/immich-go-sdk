# AdminConfigDatabaseBackupDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CronExpression** | **string** | Cron expression | 
**Enabled** | **bool** | Enabled | 
**KeepLastAmount** | **int64** | Keep last amount | 

## Methods

### NewAdminConfigDatabaseBackupDto

`func NewAdminConfigDatabaseBackupDto(cronExpression string, enabled bool, keepLastAmount int64, ) *AdminConfigDatabaseBackupDto`

NewAdminConfigDatabaseBackupDto instantiates a new AdminConfigDatabaseBackupDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigDatabaseBackupDtoWithDefaults

`func NewAdminConfigDatabaseBackupDtoWithDefaults() *AdminConfigDatabaseBackupDto`

NewAdminConfigDatabaseBackupDtoWithDefaults instantiates a new AdminConfigDatabaseBackupDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCronExpression

`func (o *AdminConfigDatabaseBackupDto) GetCronExpression() string`

GetCronExpression returns the CronExpression field if non-nil, zero value otherwise.

### GetCronExpressionOk

`func (o *AdminConfigDatabaseBackupDto) GetCronExpressionOk() (*string, bool)`

GetCronExpressionOk returns a tuple with the CronExpression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronExpression

`func (o *AdminConfigDatabaseBackupDto) SetCronExpression(v string)`

SetCronExpression sets CronExpression field to given value.


### GetEnabled

`func (o *AdminConfigDatabaseBackupDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigDatabaseBackupDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigDatabaseBackupDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetKeepLastAmount

`func (o *AdminConfigDatabaseBackupDto) GetKeepLastAmount() int64`

GetKeepLastAmount returns the KeepLastAmount field if non-nil, zero value otherwise.

### GetKeepLastAmountOk

`func (o *AdminConfigDatabaseBackupDto) GetKeepLastAmountOk() (*int64, bool)`

GetKeepLastAmountOk returns a tuple with the KeepLastAmount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepLastAmount

`func (o *AdminConfigDatabaseBackupDto) SetKeepLastAmount(v int64)`

SetKeepLastAmount sets KeepLastAmount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


