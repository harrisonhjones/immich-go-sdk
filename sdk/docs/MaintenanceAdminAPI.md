# \MaintenanceAdminAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteIntegrityReport**](MaintenanceAdminAPI.md#DeleteIntegrityReport) | **Delete** /admin/integrity/report/{id} | Delete integrity report item
[**DetectPriorInstall**](MaintenanceAdminAPI.md#DetectPriorInstall) | **Get** /admin/maintenance/detect-install | Detect existing install
[**GetIntegrityReport**](MaintenanceAdminAPI.md#GetIntegrityReport) | **Get** /admin/integrity/report | Get integrity report by type
[**GetIntegrityReportCsv**](MaintenanceAdminAPI.md#GetIntegrityReportCsv) | **Get** /admin/integrity/report/{type}/csv | Export integrity report by type as CSV
[**GetIntegrityReportFile**](MaintenanceAdminAPI.md#GetIntegrityReportFile) | **Get** /admin/integrity/report/{id}/file | Download flagged file
[**GetIntegrityReportSummary**](MaintenanceAdminAPI.md#GetIntegrityReportSummary) | **Get** /admin/integrity/summary | Get integrity report summary
[**GetMaintenanceStatus**](MaintenanceAdminAPI.md#GetMaintenanceStatus) | **Get** /admin/maintenance/status | Get maintenance mode status
[**MaintenanceLogin**](MaintenanceAdminAPI.md#MaintenanceLogin) | **Post** /admin/maintenance/login | Log into maintenance mode
[**SetMaintenanceMode**](MaintenanceAdminAPI.md#SetMaintenanceMode) | **Post** /admin/maintenance | Set maintenance mode



## DeleteIntegrityReport

> DeleteIntegrityReport(ctx, id).Execute()

Delete integrity report item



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.MaintenanceAdminAPI.DeleteIntegrityReport(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.DeleteIntegrityReport``: %v\n", err)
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

Other parameters are passed through a pointer to a apiDeleteIntegrityReportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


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


## DetectPriorInstall

> MaintenanceDetectInstallResponseDto DetectPriorInstall(ctx).Execute()

Detect existing install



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
	resp, r, err := apiClient.MaintenanceAdminAPI.DetectPriorInstall(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.DetectPriorInstall``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DetectPriorInstall`: MaintenanceDetectInstallResponseDto
	fmt.Fprintf(os.Stdout, "Response from `MaintenanceAdminAPI.DetectPriorInstall`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiDetectPriorInstallRequest struct via the builder pattern


### Return type

[**MaintenanceDetectInstallResponseDto**](MaintenanceDetectInstallResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIntegrityReport

> IntegrityReportResponseDto GetIntegrityReport(ctx).Type_(type_).Cursor(cursor).Limit(limit).Execute()

Get integrity report by type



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
	type_ := openapiclient.IntegrityReport("untracked_file") // IntegrityReport | 
	cursor := "cursor_example" // string | Cursor for pagination (optional)
	limit := int64(789) // int64 | Number of items per page (optional) (default to 500)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MaintenanceAdminAPI.GetIntegrityReport(context.Background()).Type_(type_).Cursor(cursor).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.GetIntegrityReport``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetIntegrityReport`: IntegrityReportResponseDto
	fmt.Fprintf(os.Stdout, "Response from `MaintenanceAdminAPI.GetIntegrityReport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetIntegrityReportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type_** | [**IntegrityReport**](IntegrityReport.md) |  | 
 **cursor** | **string** | Cursor for pagination | 
 **limit** | **int64** | Number of items per page | [default to 500]

### Return type

[**IntegrityReportResponseDto**](IntegrityReportResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIntegrityReportCsv

> *os.File GetIntegrityReportCsv(ctx, type_).Execute()

Export integrity report by type as CSV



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
	type_ := openapiclient.IntegrityReport("untracked_file") // IntegrityReport | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MaintenanceAdminAPI.GetIntegrityReportCsv(context.Background(), type_).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.GetIntegrityReportCsv``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetIntegrityReportCsv`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `MaintenanceAdminAPI.GetIntegrityReportCsv`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**type_** | [**IntegrityReport**](.md) |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetIntegrityReportCsvRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[***os.File**](*os.File.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIntegrityReportFile

> *os.File GetIntegrityReportFile(ctx, id).Execute()

Download flagged file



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MaintenanceAdminAPI.GetIntegrityReportFile(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.GetIntegrityReportFile``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetIntegrityReportFile`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `MaintenanceAdminAPI.GetIntegrityReportFile`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetIntegrityReportFileRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[***os.File**](*os.File.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIntegrityReportSummary

> IntegrityReportSummaryResponseDto GetIntegrityReportSummary(ctx).Execute()

Get integrity report summary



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
	resp, r, err := apiClient.MaintenanceAdminAPI.GetIntegrityReportSummary(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.GetIntegrityReportSummary``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetIntegrityReportSummary`: IntegrityReportSummaryResponseDto
	fmt.Fprintf(os.Stdout, "Response from `MaintenanceAdminAPI.GetIntegrityReportSummary`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetIntegrityReportSummaryRequest struct via the builder pattern


### Return type

[**IntegrityReportSummaryResponseDto**](IntegrityReportSummaryResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMaintenanceStatus

> MaintenanceStatusResponseDto GetMaintenanceStatus(ctx).Execute()

Get maintenance mode status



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
	resp, r, err := apiClient.MaintenanceAdminAPI.GetMaintenanceStatus(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.GetMaintenanceStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMaintenanceStatus`: MaintenanceStatusResponseDto
	fmt.Fprintf(os.Stdout, "Response from `MaintenanceAdminAPI.GetMaintenanceStatus`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetMaintenanceStatusRequest struct via the builder pattern


### Return type

[**MaintenanceStatusResponseDto**](MaintenanceStatusResponseDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## MaintenanceLogin

> MaintenanceAuthDto MaintenanceLogin(ctx).MaintenanceLoginDto(maintenanceLoginDto).Execute()

Log into maintenance mode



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
	maintenanceLoginDto := *openapiclient.NewMaintenanceLoginDto() // MaintenanceLoginDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MaintenanceAdminAPI.MaintenanceLogin(context.Background()).MaintenanceLoginDto(maintenanceLoginDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.MaintenanceLogin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `MaintenanceLogin`: MaintenanceAuthDto
	fmt.Fprintf(os.Stdout, "Response from `MaintenanceAdminAPI.MaintenanceLogin`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiMaintenanceLoginRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **maintenanceLoginDto** | [**MaintenanceLoginDto**](MaintenanceLoginDto.md) |  | 

### Return type

[**MaintenanceAuthDto**](MaintenanceAuthDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetMaintenanceMode

> SetMaintenanceMode(ctx).SetMaintenanceModeDto(setMaintenanceModeDto).Execute()

Set maintenance mode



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
	setMaintenanceModeDto := *openapiclient.NewSetMaintenanceModeDto(openapiclient.MaintenanceAction("start")) // SetMaintenanceModeDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.MaintenanceAdminAPI.SetMaintenanceMode(context.Background()).SetMaintenanceModeDto(setMaintenanceModeDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MaintenanceAdminAPI.SetMaintenanceMode``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSetMaintenanceModeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **setMaintenanceModeDto** | [**SetMaintenanceModeDto**](SetMaintenanceModeDto.md) |  | 

### Return type

 (empty response body)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

