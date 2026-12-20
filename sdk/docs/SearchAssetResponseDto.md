# SearchAssetResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Count** | **int64** | Number of assets in this page | 
**Items** | [**[]AssetResponseDto**](AssetResponseDto.md) |  | 
**NextCursor** | **NullableString** | Cursor for the next page of results | 
**NextPage** | **NullableString** | Next page token | 

## Methods

### NewSearchAssetResponseDto

`func NewSearchAssetResponseDto(count int64, items []AssetResponseDto, nextCursor NullableString, nextPage NullableString, ) *SearchAssetResponseDto`

NewSearchAssetResponseDto instantiates a new SearchAssetResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchAssetResponseDtoWithDefaults

`func NewSearchAssetResponseDtoWithDefaults() *SearchAssetResponseDto`

NewSearchAssetResponseDtoWithDefaults instantiates a new SearchAssetResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCount

`func (o *SearchAssetResponseDto) GetCount() int64`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *SearchAssetResponseDto) GetCountOk() (*int64, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *SearchAssetResponseDto) SetCount(v int64)`

SetCount sets Count field to given value.


### GetItems

`func (o *SearchAssetResponseDto) GetItems() []AssetResponseDto`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *SearchAssetResponseDto) GetItemsOk() (*[]AssetResponseDto, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *SearchAssetResponseDto) SetItems(v []AssetResponseDto)`

SetItems sets Items field to given value.


### GetNextCursor

`func (o *SearchAssetResponseDto) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *SearchAssetResponseDto) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *SearchAssetResponseDto) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *SearchAssetResponseDto) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *SearchAssetResponseDto) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil
### GetNextPage

`func (o *SearchAssetResponseDto) GetNextPage() string`

GetNextPage returns the NextPage field if non-nil, zero value otherwise.

### GetNextPageOk

`func (o *SearchAssetResponseDto) GetNextPageOk() (*string, bool)`

GetNextPageOk returns a tuple with the NextPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPage

`func (o *SearchAssetResponseDto) SetNextPage(v string)`

SetNextPage sets NextPage field to given value.


### SetNextPageNil

`func (o *SearchAssetResponseDto) SetNextPageNil(b bool)`

 SetNextPageNil sets the value for NextPage to be an explicit nil

### UnsetNextPage
`func (o *SearchAssetResponseDto) UnsetNextPage()`

UnsetNextPage ensures that no value is present for NextPage, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


