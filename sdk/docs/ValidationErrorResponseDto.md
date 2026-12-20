# ValidationErrorResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Errors** | [**[]ValidationIssueDto**](ValidationIssueDto.md) | Validation issues | 
**Message** | **string** | Error message | 

## Methods

### NewValidationErrorResponseDto

`func NewValidationErrorResponseDto(errors []ValidationIssueDto, message string, ) *ValidationErrorResponseDto`

NewValidationErrorResponseDto instantiates a new ValidationErrorResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewValidationErrorResponseDtoWithDefaults

`func NewValidationErrorResponseDtoWithDefaults() *ValidationErrorResponseDto`

NewValidationErrorResponseDtoWithDefaults instantiates a new ValidationErrorResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetErrors

`func (o *ValidationErrorResponseDto) GetErrors() []ValidationIssueDto`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *ValidationErrorResponseDto) GetErrorsOk() (*[]ValidationIssueDto, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *ValidationErrorResponseDto) SetErrors(v []ValidationIssueDto)`

SetErrors sets Errors field to given value.


### GetMessage

`func (o *ValidationErrorResponseDto) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ValidationErrorResponseDto) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ValidationErrorResponseDto) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


