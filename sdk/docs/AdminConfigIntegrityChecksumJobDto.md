# AdminConfigIntegrityChecksumJobDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CronExpression** | **string** | Cron expression for when the integrity check should run | 
**Enabled** | **bool** | Enabled | 
**PercentageLimit** | **float64** | Percentage limit of the integrity checksum job | 
**TimeLimit** | **int64** | How long the integrity checksum job may run for | 

## Methods

### NewAdminConfigIntegrityChecksumJobDto

`func NewAdminConfigIntegrityChecksumJobDto(cronExpression string, enabled bool, percentageLimit float64, timeLimit int64, ) *AdminConfigIntegrityChecksumJobDto`

NewAdminConfigIntegrityChecksumJobDto instantiates a new AdminConfigIntegrityChecksumJobDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigIntegrityChecksumJobDtoWithDefaults

`func NewAdminConfigIntegrityChecksumJobDtoWithDefaults() *AdminConfigIntegrityChecksumJobDto`

NewAdminConfigIntegrityChecksumJobDtoWithDefaults instantiates a new AdminConfigIntegrityChecksumJobDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCronExpression

`func (o *AdminConfigIntegrityChecksumJobDto) GetCronExpression() string`

GetCronExpression returns the CronExpression field if non-nil, zero value otherwise.

### GetCronExpressionOk

`func (o *AdminConfigIntegrityChecksumJobDto) GetCronExpressionOk() (*string, bool)`

GetCronExpressionOk returns a tuple with the CronExpression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronExpression

`func (o *AdminConfigIntegrityChecksumJobDto) SetCronExpression(v string)`

SetCronExpression sets CronExpression field to given value.


### GetEnabled

`func (o *AdminConfigIntegrityChecksumJobDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AdminConfigIntegrityChecksumJobDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AdminConfigIntegrityChecksumJobDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetPercentageLimit

`func (o *AdminConfigIntegrityChecksumJobDto) GetPercentageLimit() float64`

GetPercentageLimit returns the PercentageLimit field if non-nil, zero value otherwise.

### GetPercentageLimitOk

`func (o *AdminConfigIntegrityChecksumJobDto) GetPercentageLimitOk() (*float64, bool)`

GetPercentageLimitOk returns a tuple with the PercentageLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPercentageLimit

`func (o *AdminConfigIntegrityChecksumJobDto) SetPercentageLimit(v float64)`

SetPercentageLimit sets PercentageLimit field to given value.


### GetTimeLimit

`func (o *AdminConfigIntegrityChecksumJobDto) GetTimeLimit() int64`

GetTimeLimit returns the TimeLimit field if non-nil, zero value otherwise.

### GetTimeLimitOk

`func (o *AdminConfigIntegrityChecksumJobDto) GetTimeLimitOk() (*int64, bool)`

GetTimeLimitOk returns a tuple with the TimeLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeLimit

`func (o *AdminConfigIntegrityChecksumJobDto) SetTimeLimit(v int64)`

SetTimeLimit sets TimeLimit field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


