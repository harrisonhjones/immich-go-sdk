# \DeprecatedAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetConfig**](DeprecatedAPI.md#GetConfig) | **Get** /system-config | Get system configuration
[**GetConfigDefaults**](DeprecatedAPI.md#GetConfigDefaults) | **Get** /system-config/defaults | Get system configuration defaults
[**GetNotificationTemplateAdmin**](DeprecatedAPI.md#GetNotificationTemplateAdmin) | **Post** /admin/notifications/templates/{name} | Render email template
[**GetQueuesLegacy**](DeprecatedAPI.md#GetQueuesLegacy) | **Get** /jobs | Retrieve queue counts and status
[**GetServerConfig**](DeprecatedAPI.md#GetServerConfig) | **Get** /server/config | Get config
[**GetServerFeatures**](DeprecatedAPI.md#GetServerFeatures) | **Get** /server/features | Get features
[**GetStorageTemplateOptions**](DeprecatedAPI.md#GetStorageTemplateOptions) | **Get** /system-config/storage-template-options | Get storage template options
[**MergePersonLegacy**](DeprecatedAPI.md#MergePersonLegacy) | **Post** /people/{id}/merge | Merge people
[**RunQueueCommandLegacy**](DeprecatedAPI.md#RunQueueCommandLegacy) | **Put** /jobs/{name} | Run jobs
[**SearchLargeAssets**](DeprecatedAPI.md#SearchLargeAssets) | **Post** /search/large-assets | Search large assets
[**UpdateConfig**](DeprecatedAPI.md#UpdateConfig) | **Put** /system-config | Update system configuration



## GetConfig

> AdminConfigDto GetConfig(ctx).Execute()

Get system configuration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.GetConfig(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.GetConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetConfig`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.GetConfig`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetConfigRequest struct via the builder pattern


### Return type

[**AdminConfigDto**](AdminConfigDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetConfigDefaults

> AdminConfigDto GetConfigDefaults(ctx).Execute()

Get system configuration defaults



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.GetConfigDefaults(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.GetConfigDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetConfigDefaults`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.GetConfigDefaults`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetConfigDefaultsRequest struct via the builder pattern


### Return type

[**AdminConfigDto**](AdminConfigDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetNotificationTemplateAdmin

> TemplateResponseDto GetNotificationTemplateAdmin(ctx, name).TemplateDto(templateDto).Execute()

Render email template



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {
	name := "name_example" // string | 
	templateDto := *openapiclient.NewTemplateDto("Template_example") // TemplateDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.GetNotificationTemplateAdmin(context.Background(), name).TemplateDto(templateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.GetNotificationTemplateAdmin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNotificationTemplateAdmin`: TemplateResponseDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.GetNotificationTemplateAdmin`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**name** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetNotificationTemplateAdminRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **templateDto** | [**TemplateDto**](TemplateDto.md) |  | 

### Return type

[**TemplateResponseDto**](TemplateResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetQueuesLegacy

> QueuesResponseLegacyDto GetQueuesLegacy(ctx).Execute()

Retrieve queue counts and status



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.GetQueuesLegacy(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.GetQueuesLegacy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetQueuesLegacy`: QueuesResponseLegacyDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.GetQueuesLegacy`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetQueuesLegacyRequest struct via the builder pattern


### Return type

[**QueuesResponseLegacyDto**](QueuesResponseLegacyDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerConfig

> ServerConfigDto GetServerConfig(ctx).Execute()

Get config



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.GetServerConfig(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.GetServerConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerConfig`: ServerConfigDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.GetServerConfig`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerConfigRequest struct via the builder pattern


### Return type

[**ServerConfigDto**](ServerConfigDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerFeatures

> ServerFeaturesDto GetServerFeatures(ctx).Execute()

Get features



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.GetServerFeatures(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.GetServerFeatures``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerFeatures`: ServerFeaturesDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.GetServerFeatures`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerFeaturesRequest struct via the builder pattern


### Return type

[**ServerFeaturesDto**](ServerFeaturesDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetStorageTemplateOptions

> SystemConfigTemplateStorageOptionDto GetStorageTemplateOptions(ctx).Execute()

Get storage template options



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.GetStorageTemplateOptions(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.GetStorageTemplateOptions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetStorageTemplateOptions`: SystemConfigTemplateStorageOptionDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.GetStorageTemplateOptions`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorageTemplateOptionsRequest struct via the builder pattern


### Return type

[**SystemConfigTemplateStorageOptionDto**](SystemConfigTemplateStorageOptionDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## MergePersonLegacy

> []BulkIdResponseDto MergePersonLegacy(ctx, id).MergePersonDto(mergePersonDto).Execute()

Merge people



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	mergePersonDto := *openapiclient.NewMergePersonDto([]string{"Ids_example"}) // MergePersonDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.MergePersonLegacy(context.Background(), id).MergePersonDto(mergePersonDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.MergePersonLegacy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `MergePersonLegacy`: []BulkIdResponseDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.MergePersonLegacy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiMergePersonLegacyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **mergePersonDto** | [**MergePersonDto**](MergePersonDto.md) |  | 

### Return type

[**[]BulkIdResponseDto**](BulkIdResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RunQueueCommandLegacy

> QueueResponseLegacyDto RunQueueCommandLegacy(ctx, name).QueueCommandDto(queueCommandDto).Execute()

Run jobs



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {
	name := openapiclient.QueueName("thumbnailGeneration") // QueueName | 
	queueCommandDto := *openapiclient.NewQueueCommandDto(openapiclient.QueueCommand("start")) // QueueCommandDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.RunQueueCommandLegacy(context.Background(), name).QueueCommandDto(queueCommandDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.RunQueueCommandLegacy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RunQueueCommandLegacy`: QueueResponseLegacyDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.RunQueueCommandLegacy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**name** | [**QueueName**](.md) |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRunQueueCommandLegacyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **queueCommandDto** | [**QueueCommandDto**](QueueCommandDto.md) |  | 

### Return type

[**QueueResponseLegacyDto**](QueueResponseLegacyDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchLargeAssets

> []AssetResponseDto SearchLargeAssets(ctx).AlbumIds(albumIds).City(city).Country(country).CreatedAfter(createdAfter).CreatedBefore(createdBefore).IsEncoded(isEncoded).IsFavorite(isFavorite).IsMotion(isMotion).IsNotInAlbum(isNotInAlbum).IsOffline(isOffline).LensModel(lensModel).LibraryId(libraryId).Make(make).MinFileSize(minFileSize).Model(model).Ocr(ocr).PersonIds(personIds).Rating(rating).Size(size).State(state).TagIds(tagIds).TakenAfter(takenAfter).TakenBefore(takenBefore).TrashedAfter(trashedAfter).TrashedBefore(trashedBefore).Type_(type_).UpdatedAfter(updatedAfter).UpdatedBefore(updatedBefore).Visibility(visibility).WithDeleted(withDeleted).WithExif(withExif).Execute()

Search large assets



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {
	albumIds := []string{"Inner_example"} // []string | Filter by album IDs (optional)
	city := "city_example" // string | Filter by city name (optional)
	country := "country_example" // string | Filter by country name (optional)
	createdAfter := time.Now() // time.Time | Filter by creation date (after) (optional)
	createdBefore := time.Now() // time.Time | Filter by creation date (before) (optional)
	isEncoded := true // bool | Filter by encoded status (optional)
	isFavorite := true // bool | Filter by favorite status (optional)
	isMotion := true // bool | Filter by motion photo status (optional)
	isNotInAlbum := true // bool | Filter assets not in any album (optional)
	isOffline := true // bool | Filter by offline status (optional)
	lensModel := "lensModel_example" // string | Filter by lens model (optional)
	libraryId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Library ID to filter by (optional)
	make := "make_example" // string | Filter by camera make (optional)
	minFileSize := int64(789) // int64 | Minimum file size in bytes (optional)
	model := "model_example" // string | Filter by camera model (optional)
	ocr := "ocr_example" // string | Filter by OCR text content (optional)
	personIds := []string{"Inner_example"} // []string | Filter by person IDs (optional)
	rating := int32(56) // int32 | Filter by rating [1-5], or null for unrated (optional)
	size := int32(56) // int32 | Number of results to return (optional) (default to 250)
	state := "state_example" // string | Filter by state/province name (optional)
	tagIds := []string{"Inner_example"} // []string | Filter by tag IDs (optional)
	takenAfter := time.Now() // time.Time | Filter by taken date (after) (optional)
	takenBefore := time.Now() // time.Time | Filter by taken date (before) (optional)
	trashedAfter := time.Now() // time.Time | Filter by trash date (after) (optional)
	trashedBefore := time.Now() // time.Time | Filter by trash date (before) (optional)
	type_ := openapiclient.AssetTypeEnum("IMAGE") // AssetTypeEnum |  (optional)
	updatedAfter := time.Now() // time.Time | Filter by update date (after) (optional)
	updatedBefore := time.Now() // time.Time | Filter by update date (before) (optional)
	visibility := openapiclient.AssetVisibility("archive") // AssetVisibility |  (optional)
	withDeleted := true // bool | Include deleted assets (optional)
	withExif := true // bool | Include EXIF data in response (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.SearchLargeAssets(context.Background()).AlbumIds(albumIds).City(city).Country(country).CreatedAfter(createdAfter).CreatedBefore(createdBefore).IsEncoded(isEncoded).IsFavorite(isFavorite).IsMotion(isMotion).IsNotInAlbum(isNotInAlbum).IsOffline(isOffline).LensModel(lensModel).LibraryId(libraryId).Make(make).MinFileSize(minFileSize).Model(model).Ocr(ocr).PersonIds(personIds).Rating(rating).Size(size).State(state).TagIds(tagIds).TakenAfter(takenAfter).TakenBefore(takenBefore).TrashedAfter(trashedAfter).TrashedBefore(trashedBefore).Type_(type_).UpdatedAfter(updatedAfter).UpdatedBefore(updatedBefore).Visibility(visibility).WithDeleted(withDeleted).WithExif(withExif).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.SearchLargeAssets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchLargeAssets`: []AssetResponseDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.SearchLargeAssets`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchLargeAssetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **albumIds** | **[]string** | Filter by album IDs | 
 **city** | **string** | Filter by city name | 
 **country** | **string** | Filter by country name | 
 **createdAfter** | **time.Time** | Filter by creation date (after) | 
 **createdBefore** | **time.Time** | Filter by creation date (before) | 
 **isEncoded** | **bool** | Filter by encoded status | 
 **isFavorite** | **bool** | Filter by favorite status | 
 **isMotion** | **bool** | Filter by motion photo status | 
 **isNotInAlbum** | **bool** | Filter assets not in any album | 
 **isOffline** | **bool** | Filter by offline status | 
 **lensModel** | **string** | Filter by lens model | 
 **libraryId** | **string** | Library ID to filter by | 
 **make** | **string** | Filter by camera make | 
 **minFileSize** | **int64** | Minimum file size in bytes | 
 **model** | **string** | Filter by camera model | 
 **ocr** | **string** | Filter by OCR text content | 
 **personIds** | **[]string** | Filter by person IDs | 
 **rating** | **int32** | Filter by rating [1-5], or null for unrated | 
 **size** | **int32** | Number of results to return | [default to 250]
 **state** | **string** | Filter by state/province name | 
 **tagIds** | **[]string** | Filter by tag IDs | 
 **takenAfter** | **time.Time** | Filter by taken date (after) | 
 **takenBefore** | **time.Time** | Filter by taken date (before) | 
 **trashedAfter** | **time.Time** | Filter by trash date (after) | 
 **trashedBefore** | **time.Time** | Filter by trash date (before) | 
 **type_** | [**AssetTypeEnum**](AssetTypeEnum.md) |  | 
 **updatedAfter** | **time.Time** | Filter by update date (after) | 
 **updatedBefore** | **time.Time** | Filter by update date (before) | 
 **visibility** | [**AssetVisibility**](AssetVisibility.md) |  | 
 **withDeleted** | **bool** | Include deleted assets | 
 **withExif** | **bool** | Include EXIF data in response | 

### Return type

[**[]AssetResponseDto**](AssetResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateConfig

> AdminConfigDto UpdateConfig(ctx).AdminConfigDto(adminConfigDto).Execute()

Update system configuration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "harrisonhjones.com/immich-go-sdk/v4/sdk"
)

func main() {
	adminConfigDto := *openapiclient.NewAdminConfigDto(*openapiclient.NewAdminConfigBackupsDto(*openapiclient.NewAdminConfigDatabaseBackupDto("CronExpression_example", false, int64(123))), *openapiclient.NewAdminConfigFFmpegDto(openapiclient.TranscodeHWAccel("nvenc"), false, []openapiclient.AudioCodec{openapiclient.AudioCodec("mp3")}, []openapiclient.VideoContainer{openapiclient.VideoContainer("mov")}, []openapiclient.VideoCodec{openapiclient.VideoCodec("h264")}, int32(123), openapiclient.CQMode("auto"), int32(123), int64(123), "MaxBitrate_example", "PreferredHwDevice_example", "Preset_example", *openapiclient.NewAdminConfigFFmpegRealtimeDto(false, []openapiclient.HlsVideoResolution{openapiclient.HlsVideoResolution(480)}, []openapiclient.VideoCodec{openapiclient.VideoCodec("h264")}), int32(123), openapiclient.AudioCodec("mp3"), "TargetResolution_example", openapiclient.VideoCodec("h264"), false, int64(123), openapiclient.ToneMapping("hable"), openapiclient.TranscodePolicy("all"), false), *openapiclient.NewAdminConfigImageDto(openapiclient.Colorspace("srgb"), false, *openapiclient.NewAdminConfigGeneratedFullsizeImageDto(openapiclient.ImageEffort("low"), false, openapiclient.ImageFormat("jpeg"), int32(123)), *openapiclient.NewAdminConfigGeneratedImageDto(openapiclient.ImageEffort("low"), openapiclient.ImageFormat("jpeg"), int32(123), int64(123)), *openapiclient.NewAdminConfigGeneratedImageDto(openapiclient.ImageEffort("low"), openapiclient.ImageFormat("jpeg"), int32(123), int64(123))), *openapiclient.NewAdminConfigIntegrityChecksDto(*openapiclient.NewAdminConfigIntegrityChecksumJobDto("CronExpression_example", false, float64(123), int64(123)), *openapiclient.NewAdminConfigIntegrityJobDto("CronExpression_example", false), *openapiclient.NewAdminConfigIntegrityJobDto("CronExpression_example", false)), *openapiclient.NewAdminConfigJobDto(*openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123)), *openapiclient.NewAdminConfigJobSettingsDto(int64(123))), *openapiclient.NewAdminConfigLibraryDto(*openapiclient.NewAdminConfigLibraryScanDto("CronExpression_example", false), *openapiclient.NewAdminConfigLibraryWatchDto(false)), *openapiclient.NewAdminConfigLoggingDto(false, openapiclient.LogLevel("verbose")), *openapiclient.NewAdminConfigMachineLearningDto(*openapiclient.NewAdminConfigMachineLearningAvailabilityChecksDto(false, int64(123), int64(123)), *openapiclient.NewAdminConfigClipDto(false, "ModelName_example"), *openapiclient.NewAdminConfigDuplicateDetectionDto(false, float64(123)), false, *openapiclient.NewAdminConfigFacialRecognitionDto(false, float64(123), int64(123), float64(123), "ModelName_example"), *openapiclient.NewAdminConfigOcrDto(false, int64(123), float64(123), float64(123), "ModelName_example"), []string{"Urls_example"}), *openapiclient.NewAdminConfigMapDto("DarkStyle_example", false, "LightStyle_example"), *openapiclient.NewAdminConfigMetadataDto(*openapiclient.NewAdminConfigFacesDto(false)), *openapiclient.NewAdminConfigNewVersionCheckDto(openapiclient.ReleaseChannel("stable"), false), *openapiclient.NewAdminConfigNightlyTasksDto(false, false, false, false, false, "StartTime_example", false), *openapiclient.NewAdminConfigNotificationsDto(*openapiclient.NewAdminConfigAppriseDto("ConfigId_example", false, "Password_example", int32(123), "Url_example", "Username_example"), *openapiclient.NewAdminConfigSmtpDto(false, "From_example", "ReplyTo_example", *openapiclient.NewAdminConfigSmtpTransportDto("Host_example", false, "Password_example", int32(123), false, "Username_example"))), *openapiclient.NewAdminConfigOAuthDto(false, false, false, "ButtonText_example", "ClientId_example", "ClientSecret_example", NullableInt64(123), false, "EndSessionEndpoint_example", "IssuerUrl_example", false, "MobileRedirectUri_example", "ProfileSigningAlgorithm_example", "Prompt_example", "RoleClaim_example", "Scope_example", "SigningAlgorithm_example", "StorageLabelClaim_example", "StorageQuotaClaim_example", int64(123), openapiclient.OAuthTokenEndpointAuthMethod("client_secret_post")), *openapiclient.NewAdminConfigPasskeyDto([]string{"AdditionalDomains_example"}, "Domain_example", false), *openapiclient.NewAdminConfigPasswordLoginDto(false), *openapiclient.NewAdminConfigReverseGeocodingDto(false), *openapiclient.NewAdminConfigServerDto("ExternalDomain_example", "LoginPageMessage_example", false), *openapiclient.NewAdminConfigStorageTemplateDto(false, false, "Template_example"), *openapiclient.NewAdminConfigTemplatesDto(*openapiclient.NewAdminConfigTemplateEmailsDto("AlbumInviteTemplate_example", "AlbumUpdateTemplate_example", "WelcomeTemplate_example")), *openapiclient.NewAdminConfigThemeDto("CustomCss_example"), *openapiclient.NewAdminConfigTrashDto(int64(123), false), *openapiclient.NewAdminConfigUploadDto(int64(123), NullableInt64(123), NullableInt64(123), NullableInt64(123), int64(123)), *openapiclient.NewAdminConfigUserDto(int64(123))) // AdminConfigDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DeprecatedAPI.UpdateConfig(context.Background()).AdminConfigDto(adminConfigDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DeprecatedAPI.UpdateConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateConfig`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `DeprecatedAPI.UpdateConfig`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **adminConfigDto** | [**AdminConfigDto**](AdminConfigDto.md) |  | 

### Return type

[**AdminConfigDto**](AdminConfigDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

