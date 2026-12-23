# \ConfigAdminAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAdminConfig**](ConfigAdminAPI.md#GetAdminConfig) | **Get** /admin/config | Get the admin configuration
[**GetAdminConfigDefaults**](ConfigAdminAPI.md#GetAdminConfigDefaults) | **Get** /admin/config/defaults | Get the system configuration defaults
[**GetAdminConfigFields**](ConfigAdminAPI.md#GetAdminConfigFields) | **Get** /admin/config/fields | Get the admin configuration fields
[**GetAdminStorageTemplateOptions**](ConfigAdminAPI.md#GetAdminStorageTemplateOptions) | **Get** /admin/config/storage-template | Get storage template options
[**PreviewStorageTemplate**](ConfigAdminAPI.md#PreviewStorageTemplate) | **Post** /admin/config/storage-template/preview | Preview a storage template
[**UpdateAdminConfig**](ConfigAdminAPI.md#UpdateAdminConfig) | **Put** /admin/config | Update the system configuration



## GetAdminConfig

> AdminConfigDto GetAdminConfig(ctx).Execute()

Get the admin configuration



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
	resp, r, err := apiClient.ConfigAdminAPI.GetAdminConfig(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConfigAdminAPI.GetAdminConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAdminConfig`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `ConfigAdminAPI.GetAdminConfig`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAdminConfigRequest struct via the builder pattern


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


## GetAdminConfigDefaults

> AdminConfigDto GetAdminConfigDefaults(ctx).Execute()

Get the system configuration defaults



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
	resp, r, err := apiClient.ConfigAdminAPI.GetAdminConfigDefaults(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConfigAdminAPI.GetAdminConfigDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAdminConfigDefaults`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `ConfigAdminAPI.GetAdminConfigDefaults`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAdminConfigDefaultsRequest struct via the builder pattern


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


## GetAdminConfigFields

> []AdminConfigFieldDto GetAdminConfigFields(ctx).Execute()

Get the admin configuration fields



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
	resp, r, err := apiClient.ConfigAdminAPI.GetAdminConfigFields(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConfigAdminAPI.GetAdminConfigFields``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAdminConfigFields`: []AdminConfigFieldDto
	fmt.Fprintf(os.Stdout, "Response from `ConfigAdminAPI.GetAdminConfigFields`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAdminConfigFieldsRequest struct via the builder pattern


### Return type

[**[]AdminConfigFieldDto**](AdminConfigFieldDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAdminStorageTemplateOptions

> StorageTemplateOptionsResponseDto GetAdminStorageTemplateOptions(ctx).Execute()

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
	resp, r, err := apiClient.ConfigAdminAPI.GetAdminStorageTemplateOptions(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConfigAdminAPI.GetAdminStorageTemplateOptions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAdminStorageTemplateOptions`: StorageTemplateOptionsResponseDto
	fmt.Fprintf(os.Stdout, "Response from `ConfigAdminAPI.GetAdminStorageTemplateOptions`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAdminStorageTemplateOptionsRequest struct via the builder pattern


### Return type

[**StorageTemplateOptionsResponseDto**](StorageTemplateOptionsResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreviewStorageTemplate

> StorageTemplatePreviewResponseDto PreviewStorageTemplate(ctx).StorageTemplatePreviewDto(storageTemplatePreviewDto).Execute()

Preview a storage template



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
	storageTemplatePreviewDto := *openapiclient.NewStorageTemplatePreviewDto("Template_example") // StorageTemplatePreviewDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConfigAdminAPI.PreviewStorageTemplate(context.Background()).StorageTemplatePreviewDto(storageTemplatePreviewDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConfigAdminAPI.PreviewStorageTemplate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewStorageTemplate`: StorageTemplatePreviewResponseDto
	fmt.Fprintf(os.Stdout, "Response from `ConfigAdminAPI.PreviewStorageTemplate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPreviewStorageTemplateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storageTemplatePreviewDto** | [**StorageTemplatePreviewDto**](StorageTemplatePreviewDto.md) |  | 

### Return type

[**StorageTemplatePreviewResponseDto**](StorageTemplatePreviewResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAdminConfig

> AdminConfigDto UpdateAdminConfig(ctx).AdminConfigDto(adminConfigDto).Execute()

Update the system configuration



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
	resp, r, err := apiClient.ConfigAdminAPI.UpdateAdminConfig(context.Background()).AdminConfigDto(adminConfigDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConfigAdminAPI.UpdateAdminConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAdminConfig`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `ConfigAdminAPI.UpdateAdminConfig`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAdminConfigRequest struct via the builder pattern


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

