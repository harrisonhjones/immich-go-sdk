# SearchFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlbumIds** | Pointer to [**IdsFilter**](IdsFilter.md) |  | [optional] 
**Checksum** | Pointer to [**StringFilter**](StringFilter.md) |  | [optional] 
**City** | Pointer to [**StringFilterNullable**](StringFilterNullable.md) |  | [optional] 
**Country** | Pointer to [**StringFilterNullable**](StringFilterNullable.md) |  | [optional] 
**CreatedAt** | Pointer to [**DateFilter**](DateFilter.md) |  | [optional] 
**Description** | Pointer to [**StringPatternFilter**](StringPatternFilter.md) |  | [optional] 
**EncodedVideoPath** | Pointer to [**StringFilter**](StringFilter.md) |  | [optional] 
**FileSizeInBytes** | Pointer to [**NumberFilter**](NumberFilter.md) |  | [optional] 
**HasAlbums** | Pointer to [**BoolFilter**](BoolFilter.md) |  | [optional] 
**HasPeople** | Pointer to [**BoolFilter**](BoolFilter.md) |  | [optional] 
**HasTags** | Pointer to [**BoolFilter**](BoolFilter.md) |  | [optional] 
**Id** | Pointer to [**IdFilter**](IdFilter.md) |  | [optional] 
**IsEncoded** | Pointer to [**BoolFilter**](BoolFilter.md) |  | [optional] 
**IsFavorite** | Pointer to [**BoolFilter**](BoolFilter.md) |  | [optional] 
**IsMotion** | Pointer to [**BoolFilter**](BoolFilter.md) |  | [optional] 
**IsOffline** | Pointer to [**BoolFilter**](BoolFilter.md) |  | [optional] 
**LensModel** | Pointer to [**StringFilterNullable**](StringFilterNullable.md) |  | [optional] 
**LibraryId** | Pointer to [**IdFilterNullable**](IdFilterNullable.md) |  | [optional] 
**Make** | Pointer to [**StringFilterNullable**](StringFilterNullable.md) |  | [optional] 
**Model** | Pointer to [**StringFilterNullable**](StringFilterNullable.md) |  | [optional] 
**Ocr** | Pointer to [**StringSimilarityFilter**](StringSimilarityFilter.md) |  | [optional] 
**Or** | Pointer to [**[]SearchFilterBranch**](SearchFilterBranch.md) |  | [optional] 
**OriginalFileName** | Pointer to [**StringPatternFilter**](StringPatternFilter.md) |  | [optional] 
**OriginalPath** | Pointer to [**StringPatternFilter**](StringPatternFilter.md) |  | [optional] 
**PersonIds** | Pointer to [**IdsFilter**](IdsFilter.md) |  | [optional] 
**Rating** | Pointer to [**NumberFilterNullable**](NumberFilterNullable.md) |  | [optional] 
**State** | Pointer to [**StringFilterNullable**](StringFilterNullable.md) |  | [optional] 
**TagIds** | Pointer to [**IdsFilter**](IdsFilter.md) |  | [optional] 
**TakenAt** | Pointer to [**DateFilter**](DateFilter.md) |  | [optional] 
**TrashedAt** | Pointer to [**DateFilterNullable**](DateFilterNullable.md) |  | [optional] 
**Type** | Pointer to [**EnumFilterAssetType**](EnumFilterAssetType.md) |  | [optional] 
**UpdatedAt** | Pointer to [**DateFilter**](DateFilter.md) |  | [optional] 
**Visibility** | Pointer to [**EnumFilterAssetVisibility**](EnumFilterAssetVisibility.md) |  | [optional] 

## Methods

### NewSearchFilter

`func NewSearchFilter() *SearchFilter`

NewSearchFilter instantiates a new SearchFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchFilterWithDefaults

`func NewSearchFilterWithDefaults() *SearchFilter`

NewSearchFilterWithDefaults instantiates a new SearchFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlbumIds

`func (o *SearchFilter) GetAlbumIds() IdsFilter`

GetAlbumIds returns the AlbumIds field if non-nil, zero value otherwise.

### GetAlbumIdsOk

`func (o *SearchFilter) GetAlbumIdsOk() (*IdsFilter, bool)`

GetAlbumIdsOk returns a tuple with the AlbumIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlbumIds

`func (o *SearchFilter) SetAlbumIds(v IdsFilter)`

SetAlbumIds sets AlbumIds field to given value.

### HasAlbumIds

`func (o *SearchFilter) HasAlbumIds() bool`

HasAlbumIds returns a boolean if a field has been set.

### GetChecksum

`func (o *SearchFilter) GetChecksum() StringFilter`

GetChecksum returns the Checksum field if non-nil, zero value otherwise.

### GetChecksumOk

`func (o *SearchFilter) GetChecksumOk() (*StringFilter, bool)`

GetChecksumOk returns a tuple with the Checksum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecksum

`func (o *SearchFilter) SetChecksum(v StringFilter)`

SetChecksum sets Checksum field to given value.

### HasChecksum

`func (o *SearchFilter) HasChecksum() bool`

HasChecksum returns a boolean if a field has been set.

### GetCity

`func (o *SearchFilter) GetCity() StringFilterNullable`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *SearchFilter) GetCityOk() (*StringFilterNullable, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *SearchFilter) SetCity(v StringFilterNullable)`

SetCity sets City field to given value.

### HasCity

`func (o *SearchFilter) HasCity() bool`

HasCity returns a boolean if a field has been set.

### GetCountry

`func (o *SearchFilter) GetCountry() StringFilterNullable`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *SearchFilter) GetCountryOk() (*StringFilterNullable, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *SearchFilter) SetCountry(v StringFilterNullable)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *SearchFilter) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### GetCreatedAt

`func (o *SearchFilter) GetCreatedAt() DateFilter`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *SearchFilter) GetCreatedAtOk() (*DateFilter, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *SearchFilter) SetCreatedAt(v DateFilter)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *SearchFilter) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDescription

`func (o *SearchFilter) GetDescription() StringPatternFilter`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SearchFilter) GetDescriptionOk() (*StringPatternFilter, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SearchFilter) SetDescription(v StringPatternFilter)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SearchFilter) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEncodedVideoPath

`func (o *SearchFilter) GetEncodedVideoPath() StringFilter`

GetEncodedVideoPath returns the EncodedVideoPath field if non-nil, zero value otherwise.

### GetEncodedVideoPathOk

`func (o *SearchFilter) GetEncodedVideoPathOk() (*StringFilter, bool)`

GetEncodedVideoPathOk returns a tuple with the EncodedVideoPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEncodedVideoPath

`func (o *SearchFilter) SetEncodedVideoPath(v StringFilter)`

SetEncodedVideoPath sets EncodedVideoPath field to given value.

### HasEncodedVideoPath

`func (o *SearchFilter) HasEncodedVideoPath() bool`

HasEncodedVideoPath returns a boolean if a field has been set.

### GetFileSizeInBytes

`func (o *SearchFilter) GetFileSizeInBytes() NumberFilter`

GetFileSizeInBytes returns the FileSizeInBytes field if non-nil, zero value otherwise.

### GetFileSizeInBytesOk

`func (o *SearchFilter) GetFileSizeInBytesOk() (*NumberFilter, bool)`

GetFileSizeInBytesOk returns a tuple with the FileSizeInBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileSizeInBytes

`func (o *SearchFilter) SetFileSizeInBytes(v NumberFilter)`

SetFileSizeInBytes sets FileSizeInBytes field to given value.

### HasFileSizeInBytes

`func (o *SearchFilter) HasFileSizeInBytes() bool`

HasFileSizeInBytes returns a boolean if a field has been set.

### GetHasAlbums

`func (o *SearchFilter) GetHasAlbums() BoolFilter`

GetHasAlbums returns the HasAlbums field if non-nil, zero value otherwise.

### GetHasAlbumsOk

`func (o *SearchFilter) GetHasAlbumsOk() (*BoolFilter, bool)`

GetHasAlbumsOk returns a tuple with the HasAlbums field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasAlbums

`func (o *SearchFilter) SetHasAlbums(v BoolFilter)`

SetHasAlbums sets HasAlbums field to given value.

### HasHasAlbums

`func (o *SearchFilter) HasHasAlbums() bool`

HasHasAlbums returns a boolean if a field has been set.

### GetHasPeople

`func (o *SearchFilter) GetHasPeople() BoolFilter`

GetHasPeople returns the HasPeople field if non-nil, zero value otherwise.

### GetHasPeopleOk

`func (o *SearchFilter) GetHasPeopleOk() (*BoolFilter, bool)`

GetHasPeopleOk returns a tuple with the HasPeople field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPeople

`func (o *SearchFilter) SetHasPeople(v BoolFilter)`

SetHasPeople sets HasPeople field to given value.

### HasHasPeople

`func (o *SearchFilter) HasHasPeople() bool`

HasHasPeople returns a boolean if a field has been set.

### GetHasTags

`func (o *SearchFilter) GetHasTags() BoolFilter`

GetHasTags returns the HasTags field if non-nil, zero value otherwise.

### GetHasTagsOk

`func (o *SearchFilter) GetHasTagsOk() (*BoolFilter, bool)`

GetHasTagsOk returns a tuple with the HasTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasTags

`func (o *SearchFilter) SetHasTags(v BoolFilter)`

SetHasTags sets HasTags field to given value.

### HasHasTags

`func (o *SearchFilter) HasHasTags() bool`

HasHasTags returns a boolean if a field has been set.

### GetId

`func (o *SearchFilter) GetId() IdFilter`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SearchFilter) GetIdOk() (*IdFilter, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SearchFilter) SetId(v IdFilter)`

SetId sets Id field to given value.

### HasId

`func (o *SearchFilter) HasId() bool`

HasId returns a boolean if a field has been set.

### GetIsEncoded

`func (o *SearchFilter) GetIsEncoded() BoolFilter`

GetIsEncoded returns the IsEncoded field if non-nil, zero value otherwise.

### GetIsEncodedOk

`func (o *SearchFilter) GetIsEncodedOk() (*BoolFilter, bool)`

GetIsEncodedOk returns a tuple with the IsEncoded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsEncoded

`func (o *SearchFilter) SetIsEncoded(v BoolFilter)`

SetIsEncoded sets IsEncoded field to given value.

### HasIsEncoded

`func (o *SearchFilter) HasIsEncoded() bool`

HasIsEncoded returns a boolean if a field has been set.

### GetIsFavorite

`func (o *SearchFilter) GetIsFavorite() BoolFilter`

GetIsFavorite returns the IsFavorite field if non-nil, zero value otherwise.

### GetIsFavoriteOk

`func (o *SearchFilter) GetIsFavoriteOk() (*BoolFilter, bool)`

GetIsFavoriteOk returns a tuple with the IsFavorite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsFavorite

`func (o *SearchFilter) SetIsFavorite(v BoolFilter)`

SetIsFavorite sets IsFavorite field to given value.

### HasIsFavorite

`func (o *SearchFilter) HasIsFavorite() bool`

HasIsFavorite returns a boolean if a field has been set.

### GetIsMotion

`func (o *SearchFilter) GetIsMotion() BoolFilter`

GetIsMotion returns the IsMotion field if non-nil, zero value otherwise.

### GetIsMotionOk

`func (o *SearchFilter) GetIsMotionOk() (*BoolFilter, bool)`

GetIsMotionOk returns a tuple with the IsMotion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsMotion

`func (o *SearchFilter) SetIsMotion(v BoolFilter)`

SetIsMotion sets IsMotion field to given value.

### HasIsMotion

`func (o *SearchFilter) HasIsMotion() bool`

HasIsMotion returns a boolean if a field has been set.

### GetIsOffline

`func (o *SearchFilter) GetIsOffline() BoolFilter`

GetIsOffline returns the IsOffline field if non-nil, zero value otherwise.

### GetIsOfflineOk

`func (o *SearchFilter) GetIsOfflineOk() (*BoolFilter, bool)`

GetIsOfflineOk returns a tuple with the IsOffline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsOffline

`func (o *SearchFilter) SetIsOffline(v BoolFilter)`

SetIsOffline sets IsOffline field to given value.

### HasIsOffline

`func (o *SearchFilter) HasIsOffline() bool`

HasIsOffline returns a boolean if a field has been set.

### GetLensModel

`func (o *SearchFilter) GetLensModel() StringFilterNullable`

GetLensModel returns the LensModel field if non-nil, zero value otherwise.

### GetLensModelOk

`func (o *SearchFilter) GetLensModelOk() (*StringFilterNullable, bool)`

GetLensModelOk returns a tuple with the LensModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLensModel

`func (o *SearchFilter) SetLensModel(v StringFilterNullable)`

SetLensModel sets LensModel field to given value.

### HasLensModel

`func (o *SearchFilter) HasLensModel() bool`

HasLensModel returns a boolean if a field has been set.

### GetLibraryId

`func (o *SearchFilter) GetLibraryId() IdFilterNullable`

GetLibraryId returns the LibraryId field if non-nil, zero value otherwise.

### GetLibraryIdOk

`func (o *SearchFilter) GetLibraryIdOk() (*IdFilterNullable, bool)`

GetLibraryIdOk returns a tuple with the LibraryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLibraryId

`func (o *SearchFilter) SetLibraryId(v IdFilterNullable)`

SetLibraryId sets LibraryId field to given value.

### HasLibraryId

`func (o *SearchFilter) HasLibraryId() bool`

HasLibraryId returns a boolean if a field has been set.

### GetMake

`func (o *SearchFilter) GetMake() StringFilterNullable`

GetMake returns the Make field if non-nil, zero value otherwise.

### GetMakeOk

`func (o *SearchFilter) GetMakeOk() (*StringFilterNullable, bool)`

GetMakeOk returns a tuple with the Make field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMake

`func (o *SearchFilter) SetMake(v StringFilterNullable)`

SetMake sets Make field to given value.

### HasMake

`func (o *SearchFilter) HasMake() bool`

HasMake returns a boolean if a field has been set.

### GetModel

`func (o *SearchFilter) GetModel() StringFilterNullable`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *SearchFilter) GetModelOk() (*StringFilterNullable, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *SearchFilter) SetModel(v StringFilterNullable)`

SetModel sets Model field to given value.

### HasModel

`func (o *SearchFilter) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetOcr

`func (o *SearchFilter) GetOcr() StringSimilarityFilter`

GetOcr returns the Ocr field if non-nil, zero value otherwise.

### GetOcrOk

`func (o *SearchFilter) GetOcrOk() (*StringSimilarityFilter, bool)`

GetOcrOk returns a tuple with the Ocr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOcr

`func (o *SearchFilter) SetOcr(v StringSimilarityFilter)`

SetOcr sets Ocr field to given value.

### HasOcr

`func (o *SearchFilter) HasOcr() bool`

HasOcr returns a boolean if a field has been set.

### GetOr

`func (o *SearchFilter) GetOr() []SearchFilterBranch`

GetOr returns the Or field if non-nil, zero value otherwise.

### GetOrOk

`func (o *SearchFilter) GetOrOk() (*[]SearchFilterBranch, bool)`

GetOrOk returns a tuple with the Or field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOr

`func (o *SearchFilter) SetOr(v []SearchFilterBranch)`

SetOr sets Or field to given value.

### HasOr

`func (o *SearchFilter) HasOr() bool`

HasOr returns a boolean if a field has been set.

### GetOriginalFileName

`func (o *SearchFilter) GetOriginalFileName() StringPatternFilter`

GetOriginalFileName returns the OriginalFileName field if non-nil, zero value otherwise.

### GetOriginalFileNameOk

`func (o *SearchFilter) GetOriginalFileNameOk() (*StringPatternFilter, bool)`

GetOriginalFileNameOk returns a tuple with the OriginalFileName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalFileName

`func (o *SearchFilter) SetOriginalFileName(v StringPatternFilter)`

SetOriginalFileName sets OriginalFileName field to given value.

### HasOriginalFileName

`func (o *SearchFilter) HasOriginalFileName() bool`

HasOriginalFileName returns a boolean if a field has been set.

### GetOriginalPath

`func (o *SearchFilter) GetOriginalPath() StringPatternFilter`

GetOriginalPath returns the OriginalPath field if non-nil, zero value otherwise.

### GetOriginalPathOk

`func (o *SearchFilter) GetOriginalPathOk() (*StringPatternFilter, bool)`

GetOriginalPathOk returns a tuple with the OriginalPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalPath

`func (o *SearchFilter) SetOriginalPath(v StringPatternFilter)`

SetOriginalPath sets OriginalPath field to given value.

### HasOriginalPath

`func (o *SearchFilter) HasOriginalPath() bool`

HasOriginalPath returns a boolean if a field has been set.

### GetPersonIds

`func (o *SearchFilter) GetPersonIds() IdsFilter`

GetPersonIds returns the PersonIds field if non-nil, zero value otherwise.

### GetPersonIdsOk

`func (o *SearchFilter) GetPersonIdsOk() (*IdsFilter, bool)`

GetPersonIdsOk returns a tuple with the PersonIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonIds

`func (o *SearchFilter) SetPersonIds(v IdsFilter)`

SetPersonIds sets PersonIds field to given value.

### HasPersonIds

`func (o *SearchFilter) HasPersonIds() bool`

HasPersonIds returns a boolean if a field has been set.

### GetRating

`func (o *SearchFilter) GetRating() NumberFilterNullable`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *SearchFilter) GetRatingOk() (*NumberFilterNullable, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *SearchFilter) SetRating(v NumberFilterNullable)`

SetRating sets Rating field to given value.

### HasRating

`func (o *SearchFilter) HasRating() bool`

HasRating returns a boolean if a field has been set.

### GetState

`func (o *SearchFilter) GetState() StringFilterNullable`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *SearchFilter) GetStateOk() (*StringFilterNullable, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *SearchFilter) SetState(v StringFilterNullable)`

SetState sets State field to given value.

### HasState

`func (o *SearchFilter) HasState() bool`

HasState returns a boolean if a field has been set.

### GetTagIds

`func (o *SearchFilter) GetTagIds() IdsFilter`

GetTagIds returns the TagIds field if non-nil, zero value otherwise.

### GetTagIdsOk

`func (o *SearchFilter) GetTagIdsOk() (*IdsFilter, bool)`

GetTagIdsOk returns a tuple with the TagIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagIds

`func (o *SearchFilter) SetTagIds(v IdsFilter)`

SetTagIds sets TagIds field to given value.

### HasTagIds

`func (o *SearchFilter) HasTagIds() bool`

HasTagIds returns a boolean if a field has been set.

### GetTakenAt

`func (o *SearchFilter) GetTakenAt() DateFilter`

GetTakenAt returns the TakenAt field if non-nil, zero value otherwise.

### GetTakenAtOk

`func (o *SearchFilter) GetTakenAtOk() (*DateFilter, bool)`

GetTakenAtOk returns a tuple with the TakenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTakenAt

`func (o *SearchFilter) SetTakenAt(v DateFilter)`

SetTakenAt sets TakenAt field to given value.

### HasTakenAt

`func (o *SearchFilter) HasTakenAt() bool`

HasTakenAt returns a boolean if a field has been set.

### GetTrashedAt

`func (o *SearchFilter) GetTrashedAt() DateFilterNullable`

GetTrashedAt returns the TrashedAt field if non-nil, zero value otherwise.

### GetTrashedAtOk

`func (o *SearchFilter) GetTrashedAtOk() (*DateFilterNullable, bool)`

GetTrashedAtOk returns a tuple with the TrashedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrashedAt

`func (o *SearchFilter) SetTrashedAt(v DateFilterNullable)`

SetTrashedAt sets TrashedAt field to given value.

### HasTrashedAt

`func (o *SearchFilter) HasTrashedAt() bool`

HasTrashedAt returns a boolean if a field has been set.

### GetType

`func (o *SearchFilter) GetType() EnumFilterAssetType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SearchFilter) GetTypeOk() (*EnumFilterAssetType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SearchFilter) SetType(v EnumFilterAssetType)`

SetType sets Type field to given value.

### HasType

`func (o *SearchFilter) HasType() bool`

HasType returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *SearchFilter) GetUpdatedAt() DateFilter`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *SearchFilter) GetUpdatedAtOk() (*DateFilter, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *SearchFilter) SetUpdatedAt(v DateFilter)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *SearchFilter) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetVisibility

`func (o *SearchFilter) GetVisibility() EnumFilterAssetVisibility`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *SearchFilter) GetVisibilityOk() (*EnumFilterAssetVisibility, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *SearchFilter) SetVisibility(v EnumFilterAssetVisibility)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *SearchFilter) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


