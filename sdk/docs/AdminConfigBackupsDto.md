# AdminConfigBackupsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Database** | [**AdminConfigDatabaseBackupDto**](AdminConfigDatabaseBackupDto.md) |  | 

## Methods

### NewAdminConfigBackupsDto

`func NewAdminConfigBackupsDto(database AdminConfigDatabaseBackupDto, ) *AdminConfigBackupsDto`

NewAdminConfigBackupsDto instantiates a new AdminConfigBackupsDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigBackupsDtoWithDefaults

`func NewAdminConfigBackupsDtoWithDefaults() *AdminConfigBackupsDto`

NewAdminConfigBackupsDtoWithDefaults instantiates a new AdminConfigBackupsDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDatabase

`func (o *AdminConfigBackupsDto) GetDatabase() AdminConfigDatabaseBackupDto`

GetDatabase returns the Database field if non-nil, zero value otherwise.

### GetDatabaseOk

`func (o *AdminConfigBackupsDto) GetDatabaseOk() (*AdminConfigDatabaseBackupDto, bool)`

GetDatabaseOk returns a tuple with the Database field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabase

`func (o *AdminConfigBackupsDto) SetDatabase(v AdminConfigDatabaseBackupDto)`

SetDatabase sets Database field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


