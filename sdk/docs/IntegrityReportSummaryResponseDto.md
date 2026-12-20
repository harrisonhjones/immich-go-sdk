# IntegrityReportSummaryResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChecksumMismatch** | **int64** |  | 
**MissingFile** | **int64** |  | 
**UntrackedFile** | **int64** |  | 

## Methods

### NewIntegrityReportSummaryResponseDto

`func NewIntegrityReportSummaryResponseDto(checksumMismatch int64, missingFile int64, untrackedFile int64, ) *IntegrityReportSummaryResponseDto`

NewIntegrityReportSummaryResponseDto instantiates a new IntegrityReportSummaryResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIntegrityReportSummaryResponseDtoWithDefaults

`func NewIntegrityReportSummaryResponseDtoWithDefaults() *IntegrityReportSummaryResponseDto`

NewIntegrityReportSummaryResponseDtoWithDefaults instantiates a new IntegrityReportSummaryResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetChecksumMismatch

`func (o *IntegrityReportSummaryResponseDto) GetChecksumMismatch() int64`

GetChecksumMismatch returns the ChecksumMismatch field if non-nil, zero value otherwise.

### GetChecksumMismatchOk

`func (o *IntegrityReportSummaryResponseDto) GetChecksumMismatchOk() (*int64, bool)`

GetChecksumMismatchOk returns a tuple with the ChecksumMismatch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecksumMismatch

`func (o *IntegrityReportSummaryResponseDto) SetChecksumMismatch(v int64)`

SetChecksumMismatch sets ChecksumMismatch field to given value.


### GetMissingFile

`func (o *IntegrityReportSummaryResponseDto) GetMissingFile() int64`

GetMissingFile returns the MissingFile field if non-nil, zero value otherwise.

### GetMissingFileOk

`func (o *IntegrityReportSummaryResponseDto) GetMissingFileOk() (*int64, bool)`

GetMissingFileOk returns a tuple with the MissingFile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMissingFile

`func (o *IntegrityReportSummaryResponseDto) SetMissingFile(v int64)`

SetMissingFile sets MissingFile field to given value.


### GetUntrackedFile

`func (o *IntegrityReportSummaryResponseDto) GetUntrackedFile() int64`

GetUntrackedFile returns the UntrackedFile field if non-nil, zero value otherwise.

### GetUntrackedFileOk

`func (o *IntegrityReportSummaryResponseDto) GetUntrackedFileOk() (*int64, bool)`

GetUntrackedFileOk returns a tuple with the UntrackedFile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUntrackedFile

`func (o *IntegrityReportSummaryResponseDto) SetUntrackedFile(v int64)`

SetUntrackedFile sets UntrackedFile field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


