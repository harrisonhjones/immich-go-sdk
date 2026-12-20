# AppriseTagsResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Whether the Apprise configuration set by the administrator can be used | 
**Tags** | **[]string** | Tags in that configuration | 

## Methods

### NewAppriseTagsResponseDto

`func NewAppriseTagsResponseDto(enabled bool, tags []string, ) *AppriseTagsResponseDto`

NewAppriseTagsResponseDto instantiates a new AppriseTagsResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAppriseTagsResponseDtoWithDefaults

`func NewAppriseTagsResponseDtoWithDefaults() *AppriseTagsResponseDto`

NewAppriseTagsResponseDtoWithDefaults instantiates a new AppriseTagsResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *AppriseTagsResponseDto) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AppriseTagsResponseDto) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AppriseTagsResponseDto) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetTags

`func (o *AppriseTagsResponseDto) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *AppriseTagsResponseDto) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *AppriseTagsResponseDto) SetTags(v []string)`

SetTags sets Tags field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


