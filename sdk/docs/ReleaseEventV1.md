# ReleaseEventV1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CheckedAt** | **string** | When the server last checked for a latest version. As an ISO timestamp | 
**IsAvailable** | **bool** | Whether a new version is available | 
**ReleaseVersion** | [**ServerVersionResponseDto**](ServerVersionResponseDto.md) |  | 
**ServerVersion** | [**ServerVersionResponseDto**](ServerVersionResponseDto.md) |  | 
**Type** | [**NullableReleaseType**](ReleaseType.md) | Release type | 

## Methods

### NewReleaseEventV1

`func NewReleaseEventV1(checkedAt string, isAvailable bool, releaseVersion ServerVersionResponseDto, serverVersion ServerVersionResponseDto, type_ NullableReleaseType, ) *ReleaseEventV1`

NewReleaseEventV1 instantiates a new ReleaseEventV1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReleaseEventV1WithDefaults

`func NewReleaseEventV1WithDefaults() *ReleaseEventV1`

NewReleaseEventV1WithDefaults instantiates a new ReleaseEventV1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCheckedAt

`func (o *ReleaseEventV1) GetCheckedAt() string`

GetCheckedAt returns the CheckedAt field if non-nil, zero value otherwise.

### GetCheckedAtOk

`func (o *ReleaseEventV1) GetCheckedAtOk() (*string, bool)`

GetCheckedAtOk returns a tuple with the CheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckedAt

`func (o *ReleaseEventV1) SetCheckedAt(v string)`

SetCheckedAt sets CheckedAt field to given value.


### GetIsAvailable

`func (o *ReleaseEventV1) GetIsAvailable() bool`

GetIsAvailable returns the IsAvailable field if non-nil, zero value otherwise.

### GetIsAvailableOk

`func (o *ReleaseEventV1) GetIsAvailableOk() (*bool, bool)`

GetIsAvailableOk returns a tuple with the IsAvailable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAvailable

`func (o *ReleaseEventV1) SetIsAvailable(v bool)`

SetIsAvailable sets IsAvailable field to given value.


### GetReleaseVersion

`func (o *ReleaseEventV1) GetReleaseVersion() ServerVersionResponseDto`

GetReleaseVersion returns the ReleaseVersion field if non-nil, zero value otherwise.

### GetReleaseVersionOk

`func (o *ReleaseEventV1) GetReleaseVersionOk() (*ServerVersionResponseDto, bool)`

GetReleaseVersionOk returns a tuple with the ReleaseVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleaseVersion

`func (o *ReleaseEventV1) SetReleaseVersion(v ServerVersionResponseDto)`

SetReleaseVersion sets ReleaseVersion field to given value.


### GetServerVersion

`func (o *ReleaseEventV1) GetServerVersion() ServerVersionResponseDto`

GetServerVersion returns the ServerVersion field if non-nil, zero value otherwise.

### GetServerVersionOk

`func (o *ReleaseEventV1) GetServerVersionOk() (*ServerVersionResponseDto, bool)`

GetServerVersionOk returns a tuple with the ServerVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerVersion

`func (o *ReleaseEventV1) SetServerVersion(v ServerVersionResponseDto)`

SetServerVersion sets ServerVersion field to given value.


### GetType

`func (o *ReleaseEventV1) GetType() ReleaseType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ReleaseEventV1) GetTypeOk() (*ReleaseType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ReleaseEventV1) SetType(v ReleaseType)`

SetType sets Type field to given value.


### SetTypeNil

`func (o *ReleaseEventV1) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *ReleaseEventV1) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


