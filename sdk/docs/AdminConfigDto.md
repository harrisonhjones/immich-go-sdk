# AdminConfigDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Backup** | [**AdminConfigBackupsDto**](AdminConfigBackupsDto.md) |  | 
**Ffmpeg** | [**AdminConfigFFmpegDto**](AdminConfigFFmpegDto.md) |  | 
**Image** | [**AdminConfigImageDto**](AdminConfigImageDto.md) |  | 
**IntegrityChecks** | [**AdminConfigIntegrityChecksDto**](AdminConfigIntegrityChecksDto.md) |  | 
**Job** | [**AdminConfigJobDto**](AdminConfigJobDto.md) |  | 
**Library** | [**AdminConfigLibraryDto**](AdminConfigLibraryDto.md) |  | 
**Logging** | [**AdminConfigLoggingDto**](AdminConfigLoggingDto.md) |  | 
**MachineLearning** | [**AdminConfigMachineLearningDto**](AdminConfigMachineLearningDto.md) |  | 
**Map** | [**AdminConfigMapDto**](AdminConfigMapDto.md) |  | 
**Metadata** | [**AdminConfigMetadataDto**](AdminConfigMetadataDto.md) |  | 
**NewVersionCheck** | [**AdminConfigNewVersionCheckDto**](AdminConfigNewVersionCheckDto.md) |  | 
**NightlyTasks** | [**AdminConfigNightlyTasksDto**](AdminConfigNightlyTasksDto.md) |  | 
**Notifications** | [**AdminConfigNotificationsDto**](AdminConfigNotificationsDto.md) |  | 
**Oauth** | [**AdminConfigOAuthDto**](AdminConfigOAuthDto.md) |  | 
**Passkey** | [**AdminConfigPasskeyDto**](AdminConfigPasskeyDto.md) |  | 
**PasswordLogin** | [**AdminConfigPasswordLoginDto**](AdminConfigPasswordLoginDto.md) |  | 
**ReverseGeocoding** | [**AdminConfigReverseGeocodingDto**](AdminConfigReverseGeocodingDto.md) |  | 
**Server** | [**AdminConfigServerDto**](AdminConfigServerDto.md) |  | 
**StorageTemplate** | [**AdminConfigStorageTemplateDto**](AdminConfigStorageTemplateDto.md) |  | 
**Templates** | [**AdminConfigTemplatesDto**](AdminConfigTemplatesDto.md) |  | 
**Theme** | [**AdminConfigThemeDto**](AdminConfigThemeDto.md) |  | 
**Trash** | [**AdminConfigTrashDto**](AdminConfigTrashDto.md) |  | 
**Upload** | [**AdminConfigUploadDto**](AdminConfigUploadDto.md) |  | 
**User** | [**AdminConfigUserDto**](AdminConfigUserDto.md) |  | 

## Methods

### NewAdminConfigDto

`func NewAdminConfigDto(backup AdminConfigBackupsDto, ffmpeg AdminConfigFFmpegDto, image AdminConfigImageDto, integrityChecks AdminConfigIntegrityChecksDto, job AdminConfigJobDto, library AdminConfigLibraryDto, logging AdminConfigLoggingDto, machineLearning AdminConfigMachineLearningDto, map_ AdminConfigMapDto, metadata AdminConfigMetadataDto, newVersionCheck AdminConfigNewVersionCheckDto, nightlyTasks AdminConfigNightlyTasksDto, notifications AdminConfigNotificationsDto, oauth AdminConfigOAuthDto, passkey AdminConfigPasskeyDto, passwordLogin AdminConfigPasswordLoginDto, reverseGeocoding AdminConfigReverseGeocodingDto, server AdminConfigServerDto, storageTemplate AdminConfigStorageTemplateDto, templates AdminConfigTemplatesDto, theme AdminConfigThemeDto, trash AdminConfigTrashDto, upload AdminConfigUploadDto, user AdminConfigUserDto, ) *AdminConfigDto`

NewAdminConfigDto instantiates a new AdminConfigDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigDtoWithDefaults

`func NewAdminConfigDtoWithDefaults() *AdminConfigDto`

NewAdminConfigDtoWithDefaults instantiates a new AdminConfigDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackup

`func (o *AdminConfigDto) GetBackup() AdminConfigBackupsDto`

GetBackup returns the Backup field if non-nil, zero value otherwise.

### GetBackupOk

`func (o *AdminConfigDto) GetBackupOk() (*AdminConfigBackupsDto, bool)`

GetBackupOk returns a tuple with the Backup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackup

`func (o *AdminConfigDto) SetBackup(v AdminConfigBackupsDto)`

SetBackup sets Backup field to given value.


### GetFfmpeg

`func (o *AdminConfigDto) GetFfmpeg() AdminConfigFFmpegDto`

GetFfmpeg returns the Ffmpeg field if non-nil, zero value otherwise.

### GetFfmpegOk

`func (o *AdminConfigDto) GetFfmpegOk() (*AdminConfigFFmpegDto, bool)`

GetFfmpegOk returns a tuple with the Ffmpeg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFfmpeg

`func (o *AdminConfigDto) SetFfmpeg(v AdminConfigFFmpegDto)`

SetFfmpeg sets Ffmpeg field to given value.


### GetImage

`func (o *AdminConfigDto) GetImage() AdminConfigImageDto`

GetImage returns the Image field if non-nil, zero value otherwise.

### GetImageOk

`func (o *AdminConfigDto) GetImageOk() (*AdminConfigImageDto, bool)`

GetImageOk returns a tuple with the Image field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImage

`func (o *AdminConfigDto) SetImage(v AdminConfigImageDto)`

SetImage sets Image field to given value.


### GetIntegrityChecks

`func (o *AdminConfigDto) GetIntegrityChecks() AdminConfigIntegrityChecksDto`

GetIntegrityChecks returns the IntegrityChecks field if non-nil, zero value otherwise.

### GetIntegrityChecksOk

`func (o *AdminConfigDto) GetIntegrityChecksOk() (*AdminConfigIntegrityChecksDto, bool)`

GetIntegrityChecksOk returns a tuple with the IntegrityChecks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegrityChecks

`func (o *AdminConfigDto) SetIntegrityChecks(v AdminConfigIntegrityChecksDto)`

SetIntegrityChecks sets IntegrityChecks field to given value.


### GetJob

`func (o *AdminConfigDto) GetJob() AdminConfigJobDto`

GetJob returns the Job field if non-nil, zero value otherwise.

### GetJobOk

`func (o *AdminConfigDto) GetJobOk() (*AdminConfigJobDto, bool)`

GetJobOk returns a tuple with the Job field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJob

`func (o *AdminConfigDto) SetJob(v AdminConfigJobDto)`

SetJob sets Job field to given value.


### GetLibrary

`func (o *AdminConfigDto) GetLibrary() AdminConfigLibraryDto`

GetLibrary returns the Library field if non-nil, zero value otherwise.

### GetLibraryOk

`func (o *AdminConfigDto) GetLibraryOk() (*AdminConfigLibraryDto, bool)`

GetLibraryOk returns a tuple with the Library field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLibrary

`func (o *AdminConfigDto) SetLibrary(v AdminConfigLibraryDto)`

SetLibrary sets Library field to given value.


### GetLogging

`func (o *AdminConfigDto) GetLogging() AdminConfigLoggingDto`

GetLogging returns the Logging field if non-nil, zero value otherwise.

### GetLoggingOk

`func (o *AdminConfigDto) GetLoggingOk() (*AdminConfigLoggingDto, bool)`

GetLoggingOk returns a tuple with the Logging field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogging

`func (o *AdminConfigDto) SetLogging(v AdminConfigLoggingDto)`

SetLogging sets Logging field to given value.


### GetMachineLearning

`func (o *AdminConfigDto) GetMachineLearning() AdminConfigMachineLearningDto`

GetMachineLearning returns the MachineLearning field if non-nil, zero value otherwise.

### GetMachineLearningOk

`func (o *AdminConfigDto) GetMachineLearningOk() (*AdminConfigMachineLearningDto, bool)`

GetMachineLearningOk returns a tuple with the MachineLearning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachineLearning

`func (o *AdminConfigDto) SetMachineLearning(v AdminConfigMachineLearningDto)`

SetMachineLearning sets MachineLearning field to given value.


### GetMap

`func (o *AdminConfigDto) GetMap() AdminConfigMapDto`

GetMap returns the Map field if non-nil, zero value otherwise.

### GetMapOk

`func (o *AdminConfigDto) GetMapOk() (*AdminConfigMapDto, bool)`

GetMapOk returns a tuple with the Map field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMap

`func (o *AdminConfigDto) SetMap(v AdminConfigMapDto)`

SetMap sets Map field to given value.


### GetMetadata

`func (o *AdminConfigDto) GetMetadata() AdminConfigMetadataDto`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *AdminConfigDto) GetMetadataOk() (*AdminConfigMetadataDto, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *AdminConfigDto) SetMetadata(v AdminConfigMetadataDto)`

SetMetadata sets Metadata field to given value.


### GetNewVersionCheck

`func (o *AdminConfigDto) GetNewVersionCheck() AdminConfigNewVersionCheckDto`

GetNewVersionCheck returns the NewVersionCheck field if non-nil, zero value otherwise.

### GetNewVersionCheckOk

`func (o *AdminConfigDto) GetNewVersionCheckOk() (*AdminConfigNewVersionCheckDto, bool)`

GetNewVersionCheckOk returns a tuple with the NewVersionCheck field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewVersionCheck

`func (o *AdminConfigDto) SetNewVersionCheck(v AdminConfigNewVersionCheckDto)`

SetNewVersionCheck sets NewVersionCheck field to given value.


### GetNightlyTasks

`func (o *AdminConfigDto) GetNightlyTasks() AdminConfigNightlyTasksDto`

GetNightlyTasks returns the NightlyTasks field if non-nil, zero value otherwise.

### GetNightlyTasksOk

`func (o *AdminConfigDto) GetNightlyTasksOk() (*AdminConfigNightlyTasksDto, bool)`

GetNightlyTasksOk returns a tuple with the NightlyTasks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNightlyTasks

`func (o *AdminConfigDto) SetNightlyTasks(v AdminConfigNightlyTasksDto)`

SetNightlyTasks sets NightlyTasks field to given value.


### GetNotifications

`func (o *AdminConfigDto) GetNotifications() AdminConfigNotificationsDto`

GetNotifications returns the Notifications field if non-nil, zero value otherwise.

### GetNotificationsOk

`func (o *AdminConfigDto) GetNotificationsOk() (*AdminConfigNotificationsDto, bool)`

GetNotificationsOk returns a tuple with the Notifications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotifications

`func (o *AdminConfigDto) SetNotifications(v AdminConfigNotificationsDto)`

SetNotifications sets Notifications field to given value.


### GetOauth

`func (o *AdminConfigDto) GetOauth() AdminConfigOAuthDto`

GetOauth returns the Oauth field if non-nil, zero value otherwise.

### GetOauthOk

`func (o *AdminConfigDto) GetOauthOk() (*AdminConfigOAuthDto, bool)`

GetOauthOk returns a tuple with the Oauth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauth

`func (o *AdminConfigDto) SetOauth(v AdminConfigOAuthDto)`

SetOauth sets Oauth field to given value.


### GetPasskey

`func (o *AdminConfigDto) GetPasskey() AdminConfigPasskeyDto`

GetPasskey returns the Passkey field if non-nil, zero value otherwise.

### GetPasskeyOk

`func (o *AdminConfigDto) GetPasskeyOk() (*AdminConfigPasskeyDto, bool)`

GetPasskeyOk returns a tuple with the Passkey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasskey

`func (o *AdminConfigDto) SetPasskey(v AdminConfigPasskeyDto)`

SetPasskey sets Passkey field to given value.


### GetPasswordLogin

`func (o *AdminConfigDto) GetPasswordLogin() AdminConfigPasswordLoginDto`

GetPasswordLogin returns the PasswordLogin field if non-nil, zero value otherwise.

### GetPasswordLoginOk

`func (o *AdminConfigDto) GetPasswordLoginOk() (*AdminConfigPasswordLoginDto, bool)`

GetPasswordLoginOk returns a tuple with the PasswordLogin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordLogin

`func (o *AdminConfigDto) SetPasswordLogin(v AdminConfigPasswordLoginDto)`

SetPasswordLogin sets PasswordLogin field to given value.


### GetReverseGeocoding

`func (o *AdminConfigDto) GetReverseGeocoding() AdminConfigReverseGeocodingDto`

GetReverseGeocoding returns the ReverseGeocoding field if non-nil, zero value otherwise.

### GetReverseGeocodingOk

`func (o *AdminConfigDto) GetReverseGeocodingOk() (*AdminConfigReverseGeocodingDto, bool)`

GetReverseGeocodingOk returns a tuple with the ReverseGeocoding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReverseGeocoding

`func (o *AdminConfigDto) SetReverseGeocoding(v AdminConfigReverseGeocodingDto)`

SetReverseGeocoding sets ReverseGeocoding field to given value.


### GetServer

`func (o *AdminConfigDto) GetServer() AdminConfigServerDto`

GetServer returns the Server field if non-nil, zero value otherwise.

### GetServerOk

`func (o *AdminConfigDto) GetServerOk() (*AdminConfigServerDto, bool)`

GetServerOk returns a tuple with the Server field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServer

`func (o *AdminConfigDto) SetServer(v AdminConfigServerDto)`

SetServer sets Server field to given value.


### GetStorageTemplate

`func (o *AdminConfigDto) GetStorageTemplate() AdminConfigStorageTemplateDto`

GetStorageTemplate returns the StorageTemplate field if non-nil, zero value otherwise.

### GetStorageTemplateOk

`func (o *AdminConfigDto) GetStorageTemplateOk() (*AdminConfigStorageTemplateDto, bool)`

GetStorageTemplateOk returns a tuple with the StorageTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageTemplate

`func (o *AdminConfigDto) SetStorageTemplate(v AdminConfigStorageTemplateDto)`

SetStorageTemplate sets StorageTemplate field to given value.


### GetTemplates

`func (o *AdminConfigDto) GetTemplates() AdminConfigTemplatesDto`

GetTemplates returns the Templates field if non-nil, zero value otherwise.

### GetTemplatesOk

`func (o *AdminConfigDto) GetTemplatesOk() (*AdminConfigTemplatesDto, bool)`

GetTemplatesOk returns a tuple with the Templates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplates

`func (o *AdminConfigDto) SetTemplates(v AdminConfigTemplatesDto)`

SetTemplates sets Templates field to given value.


### GetTheme

`func (o *AdminConfigDto) GetTheme() AdminConfigThemeDto`

GetTheme returns the Theme field if non-nil, zero value otherwise.

### GetThemeOk

`func (o *AdminConfigDto) GetThemeOk() (*AdminConfigThemeDto, bool)`

GetThemeOk returns a tuple with the Theme field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTheme

`func (o *AdminConfigDto) SetTheme(v AdminConfigThemeDto)`

SetTheme sets Theme field to given value.


### GetTrash

`func (o *AdminConfigDto) GetTrash() AdminConfigTrashDto`

GetTrash returns the Trash field if non-nil, zero value otherwise.

### GetTrashOk

`func (o *AdminConfigDto) GetTrashOk() (*AdminConfigTrashDto, bool)`

GetTrashOk returns a tuple with the Trash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrash

`func (o *AdminConfigDto) SetTrash(v AdminConfigTrashDto)`

SetTrash sets Trash field to given value.


### GetUpload

`func (o *AdminConfigDto) GetUpload() AdminConfigUploadDto`

GetUpload returns the Upload field if non-nil, zero value otherwise.

### GetUploadOk

`func (o *AdminConfigDto) GetUploadOk() (*AdminConfigUploadDto, bool)`

GetUploadOk returns a tuple with the Upload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpload

`func (o *AdminConfigDto) SetUpload(v AdminConfigUploadDto)`

SetUpload sets Upload field to given value.


### GetUser

`func (o *AdminConfigDto) GetUser() AdminConfigUserDto`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *AdminConfigDto) GetUserOk() (*AdminConfigUserDto, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *AdminConfigDto) SetUser(v AdminConfigUserDto)`

SetUser sets User field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


