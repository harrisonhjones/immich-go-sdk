# \UploadAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CancelUpload**](UploadAPI.md#CancelUpload) | **Delete** /uploads/{id} | Cancel an upload
[**GetUploadOptions**](UploadAPI.md#GetUploadOptions) | **Options** /uploads | Get upload options
[**GetUploadStatus**](UploadAPI.md#GetUploadStatus) | **Get** /uploads/{id} | Get upload status
[**ResumeUpload**](UploadAPI.md#ResumeUpload) | **Patch** /uploads/{id} | Resume an upload
[**StartUpload**](UploadAPI.md#StartUpload) | **Post** /uploads | Start an upload
[**UploadSidecar**](UploadAPI.md#UploadSidecar) | **Put** /uploads/{id}/sidecar | Upload a sidecar



## CancelUpload

> CancelUpload(ctx, id).Key(key).Slug(slug).Execute()

Cancel an upload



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
	key := "key_example" // string |  (optional)
	slug := "slug_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UploadAPI.CancelUpload(context.Background(), id).Key(key).Slug(slug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadAPI.CancelUpload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCancelUploadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **key** | **string** |  | 
 **slug** | **string** |  | 

### Return type

 (empty response body)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUploadOptions

> GetUploadOptions(ctx).Execute()

Get upload options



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
	r, err := apiClient.UploadAPI.GetUploadOptions(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadAPI.GetUploadOptions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetUploadOptionsRequest struct via the builder pattern


### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUploadStatus

> GetUploadStatus(ctx, id).Key(key).Slug(slug).Execute()

Get upload status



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
	key := "key_example" // string |  (optional)
	slug := "slug_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UploadAPI.GetUploadStatus(context.Background(), id).Key(key).Slug(slug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadAPI.GetUploadStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUploadStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **key** | **string** |  | 
 **slug** | **string** |  | 

### Return type

 (empty response body)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResumeUpload

> AssetMediaResponseDto ResumeUpload(ctx, id).UploadComplete(uploadComplete).UploadOffset(uploadOffset).Key(key).Slug(slug).UploadLength(uploadLength).Body(body).Execute()

Resume an upload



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
	uploadComplete := "uploadComplete_example" // string | Structured boolean indicating whether this request completes the file.
	uploadOffset := int32(56) // int32 | Non-negative byte offset indicating the starting position of the data in the request body within the entire file.
	key := "key_example" // string |  (optional)
	slug := "slug_example" // string |  (optional)
	uploadLength := int32(56) // int32 |  (optional)
	body := os.NewFile(1234, "some_file") // *os.File |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadAPI.ResumeUpload(context.Background(), id).UploadComplete(uploadComplete).UploadOffset(uploadOffset).Key(key).Slug(slug).UploadLength(uploadLength).Body(body).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadAPI.ResumeUpload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ResumeUpload`: AssetMediaResponseDto
	fmt.Fprintf(os.Stdout, "Response from `UploadAPI.ResumeUpload`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiResumeUploadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **uploadComplete** | **string** | Structured boolean indicating whether this request completes the file. | 
 **uploadOffset** | **int32** | Non-negative byte offset indicating the starting position of the data in the request body within the entire file. | 
 **key** | **string** |  | 
 **slug** | **string** |  | 
 **uploadLength** | **int32** |  | 
 **body** | ***os.File** |  | 

### Return type

[**AssetMediaResponseDto**](AssetMediaResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/partial-upload
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StartUpload

> AssetMediaResponseDto StartUpload(ctx).ReprDigest(reprDigest).XImmichAssetData(xImmichAssetData).Key(key).Slug(slug).UploadComplete(uploadComplete).UploadDraftInteropVersion(uploadDraftInteropVersion).UploadLength(uploadLength).Body(body).Execute()

Start an upload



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
	reprDigest := "reprDigest_example" // string | RFC 9651 structured dictionary containing an `sha` (bytesequence) checksum used to detect duplicate files and validate data integrity.
	xImmichAssetData := "original-file-name=\"photo.jpg\", file-created-at=\"2024-01-01T00:00:00Z\", file-modified-at=\"2024-01-01T00:00:00Z\"" // string | RFC 9651 structured dictionary with the keys of UploadAssetData
	key := "key_example" // string |  (optional)
	slug := "slug_example" // string |  (optional)
	uploadComplete := "uploadComplete_example" // string | Structured boolean indicating whether this request completes the file. (optional)
	uploadDraftInteropVersion := int32(56) // int32 | Indicates the draft version of the RUFH protocol implemented by the client. Clients of the final RFC omit it. (optional)
	uploadLength := int32(56) // int32 |  (optional)
	body := os.NewFile(1234, "some_file") // *os.File |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadAPI.StartUpload(context.Background()).ReprDigest(reprDigest).XImmichAssetData(xImmichAssetData).Key(key).Slug(slug).UploadComplete(uploadComplete).UploadDraftInteropVersion(uploadDraftInteropVersion).UploadLength(uploadLength).Body(body).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadAPI.StartUpload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StartUpload`: AssetMediaResponseDto
	fmt.Fprintf(os.Stdout, "Response from `UploadAPI.StartUpload`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStartUploadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **reprDigest** | **string** | RFC 9651 structured dictionary containing an &#x60;sha&#x60; (bytesequence) checksum used to detect duplicate files and validate data integrity. | 
 **xImmichAssetData** | **string** | RFC 9651 structured dictionary with the keys of UploadAssetData | 
 **key** | **string** |  | 
 **slug** | **string** |  | 
 **uploadComplete** | **string** | Structured boolean indicating whether this request completes the file. | 
 **uploadDraftInteropVersion** | **int32** | Indicates the draft version of the RUFH protocol implemented by the client. Clients of the final RFC omit it. | 
 **uploadLength** | **int32** |  | 
 **body** | ***os.File** |  | 

### Return type

[**AssetMediaResponseDto**](AssetMediaResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/octet-stream
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UploadSidecar

> UploadSidecar(ctx, id).Body(body).Key(key).Slug(slug).Execute()

Upload a sidecar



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
	body := os.NewFile(1234, "some_file") // *os.File | 
	key := "key_example" // string |  (optional)
	slug := "slug_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UploadAPI.UploadSidecar(context.Background(), id).Body(body).Key(key).Slug(slug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadAPI.UploadSidecar``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUploadSidecarRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | ***os.File** |  | 
 **key** | **string** |  | 
 **slug** | **string** |  | 

### Return type

 (empty response body)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/xml
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

