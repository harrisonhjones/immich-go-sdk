# AdminConfigIntegrityJobDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CronExpression** | **string** | Cron expression for when the integrity check should run | 
**Enabled** | **bool** | Enabled | 

## Methods

### NewAdminConfigIntegrityJobDto

`func NewAdminConfigIntegrityJobDto(cronExpression string, enabled bool, ) *AdminConfigIntegrityJobDto`

NewAdminConfigIntegrityJobDto instantiates a new AdminConfigIntegrityJobDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigIntegrityJobDtoWithDefaults

`func NewAdminConfigIntegrityJobDtoWithDefaults() *AdminConfigIntegrityJobDto`

NewAdminConfigIntegrityJobDtoWithDefaults instantiates a new AdminConfigIntegrityJobDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCronExpression

`func (o *AdminConfigIntegrityJobDto) GetCronExpression() string`

GetCronExpression returns the CronExpression field if non-nil, zero value otherwise.

### GetCronExpressionOk

`func (o *AdminConfigIntegrityJobDto) GetCronExpressionOk() (*string, bool)`

GetCronExpressionOk returns a tuple with the CronExpression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronExpression

`func (o *AdminConfigIntegrityJobDto) SetCronExpression(v string)`

SetCronExpression sets CronExpression field to given value.


### GetEnabled

`func (o *AdminConfigIntegrityJobDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigIntegrityJobDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigIntegrityJobDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


