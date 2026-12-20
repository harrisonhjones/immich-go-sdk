# AdminConfigJobDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackgroundTask** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**Editor** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**FaceDetection** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**IntegrityCheck** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**Library** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**MetadataExtraction** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**Migration** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**Notifications** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**Ocr** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**Search** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**Sidecar** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**SmartSearch** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**ThumbnailGeneration** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**VideoConversion** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 
**Workflow** | [**AdminConfigJobSettingsDto**](AdminConfigJobSettingsDto.md) |  | 

## Methods

### NewAdminConfigJobDto

`func NewAdminConfigJobDto(backgroundTask AdminConfigJobSettingsDto, editor AdminConfigJobSettingsDto, faceDetection AdminConfigJobSettingsDto, integrityCheck AdminConfigJobSettingsDto, library AdminConfigJobSettingsDto, metadataExtraction AdminConfigJobSettingsDto, migration AdminConfigJobSettingsDto, notifications AdminConfigJobSettingsDto, ocr AdminConfigJobSettingsDto, search AdminConfigJobSettingsDto, sidecar AdminConfigJobSettingsDto, smartSearch AdminConfigJobSettingsDto, thumbnailGeneration AdminConfigJobSettingsDto, videoConversion AdminConfigJobSettingsDto, workflow AdminConfigJobSettingsDto, ) *AdminConfigJobDto`

NewAdminConfigJobDto instantiates a new AdminConfigJobDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigJobDtoWithDefaults

`func NewAdminConfigJobDtoWithDefaults() *AdminConfigJobDto`

NewAdminConfigJobDtoWithDefaults instantiates a new AdminConfigJobDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackgroundTask

`func (o *AdminConfigJobDto) GetBackgroundTask() AdminConfigJobSettingsDto`

GetBackgroundTask returns the BackgroundTask field if non-nil, zero value otherwise.

### GetBackgroundTaskOk

`func (o *AdminConfigJobDto) GetBackgroundTaskOk() (*AdminConfigJobSettingsDto, bool)`

GetBackgroundTaskOk returns a tuple with the BackgroundTask field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackgroundTask

`func (o *AdminConfigJobDto) SetBackgroundTask(v AdminConfigJobSettingsDto)`

SetBackgroundTask sets BackgroundTask field to given value.


### GetEditor

`func (o *AdminConfigJobDto) GetEditor() AdminConfigJobSettingsDto`

GetEditor returns the Editor field if non-nil, zero value otherwise.

### GetEditorOk

`func (o *AdminConfigJobDto) GetEditorOk() (*AdminConfigJobSettingsDto, bool)`

GetEditorOk returns a tuple with the Editor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEditor

`func (o *AdminConfigJobDto) SetEditor(v AdminConfigJobSettingsDto)`

SetEditor sets Editor field to given value.


### GetFaceDetection

`func (o *AdminConfigJobDto) GetFaceDetection() AdminConfigJobSettingsDto`

GetFaceDetection returns the FaceDetection field if non-nil, zero value otherwise.

### GetFaceDetectionOk

`func (o *AdminConfigJobDto) GetFaceDetectionOk() (*AdminConfigJobSettingsDto, bool)`

GetFaceDetectionOk returns a tuple with the FaceDetection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFaceDetection

`func (o *AdminConfigJobDto) SetFaceDetection(v AdminConfigJobSettingsDto)`

SetFaceDetection sets FaceDetection field to given value.


### GetIntegrityCheck

`func (o *AdminConfigJobDto) GetIntegrityCheck() AdminConfigJobSettingsDto`

GetIntegrityCheck returns the IntegrityCheck field if non-nil, zero value otherwise.

### GetIntegrityCheckOk

`func (o *AdminConfigJobDto) GetIntegrityCheckOk() (*AdminConfigJobSettingsDto, bool)`

GetIntegrityCheckOk returns a tuple with the IntegrityCheck field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegrityCheck

`func (o *AdminConfigJobDto) SetIntegrityCheck(v AdminConfigJobSettingsDto)`

SetIntegrityCheck sets IntegrityCheck field to given value.


### GetLibrary

`func (o *AdminConfigJobDto) GetLibrary() AdminConfigJobSettingsDto`

GetLibrary returns the Library field if non-nil, zero value otherwise.

### GetLibraryOk

`func (o *AdminConfigJobDto) GetLibraryOk() (*AdminConfigJobSettingsDto, bool)`

GetLibraryOk returns a tuple with the Library field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLibrary

`func (o *AdminConfigJobDto) SetLibrary(v AdminConfigJobSettingsDto)`

SetLibrary sets Library field to given value.


### GetMetadataExtraction

`func (o *AdminConfigJobDto) GetMetadataExtraction() AdminConfigJobSettingsDto`

GetMetadataExtraction returns the MetadataExtraction field if non-nil, zero value otherwise.

### GetMetadataExtractionOk

`func (o *AdminConfigJobDto) GetMetadataExtractionOk() (*AdminConfigJobSettingsDto, bool)`

GetMetadataExtractionOk returns a tuple with the MetadataExtraction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadataExtraction

`func (o *AdminConfigJobDto) SetMetadataExtraction(v AdminConfigJobSettingsDto)`

SetMetadataExtraction sets MetadataExtraction field to given value.


### GetMigration

`func (o *AdminConfigJobDto) GetMigration() AdminConfigJobSettingsDto`

GetMigration returns the Migration field if non-nil, zero value otherwise.

### GetMigrationOk

`func (o *AdminConfigJobDto) GetMigrationOk() (*AdminConfigJobSettingsDto, bool)`

GetMigrationOk returns a tuple with the Migration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMigration

`func (o *AdminConfigJobDto) SetMigration(v AdminConfigJobSettingsDto)`

SetMigration sets Migration field to given value.


### GetNotifications

`func (o *AdminConfigJobDto) GetNotifications() AdminConfigJobSettingsDto`

GetNotifications returns the Notifications field if non-nil, zero value otherwise.

### GetNotificationsOk

`func (o *AdminConfigJobDto) GetNotificationsOk() (*AdminConfigJobSettingsDto, bool)`

GetNotificationsOk returns a tuple with the Notifications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotifications

`func (o *AdminConfigJobDto) SetNotifications(v AdminConfigJobSettingsDto)`

SetNotifications sets Notifications field to given value.


### GetOcr

`func (o *AdminConfigJobDto) GetOcr() AdminConfigJobSettingsDto`

GetOcr returns the Ocr field if non-nil, zero value otherwise.

### GetOcrOk

`func (o *AdminConfigJobDto) GetOcrOk() (*AdminConfigJobSettingsDto, bool)`

GetOcrOk returns a tuple with the Ocr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOcr

`func (o *AdminConfigJobDto) SetOcr(v AdminConfigJobSettingsDto)`

SetOcr sets Ocr field to given value.


### GetSearch

`func (o *AdminConfigJobDto) GetSearch() AdminConfigJobSettingsDto`

GetSearch returns the Search field if non-nil, zero value otherwise.

### GetSearchOk

`func (o *AdminConfigJobDto) GetSearchOk() (*AdminConfigJobSettingsDto, bool)`

GetSearchOk returns a tuple with the Search field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearch

`func (o *AdminConfigJobDto) SetSearch(v AdminConfigJobSettingsDto)`

SetSearch sets Search field to given value.


### GetSidecar

`func (o *AdminConfigJobDto) GetSidecar() AdminConfigJobSettingsDto`

GetSidecar returns the Sidecar field if non-nil, zero value otherwise.

### GetSidecarOk

`func (o *AdminConfigJobDto) GetSidecarOk() (*AdminConfigJobSettingsDto, bool)`

GetSidecarOk returns a tuple with the Sidecar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSidecar

`func (o *AdminConfigJobDto) SetSidecar(v AdminConfigJobSettingsDto)`

SetSidecar sets Sidecar field to given value.


### GetSmartSearch

`func (o *AdminConfigJobDto) GetSmartSearch() AdminConfigJobSettingsDto`

GetSmartSearch returns the SmartSearch field if non-nil, zero value otherwise.

### GetSmartSearchOk

`func (o *AdminConfigJobDto) GetSmartSearchOk() (*AdminConfigJobSettingsDto, bool)`

GetSmartSearchOk returns a tuple with the SmartSearch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmartSearch

`func (o *AdminConfigJobDto) SetSmartSearch(v AdminConfigJobSettingsDto)`

SetSmartSearch sets SmartSearch field to given value.


### GetThumbnailGeneration

`func (o *AdminConfigJobDto) GetThumbnailGeneration() AdminConfigJobSettingsDto`

GetThumbnailGeneration returns the ThumbnailGeneration field if non-nil, zero value otherwise.

### GetThumbnailGenerationOk

`func (o *AdminConfigJobDto) GetThumbnailGenerationOk() (*AdminConfigJobSettingsDto, bool)`

GetThumbnailGenerationOk returns a tuple with the ThumbnailGeneration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailGeneration

`func (o *AdminConfigJobDto) SetThumbnailGeneration(v AdminConfigJobSettingsDto)`

SetThumbnailGeneration sets ThumbnailGeneration field to given value.


### GetVideoConversion

`func (o *AdminConfigJobDto) GetVideoConversion() AdminConfigJobSettingsDto`

GetVideoConversion returns the VideoConversion field if non-nil, zero value otherwise.

### GetVideoConversionOk

`func (o *AdminConfigJobDto) GetVideoConversionOk() (*AdminConfigJobSettingsDto, bool)`

GetVideoConversionOk returns a tuple with the VideoConversion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVideoConversion

`func (o *AdminConfigJobDto) SetVideoConversion(v AdminConfigJobSettingsDto)`

SetVideoConversion sets VideoConversion field to given value.


### GetWorkflow

`func (o *AdminConfigJobDto) GetWorkflow() AdminConfigJobSettingsDto`

GetWorkflow returns the Workflow field if non-nil, zero value otherwise.

### GetWorkflowOk

`func (o *AdminConfigJobDto) GetWorkflowOk() (*AdminConfigJobSettingsDto, bool)`

GetWorkflowOk returns a tuple with the Workflow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkflow

`func (o *AdminConfigJobDto) SetWorkflow(v AdminConfigJobSettingsDto)`

SetWorkflow sets Workflow field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


