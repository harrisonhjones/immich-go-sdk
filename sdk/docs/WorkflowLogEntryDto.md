# WorkflowLogEntryDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**At** | **time.Time** | Workflow run date/time | 
**Id** | **string** | Workflow log entry ID | 
**LastStep** | Pointer to [**WorkflowLogEntryDtoLastStep**](WorkflowLogEntryDtoLastStep.md) |  | [optional] 
**Result** | [**WorkflowResult**](WorkflowResult.md) |  | 
**TriggerDataId** | Pointer to **string** | Workflow trigger data ID | [optional] 

## Methods

### NewWorkflowLogEntryDto

`func NewWorkflowLogEntryDto(at time.Time, id string, result WorkflowResult, ) *WorkflowLogEntryDto`

NewWorkflowLogEntryDto instantiates a new WorkflowLogEntryDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWorkflowLogEntryDtoWithDefaults

`func NewWorkflowLogEntryDtoWithDefaults() *WorkflowLogEntryDto`

NewWorkflowLogEntryDtoWithDefaults instantiates a new WorkflowLogEntryDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAt

`func (o *WorkflowLogEntryDto) GetAt() time.Time`

GetAt returns the At field if non-nil, zero value otherwise.

### GetAtOk

`func (o *WorkflowLogEntryDto) GetAtOk() (*time.Time, bool)`

GetAtOk returns a tuple with the At field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAt

`func (o *WorkflowLogEntryDto) SetAt(v time.Time)`

SetAt sets At field to given value.


### GetId

`func (o *WorkflowLogEntryDto) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WorkflowLogEntryDto) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WorkflowLogEntryDto) SetId(v string)`

SetId sets Id field to given value.


### GetLastStep

`func (o *WorkflowLogEntryDto) GetLastStep() WorkflowLogEntryDtoLastStep`

GetLastStep returns the LastStep field if non-nil, zero value otherwise.

### GetLastStepOk

`func (o *WorkflowLogEntryDto) GetLastStepOk() (*WorkflowLogEntryDtoLastStep, bool)`

GetLastStepOk returns a tuple with the LastStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastStep

`func (o *WorkflowLogEntryDto) SetLastStep(v WorkflowLogEntryDtoLastStep)`

SetLastStep sets LastStep field to given value.

### HasLastStep

`func (o *WorkflowLogEntryDto) HasLastStep() bool`

HasLastStep returns a boolean if a field has been set.

### GetResult

`func (o *WorkflowLogEntryDto) GetResult() WorkflowResult`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *WorkflowLogEntryDto) GetResultOk() (*WorkflowResult, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *WorkflowLogEntryDto) SetResult(v WorkflowResult)`

SetResult sets Result field to given value.


### GetTriggerDataId

`func (o *WorkflowLogEntryDto) GetTriggerDataId() string`

GetTriggerDataId returns the TriggerDataId field if non-nil, zero value otherwise.

### GetTriggerDataIdOk

`func (o *WorkflowLogEntryDto) GetTriggerDataIdOk() (*string, bool)`

GetTriggerDataIdOk returns a tuple with the TriggerDataId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggerDataId

`func (o *WorkflowLogEntryDto) SetTriggerDataId(v string)`

SetTriggerDataId sets TriggerDataId field to given value.

### HasTriggerDataId

`func (o *WorkflowLogEntryDto) HasTriggerDataId() bool`

HasTriggerDataId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


