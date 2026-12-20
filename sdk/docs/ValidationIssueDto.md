# ValidationIssueDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | [**ValidationIssueCode**](ValidationIssueCode.md) |  | 
**Exact** | Pointer to **bool** | Whether the value must equal the minimum/maximum (fixed length) | [optional] 
**Format** | Pointer to [**ValidationFormat**](ValidationFormat.md) |  | [optional] 
**Inclusive** | Pointer to **bool** | Whether the minimum or maximum is allowed itself | [optional] 
**Maximum** | Pointer to **float64** | Maximum, for too_big | [optional] 
**Message** | **string** | English error message | 
**Minimum** | Pointer to **float64** | Minimum, for too_small | [optional] 
**Path** | **[]string** | Path to the failed field, array indices as strings | 

## Methods

### NewValidationIssueDto

`func NewValidationIssueDto(code ValidationIssueCode, message string, path []string, ) *ValidationIssueDto`

NewValidationIssueDto instantiates a new ValidationIssueDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewValidationIssueDtoWithDefaults

`func NewValidationIssueDtoWithDefaults() *ValidationIssueDto`

NewValidationIssueDtoWithDefaults instantiates a new ValidationIssueDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *ValidationIssueDto) GetCode() ValidationIssueCode`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ValidationIssueDto) GetCodeOk() (*ValidationIssueCode, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ValidationIssueDto) SetCode(v ValidationIssueCode)`

SetCode sets Code field to given value.


### GetExact

`func (o *ValidationIssueDto) GetExact() bool`

GetExact returns the Exact field if non-nil, zero value otherwise.

### GetExactOk

`func (o *ValidationIssueDto) GetExactOk() (*bool, bool)`

GetExactOk returns a tuple with the Exact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExact

`func (o *ValidationIssueDto) SetExact(v bool)`

SetExact sets Exact field to given value.

### HasExact

`func (o *ValidationIssueDto) HasExact() bool`

HasExact returns a boolean if a field has been set.

### GetFormat

`func (o *ValidationIssueDto) GetFormat() ValidationFormat`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *ValidationIssueDto) GetFormatOk() (*ValidationFormat, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *ValidationIssueDto) SetFormat(v ValidationFormat)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *ValidationIssueDto) HasFormat() bool`

HasFormat returns a boolean if a field has been set.

### GetInclusive

`func (o *ValidationIssueDto) GetInclusive() bool`

GetInclusive returns the Inclusive field if non-nil, zero value otherwise.

### GetInclusiveOk

`func (o *ValidationIssueDto) GetInclusiveOk() (*bool, bool)`

GetInclusiveOk returns a tuple with the Inclusive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInclusive

`func (o *ValidationIssueDto) SetInclusive(v bool)`

SetInclusive sets Inclusive field to given value.

### HasInclusive

`func (o *ValidationIssueDto) HasInclusive() bool`

HasInclusive returns a boolean if a field has been set.

### GetMaximum

`func (o *ValidationIssueDto) GetMaximum() float64`

GetMaximum returns the Maximum field if non-nil, zero value otherwise.

### GetMaximumOk

`func (o *ValidationIssueDto) GetMaximumOk() (*float64, bool)`

GetMaximumOk returns a tuple with the Maximum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximum

`func (o *ValidationIssueDto) SetMaximum(v float64)`

SetMaximum sets Maximum field to given value.

### HasMaximum

`func (o *ValidationIssueDto) HasMaximum() bool`

HasMaximum returns a boolean if a field has been set.

### GetMessage

`func (o *ValidationIssueDto) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ValidationIssueDto) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ValidationIssueDto) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetMinimum

`func (o *ValidationIssueDto) GetMinimum() float64`

GetMinimum returns the Minimum field if non-nil, zero value otherwise.

### GetMinimumOk

`func (o *ValidationIssueDto) GetMinimumOk() (*float64, bool)`

GetMinimumOk returns a tuple with the Minimum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimum

`func (o *ValidationIssueDto) SetMinimum(v float64)`

SetMinimum sets Minimum field to given value.

### HasMinimum

`func (o *ValidationIssueDto) HasMinimum() bool`

HasMinimum returns a boolean if a field has been set.

### GetPath

`func (o *ValidationIssueDto) GetPath() []string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *ValidationIssueDto) GetPathOk() (*[]string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *ValidationIssueDto) SetPath(v []string)`

SetPath sets Path field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


