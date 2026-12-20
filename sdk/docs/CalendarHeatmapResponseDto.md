# CalendarHeatmapResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**From** | **string** | Start date in UTC | 
**Series** | [**[]CalendarHeatmapResponseDtoSeriesInner**](CalendarHeatmapResponseDtoSeriesInner.md) |  | 
**To** | **string** | End date in UTC | 
**TotalCount** | **int64** | Total activity count over the period | 

## Methods

### NewCalendarHeatmapResponseDto

`func NewCalendarHeatmapResponseDto(from string, series []CalendarHeatmapResponseDtoSeriesInner, to string, totalCount int64, ) *CalendarHeatmapResponseDto`

NewCalendarHeatmapResponseDto instantiates a new CalendarHeatmapResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCalendarHeatmapResponseDtoWithDefaults

`func NewCalendarHeatmapResponseDtoWithDefaults() *CalendarHeatmapResponseDto`

NewCalendarHeatmapResponseDtoWithDefaults instantiates a new CalendarHeatmapResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFrom

`func (o *CalendarHeatmapResponseDto) GetFrom() string`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *CalendarHeatmapResponseDto) GetFromOk() (*string, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *CalendarHeatmapResponseDto) SetFrom(v string)`

SetFrom sets From field to given value.


### GetSeries

`func (o *CalendarHeatmapResponseDto) GetSeries() []CalendarHeatmapResponseDtoSeriesInner`

GetSeries returns the Series field if non-nil, zero value otherwise.

### GetSeriesOk

`func (o *CalendarHeatmapResponseDto) GetSeriesOk() (*[]CalendarHeatmapResponseDtoSeriesInner, bool)`

GetSeriesOk returns a tuple with the Series field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeries

`func (o *CalendarHeatmapResponseDto) SetSeries(v []CalendarHeatmapResponseDtoSeriesInner)`

SetSeries sets Series field to given value.


### GetTo

`func (o *CalendarHeatmapResponseDto) GetTo() string`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *CalendarHeatmapResponseDto) GetToOk() (*string, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *CalendarHeatmapResponseDto) SetTo(v string)`

SetTo sets To field to given value.


### GetTotalCount

`func (o *CalendarHeatmapResponseDto) GetTotalCount() int64`

GetTotalCount returns the TotalCount field if non-nil, zero value otherwise.

### GetTotalCountOk

`func (o *CalendarHeatmapResponseDto) GetTotalCountOk() (*int64, bool)`

GetTotalCountOk returns a tuple with the TotalCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCount

`func (o *CalendarHeatmapResponseDto) SetTotalCount(v int64)`

SetTotalCount sets TotalCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


