# \SystemConfigAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetConfig**](SystemConfigAPI.md#GetConfig) | **Get** /system-config | Get system configuration
[**GetConfigDefaults**](SystemConfigAPI.md#GetConfigDefaults) | **Get** /system-config/defaults | Get system configuration defaults
[**GetStorageTemplateOptions**](SystemConfigAPI.md#GetStorageTemplateOptions) | **Get** /system-config/storage-template-options | Get storage template options
[**UpdateConfig**](SystemConfigAPI.md#UpdateConfig) | **Put** /system-config | Update system configuration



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
	resp, r, err := apiClient.SystemConfigAPI.GetConfig(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SystemConfigAPI.GetConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetConfig`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `SystemConfigAPI.GetConfig`: %v\n", resp)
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
	resp, r, err := apiClient.SystemConfigAPI.GetConfigDefaults(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SystemConfigAPI.GetConfigDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetConfigDefaults`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `SystemConfigAPI.GetConfigDefaults`: %v\n", resp)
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
	resp, r, err := apiClient.SystemConfigAPI.GetStorageTemplateOptions(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SystemConfigAPI.GetStorageTemplateOptions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetStorageTemplateOptions`: SystemConfigTemplateStorageOptionDto
	fmt.Fprintf(os.Stdout, "Response from `SystemConfigAPI.GetStorageTemplateOptions`: %v\n", resp)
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
	resp, r, err := apiClient.SystemConfigAPI.UpdateConfig(context.Background()).AdminConfigDto(adminConfigDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SystemConfigAPI.UpdateConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateConfig`: AdminConfigDto
	fmt.Fprintf(os.Stdout, "Response from `SystemConfigAPI.UpdateConfig`: %v\n", resp)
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

