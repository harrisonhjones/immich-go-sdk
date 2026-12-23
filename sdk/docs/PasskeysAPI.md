# \PasskeysAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeletePasskey**](PasskeysAPI.md#DeletePasskey) | **Delete** /passkeys/{id} | Delete a passkey
[**FinishAuthentication**](PasskeysAPI.md#FinishAuthentication) | **Post** /passkeys/authentication/finish | Finish passkey authentication
[**FinishRegistration**](PasskeysAPI.md#FinishRegistration) | **Post** /passkeys/registration/finish | Finish passkey registration
[**GetPasskey**](PasskeysAPI.md#GetPasskey) | **Get** /passkeys/{id} | Retrieve a passkey
[**SearchPasskeys**](PasskeysAPI.md#SearchPasskeys) | **Get** /passkeys | Search passkeys
[**StartAuthentication**](PasskeysAPI.md#StartAuthentication) | **Post** /passkeys/authentication/start | Start passkey authentication
[**StartRegistration**](PasskeysAPI.md#StartRegistration) | **Post** /passkeys/registration/start | Start passkey registration
[**UpdatePasskey**](PasskeysAPI.md#UpdatePasskey) | **Patch** /passkeys/{id} | Update a passkey



## DeletePasskey

> DeletePasskey(ctx, id).Execute()

Delete a passkey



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
	r, err := apiClient.PasskeysAPI.DeletePasskey(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PasskeysAPI.DeletePasskey``: %v\n", err)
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

Other parameters are passed through a pointer to a apiDeletePasskeyRequest struct via the builder pattern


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


## FinishAuthentication

> LoginResponseDto FinishAuthentication(ctx).PasskeyAuthenticationFinishDto(passkeyAuthenticationFinishDto).Execute()

Finish passkey authentication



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
	passkeyAuthenticationFinishDto := *openapiclient.NewPasskeyAuthenticationFinishDto(*openapiclient.NewPasskeyAuthenticationFinishDtoResponse("Id_example", *openapiclient.NewPasskeyAuthenticationFinishDtoResponseResponse())) // PasskeyAuthenticationFinishDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PasskeysAPI.FinishAuthentication(context.Background()).PasskeyAuthenticationFinishDto(passkeyAuthenticationFinishDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PasskeysAPI.FinishAuthentication``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `FinishAuthentication`: LoginResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PasskeysAPI.FinishAuthentication`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiFinishAuthenticationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **passkeyAuthenticationFinishDto** | [**PasskeyAuthenticationFinishDto**](PasskeyAuthenticationFinishDto.md) |  | 

### Return type

[**LoginResponseDto**](LoginResponseDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## FinishRegistration

> PasskeyResponseDto FinishRegistration(ctx).PasskeyRegistrationFinishDto(passkeyRegistrationFinishDto).Execute()

Finish passkey registration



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
	passkeyRegistrationFinishDto := *openapiclient.NewPasskeyRegistrationFinishDto(interface{}(123)) // PasskeyRegistrationFinishDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PasskeysAPI.FinishRegistration(context.Background()).PasskeyRegistrationFinishDto(passkeyRegistrationFinishDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PasskeysAPI.FinishRegistration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `FinishRegistration`: PasskeyResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PasskeysAPI.FinishRegistration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiFinishRegistrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **passkeyRegistrationFinishDto** | [**PasskeyRegistrationFinishDto**](PasskeyRegistrationFinishDto.md) |  | 

### Return type

[**PasskeyResponseDto**](PasskeyResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPasskey

> PasskeyResponseDto GetPasskey(ctx, id).Execute()

Retrieve a passkey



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
	resp, r, err := apiClient.PasskeysAPI.GetPasskey(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PasskeysAPI.GetPasskey``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPasskey`: PasskeyResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PasskeysAPI.GetPasskey`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPasskeyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PasskeyResponseDto**](PasskeyResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchPasskeys

> []PasskeyResponseDto SearchPasskeys(ctx).Id(id).Execute()

Search passkeys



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
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Filter by passkey ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PasskeysAPI.SearchPasskeys(context.Background()).Id(id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PasskeysAPI.SearchPasskeys``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchPasskeys`: []PasskeyResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PasskeysAPI.SearchPasskeys`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchPasskeysRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Filter by passkey ID | 

### Return type

[**[]PasskeyResponseDto**](PasskeyResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StartAuthentication

> map[string]*interface{} StartAuthentication(ctx).Execute()

Start passkey authentication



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
	resp, r, err := apiClient.PasskeysAPI.StartAuthentication(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PasskeysAPI.StartAuthentication``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StartAuthentication`: map[string]*interface{}
	fmt.Fprintf(os.Stdout, "Response from `PasskeysAPI.StartAuthentication`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiStartAuthenticationRequest struct via the builder pattern


### Return type

**map[string]*interface{}**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StartRegistration

> map[string]*interface{} StartRegistration(ctx).Execute()

Start passkey registration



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
	resp, r, err := apiClient.PasskeysAPI.StartRegistration(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PasskeysAPI.StartRegistration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StartRegistration`: map[string]*interface{}
	fmt.Fprintf(os.Stdout, "Response from `PasskeysAPI.StartRegistration`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiStartRegistrationRequest struct via the builder pattern


### Return type

**map[string]*interface{}**

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePasskey

> PasskeyResponseDto UpdatePasskey(ctx, id).PasskeyUpdateDto(passkeyUpdateDto).Execute()

Update a passkey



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
	passkeyUpdateDto := *openapiclient.NewPasskeyUpdateDto("Name_example") // PasskeyUpdateDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PasskeysAPI.UpdatePasskey(context.Background(), id).PasskeyUpdateDto(passkeyUpdateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PasskeysAPI.UpdatePasskey``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePasskey`: PasskeyResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PasskeysAPI.UpdatePasskey`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePasskeyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **passkeyUpdateDto** | [**PasskeyUpdateDto**](PasskeyUpdateDto.md) |  | 

### Return type

[**PasskeyResponseDto**](PasskeyResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

