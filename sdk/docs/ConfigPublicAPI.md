# \ConfigPublicAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetPublicConfig**](ConfigPublicAPI.md#GetPublicConfig) | **Get** /public/config | Get the public configuration
[**GetPublicConfigDefaults**](ConfigPublicAPI.md#GetPublicConfigDefaults) | **Get** /public/config/defaults | Get the public configuration defaults



## GetPublicConfig

> PublicConfigDto GetPublicConfig(ctx).Execute()

Get the public configuration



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
	resp, r, err := apiClient.ConfigPublicAPI.GetPublicConfig(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConfigPublicAPI.GetPublicConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublicConfig`: PublicConfigDto
	fmt.Fprintf(os.Stdout, "Response from `ConfigPublicAPI.GetPublicConfig`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetPublicConfigRequest struct via the builder pattern


### Return type

[**PublicConfigDto**](PublicConfigDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPublicConfigDefaults

> PublicConfigDto GetPublicConfigDefaults(ctx).Execute()

Get the public configuration defaults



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
	resp, r, err := apiClient.ConfigPublicAPI.GetPublicConfigDefaults(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConfigPublicAPI.GetPublicConfigDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublicConfigDefaults`: PublicConfigDto
	fmt.Fprintf(os.Stdout, "Response from `ConfigPublicAPI.GetPublicConfigDefaults`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetPublicConfigDefaultsRequest struct via the builder pattern


### Return type

[**PublicConfigDto**](PublicConfigDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

