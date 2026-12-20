# AdminConfigIntegrityChecksDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChecksumFiles** | [**AdminConfigIntegrityChecksumJobDto**](AdminConfigIntegrityChecksumJobDto.md) |  | 
**MissingFiles** | [**AdminConfigIntegrityJobDto**](AdminConfigIntegrityJobDto.md) |  | 
**UntrackedFiles** | [**AdminConfigIntegrityJobDto**](AdminConfigIntegrityJobDto.md) |  | 

## Methods

### NewAdminConfigIntegrityChecksDto

`func NewAdminConfigIntegrityChecksDto(checksumFiles AdminConfigIntegrityChecksumJobDto, missingFiles AdminConfigIntegrityJobDto, untrackedFiles AdminConfigIntegrityJobDto, ) *AdminConfigIntegrityChecksDto`

NewAdminConfigIntegrityChecksDto instantiates a new AdminConfigIntegrityChecksDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigIntegrityChecksDtoWithDefaults

`func NewAdminConfigIntegrityChecksDtoWithDefaults() *AdminConfigIntegrityChecksDto`

NewAdminConfigIntegrityChecksDtoWithDefaults instantiates a new AdminConfigIntegrityChecksDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetChecksumFiles

`func (o *AdminConfigIntegrityChecksDto) GetChecksumFiles() AdminConfigIntegrityChecksumJobDto`

GetChecksumFiles returns the ChecksumFiles field if non-nil, zero value otherwise.

### GetChecksumFilesOk

`func (o *AdminConfigIntegrityChecksDto) GetChecksumFilesOk() (*AdminConfigIntegrityChecksumJobDto, bool)`

GetChecksumFilesOk returns a tuple with the ChecksumFiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecksumFiles

`func (o *AdminConfigIntegrityChecksDto) SetChecksumFiles(v AdminConfigIntegrityChecksumJobDto)`

SetChecksumFiles sets ChecksumFiles field to given value.


### GetMissingFiles

`func (o *AdminConfigIntegrityChecksDto) GetMissingFiles() AdminConfigIntegrityJobDto`

GetMissingFiles returns the MissingFiles field if non-nil, zero value otherwise.

### GetMissingFilesOk

`func (o *AdminConfigIntegrityChecksDto) GetMissingFilesOk() (*AdminConfigIntegrityJobDto, bool)`

GetMissingFilesOk returns a tuple with the MissingFiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMissingFiles

`func (o *AdminConfigIntegrityChecksDto) SetMissingFiles(v AdminConfigIntegrityJobDto)`

SetMissingFiles sets MissingFiles field to given value.


### GetUntrackedFiles

`func (o *AdminConfigIntegrityChecksDto) GetUntrackedFiles() AdminConfigIntegrityJobDto`

GetUntrackedFiles returns the UntrackedFiles field if non-nil, zero value otherwise.

### GetUntrackedFilesOk

`func (o *AdminConfigIntegrityChecksDto) GetUntrackedFilesOk() (*AdminConfigIntegrityJobDto, bool)`

GetUntrackedFilesOk returns a tuple with the UntrackedFiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUntrackedFiles

`func (o *AdminConfigIntegrityChecksDto) SetUntrackedFiles(v AdminConfigIntegrityJobDto)`

SetUntrackedFiles sets UntrackedFiles field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


