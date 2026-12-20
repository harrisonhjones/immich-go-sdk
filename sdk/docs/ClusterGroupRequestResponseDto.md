# ClusterGroupRequestResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterGroupId** | **string** | Cluster group the user is invited to join | 
**CreatedAt** | **time.Time** | Creation date | 
**Id** | **string** | Request ID | 
**UserId** | **string** | User the request was created for | 

## Methods

### NewClusterGroupRequestResponseDto

`func NewClusterGroupRequestResponseDto(clusterGroupId string, createdAt time.Time, id string, userId string, ) *ClusterGroupRequestResponseDto`

NewClusterGroupRequestResponseDto instantiates a new ClusterGroupRequestResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterGroupRequestResponseDtoWithDefaults

`func NewClusterGroupRequestResponseDtoWithDefaults() *ClusterGroupRequestResponseDto`

NewClusterGroupRequestResponseDtoWithDefaults instantiates a new ClusterGroupRequestResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClusterGroupId

`func (o *ClusterGroupRequestResponseDto) GetClusterGroupId() string`

GetClusterGroupId returns the ClusterGroupId field if non-nil, zero value otherwise.

### GetClusterGroupIdOk

`func (o *ClusterGroupRequestResponseDto) GetClusterGroupIdOk() (*string, bool)`

GetClusterGroupIdOk returns a tuple with the ClusterGroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterGroupId

`func (o *ClusterGroupRequestResponseDto) SetClusterGroupId(v string)`

SetClusterGroupId sets ClusterGroupId field to given value.


### GetCreatedAt

`func (o *ClusterGroupRequestResponseDto) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClusterGroupRequestResponseDto) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClusterGroupRequestResponseDto) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetId

`func (o *ClusterGroupRequestResponseDto) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterGroupRequestResponseDto) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterGroupRequestResponseDto) SetId(v string)`

SetId sets Id field to given value.


### GetUserId

`func (o *ClusterGroupRequestResponseDto) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *ClusterGroupRequestResponseDto) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *ClusterGroupRequestResponseDto) SetUserId(v string)`

SetUserId sets UserId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


