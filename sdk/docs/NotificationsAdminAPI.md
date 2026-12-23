# \NotificationsAdminAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateNotification**](NotificationsAdminAPI.md#CreateNotification) | **Post** /admin/notifications | Create a notification
[**GetNotificationTemplateAdmin**](NotificationsAdminAPI.md#GetNotificationTemplateAdmin) | **Post** /admin/notifications/templates/{name} | Render email template
[**PreviewNotificationTemplateAdmin**](NotificationsAdminAPI.md#PreviewNotificationTemplateAdmin) | **Post** /admin/notifications/templates/{name}/preview | Preview email template
[**SendTestAppriseAdmin**](NotificationsAdminAPI.md#SendTestAppriseAdmin) | **Post** /admin/notifications/test-apprise | Test Apprise connection
[**SendTestEmailAdmin**](NotificationsAdminAPI.md#SendTestEmailAdmin) | **Post** /admin/notifications/test-email | Send test email



## CreateNotification

> NotificationDto CreateNotification(ctx).NotificationCreateDto(notificationCreateDto).Execute()

Create a notification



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
	notificationCreateDto := *openapiclient.NewNotificationCreateDto("Title_example", "UserId_example") // NotificationCreateDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAdminAPI.CreateNotification(context.Background()).NotificationCreateDto(notificationCreateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAdminAPI.CreateNotification``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateNotification`: NotificationDto
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAdminAPI.CreateNotification`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateNotificationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **notificationCreateDto** | [**NotificationCreateDto**](NotificationCreateDto.md) |  | 

### Return type

[**NotificationDto**](NotificationDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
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
	resp, r, err := apiClient.NotificationsAdminAPI.GetNotificationTemplateAdmin(context.Background(), name).TemplateDto(templateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAdminAPI.GetNotificationTemplateAdmin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNotificationTemplateAdmin`: TemplateResponseDto
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAdminAPI.GetNotificationTemplateAdmin`: %v\n", resp)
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


## PreviewNotificationTemplateAdmin

> string PreviewNotificationTemplateAdmin(ctx, name).TemplateDto(templateDto).Execute()

Preview email template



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
	name := openapiclient.EmailTemplate("test") // EmailTemplate | 
	templateDto := *openapiclient.NewTemplateDto("Template_example") // TemplateDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAdminAPI.PreviewNotificationTemplateAdmin(context.Background(), name).TemplateDto(templateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAdminAPI.PreviewNotificationTemplateAdmin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewNotificationTemplateAdmin`: string
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAdminAPI.PreviewNotificationTemplateAdmin`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**name** | [**EmailTemplate**](.md) |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPreviewNotificationTemplateAdminRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **templateDto** | [**TemplateDto**](TemplateDto.md) |  | 

### Return type

**string**

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: text/html

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SendTestAppriseAdmin

> SendTestAppriseAdmin(ctx).AdminConfigAppriseDto(adminConfigAppriseDto).Execute()

Test Apprise connection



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
	adminConfigAppriseDto := *openapiclient.NewAdminConfigAppriseDto("ConfigId_example", false, "Password_example", int32(123), "Url_example", "Username_example") // AdminConfigAppriseDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAdminAPI.SendTestAppriseAdmin(context.Background()).AdminConfigAppriseDto(adminConfigAppriseDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAdminAPI.SendTestAppriseAdmin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSendTestAppriseAdminRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **adminConfigAppriseDto** | [**AdminConfigAppriseDto**](AdminConfigAppriseDto.md) |  | 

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


## SendTestEmailAdmin

> TestEmailResponseDto SendTestEmailAdmin(ctx).AdminConfigSmtpDto(adminConfigSmtpDto).Execute()

Send test email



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
	adminConfigSmtpDto := *openapiclient.NewAdminConfigSmtpDto(false, "From_example", "ReplyTo_example", *openapiclient.NewAdminConfigSmtpTransportDto("Host_example", false, "Password_example", int32(123), false, "Username_example")) // AdminConfigSmtpDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAdminAPI.SendTestEmailAdmin(context.Background()).AdminConfigSmtpDto(adminConfigSmtpDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAdminAPI.SendTestEmailAdmin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SendTestEmailAdmin`: TestEmailResponseDto
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAdminAPI.SendTestEmailAdmin`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSendTestEmailAdminRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **adminConfigSmtpDto** | [**AdminConfigSmtpDto**](AdminConfigSmtpDto.md) |  | 

### Return type

[**TestEmailResponseDto**](TestEmailResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

