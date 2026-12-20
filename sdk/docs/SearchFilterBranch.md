# SearchFilterBranch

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

### NewSearchFilterBranch

`func NewSearchFilterBranch() *SearchFilterBranch`

NewSearchFilterBranch instantiates a new SearchFilterBranch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchFilterBranchWithDefaults

`func NewSearchFilterBranchWithDefaults() *SearchFilterBranch`

NewSearchFilterBranchWithDefaults instantiates a new SearchFilterBranch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlbumIds

`func (o *SearchFilterBranch) GetAlbumIds() IdsFilter`

GetAlbumIds returns the AlbumIds field if non-nil, zero value otherwise.

### GetAlbumIdsOk

`func (o *SearchFilterBranch) GetAlbumIdsOk() (*IdsFilter, bool)`

GetAlbumIdsOk returns a tuple with the AlbumIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlbumIds

`func (o *SearchFilterBranch) SetAlbumIds(v IdsFilter)`

SetAlbumIds sets AlbumIds field to given value.

### HasAlbumIds

`func (o *SearchFilterBranch) HasAlbumIds() bool`

HasAlbumIds returns a boolean if a field has been set.

### GetChecksum

`func (o *SearchFilterBranch) GetChecksum() StringFilter`

GetChecksum returns the Checksum field if non-nil, zero value otherwise.

### GetChecksumOk

`func (o *SearchFilterBranch) GetChecksumOk() (*StringFilter, bool)`

GetChecksumOk returns a tuple with the Checksum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecksum

`func (o *SearchFilterBranch) SetChecksum(v StringFilter)`

SetChecksum sets Checksum field to given value.

### HasChecksum

`func (o *SearchFilterBranch) HasChecksum() bool`

HasChecksum returns a boolean if a field has been set.

### GetCity

`func (o *SearchFilterBranch) GetCity() StringFilterNullable`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *SearchFilterBranch) GetCityOk() (*StringFilterNullable, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *SearchFilterBranch) SetCity(v StringFilterNullable)`

SetCity sets City field to given value.

### HasCity

`func (o *SearchFilterBranch) HasCity() bool`

HasCity returns a boolean if a field has been set.

### GetCountry

`func (o *SearchFilterBranch) GetCountry() StringFilterNullable`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *SearchFilterBranch) GetCountryOk() (*StringFilterNullable, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *SearchFilterBranch) SetCountry(v StringFilterNullable)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *SearchFilterBranch) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### GetCreatedAt

`func (o *SearchFilterBranch) GetCreatedAt() DateFilter`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *SearchFilterBranch) GetCreatedAtOk() (*DateFilter, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *SearchFilterBranch) SetCreatedAt(v DateFilter)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *SearchFilterBranch) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDescription

`func (o *SearchFilterBranch) GetDescription() StringPatternFilter`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SearchFilterBranch) GetDescriptionOk() (*StringPatternFilter, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SearchFilterBranch) SetDescription(v StringPatternFilter)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SearchFilterBranch) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEncodedVideoPath

`func (o *SearchFilterBranch) GetEncodedVideoPath() StringFilter`

GetEncodedVideoPath returns the EncodedVideoPath field if non-nil, zero value otherwise.

### GetEncodedVideoPathOk

`func (o *SearchFilterBranch) GetEncodedVideoPathOk() (*StringFilter, bool)`

GetEncodedVideoPathOk returns a tuple with the EncodedVideoPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEncodedVideoPath

`func (o *SearchFilterBranch) SetEncodedVideoPath(v StringFilter)`

SetEncodedVideoPath sets EncodedVideoPath field to given value.

### HasEncodedVideoPath

`func (o *SearchFilterBranch) HasEncodedVideoPath() bool`

HasEncodedVideoPath returns a boolean if a field has been set.

### GetFileSizeInBytes

`func (o *SearchFilterBranch) GetFileSizeInBytes() NumberFilter`

GetFileSizeInBytes returns the FileSizeInBytes field if non-nil, zero value otherwise.

### GetFileSizeInBytesOk

`func (o *SearchFilterBranch) GetFileSizeInBytesOk() (*NumberFilter, bool)`

GetFileSizeInBytesOk returns a tuple with the FileSizeInBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileSizeInBytes

`func (o *SearchFilterBranch) SetFileSizeInBytes(v NumberFilter)`

SetFileSizeInBytes sets FileSizeInBytes field to given value.

### HasFileSizeInBytes

`func (o *SearchFilterBranch) HasFileSizeInBytes() bool`

HasFileSizeInBytes returns a boolean if a field has been set.

### GetHasAlbums

`func (o *SearchFilterBranch) GetHasAlbums() BoolFilter`

GetHasAlbums returns the HasAlbums field if non-nil, zero value otherwise.

### GetHasAlbumsOk

`func (o *SearchFilterBranch) GetHasAlbumsOk() (*BoolFilter, bool)`

GetHasAlbumsOk returns a tuple with the HasAlbums field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasAlbums

`func (o *SearchFilterBranch) SetHasAlbums(v BoolFilter)`

SetHasAlbums sets HasAlbums field to given value.

### HasHasAlbums

`func (o *SearchFilterBranch) HasHasAlbums() bool`

HasHasAlbums returns a boolean if a field has been set.

### GetHasPeople

`func (o *SearchFilterBranch) GetHasPeople() BoolFilter`

GetHasPeople returns the HasPeople field if non-nil, zero value otherwise.

### GetHasPeopleOk

`func (o *SearchFilterBranch) GetHasPeopleOk() (*BoolFilter, bool)`

GetHasPeopleOk returns a tuple with the HasPeople field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPeople

`func (o *SearchFilterBranch) SetHasPeople(v BoolFilter)`

SetHasPeople sets HasPeople field to given value.

### HasHasPeople

`func (o *SearchFilterBranch) HasHasPeople() bool`

HasHasPeople returns a boolean if a field has been set.

### GetHasTags

`func (o *SearchFilterBranch) GetHasTags() BoolFilter`

GetHasTags returns the HasTags field if non-nil, zero value otherwise.

### GetHasTagsOk

`func (o *SearchFilterBranch) GetHasTagsOk() (*BoolFilter, bool)`

GetHasTagsOk returns a tuple with the HasTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasTags

`func (o *SearchFilterBranch) SetHasTags(v BoolFilter)`

SetHasTags sets HasTags field to given value.

### HasHasTags

`func (o *SearchFilterBranch) HasHasTags() bool`

HasHasTags returns a boolean if a field has been set.

### GetId

`func (o *SearchFilterBranch) GetId() IdFilter`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SearchFilterBranch) GetIdOk() (*IdFilter, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SearchFilterBranch) SetId(v IdFilter)`

SetId sets Id field to given value.

### HasId

`func (o *SearchFilterBranch) HasId() bool`

HasId returns a boolean if a field has been set.

### GetIsEncoded

`func (o *SearchFilterBranch) GetIsEncoded() BoolFilter`

GetIsEncoded returns the IsEncoded field if non-nil, zero value otherwise.

### GetIsEncodedOk

`func (o *SearchFilterBranch) GetIsEncodedOk() (*BoolFilter, bool)`

GetIsEncodedOk returns a tuple with the IsEncoded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsEncoded

`func (o *SearchFilterBranch) SetIsEncoded(v BoolFilter)`

SetIsEncoded sets IsEncoded field to given value.

### HasIsEncoded

`func (o *SearchFilterBranch) HasIsEncoded() bool`

HasIsEncoded returns a boolean if a field has been set.

### GetIsFavorite

`func (o *SearchFilterBranch) GetIsFavorite() BoolFilter`

GetIsFavorite returns the IsFavorite field if non-nil, zero value otherwise.

### GetIsFavoriteOk

`func (o *SearchFilterBranch) GetIsFavoriteOk() (*BoolFilter, bool)`

GetIsFavoriteOk returns a tuple with the IsFavorite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsFavorite

`func (o *SearchFilterBranch) SetIsFavorite(v BoolFilter)`

SetIsFavorite sets IsFavorite field to given value.

### HasIsFavorite

`func (o *SearchFilterBranch) HasIsFavorite() bool`

HasIsFavorite returns a boolean if a field has been set.

### GetIsMotion

`func (o *SearchFilterBranch) GetIsMotion() BoolFilter`

GetIsMotion returns the IsMotion field if non-nil, zero value otherwise.

### GetIsMotionOk

`func (o *SearchFilterBranch) GetIsMotionOk() (*BoolFilter, bool)`

GetIsMotionOk returns a tuple with the IsMotion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsMotion

`func (o *SearchFilterBranch) SetIsMotion(v BoolFilter)`

SetIsMotion sets IsMotion field to given value.

### HasIsMotion

`func (o *SearchFilterBranch) HasIsMotion() bool`

HasIsMotion returns a boolean if a field has been set.

### GetIsOffline

`func (o *SearchFilterBranch) GetIsOffline() BoolFilter`

GetIsOffline returns the IsOffline field if non-nil, zero value otherwise.

### GetIsOfflineOk

`func (o *SearchFilterBranch) GetIsOfflineOk() (*BoolFilter, bool)`

GetIsOfflineOk returns a tuple with the IsOffline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsOffline

`func (o *SearchFilterBranch) SetIsOffline(v BoolFilter)`

SetIsOffline sets IsOffline field to given value.

### HasIsOffline

`func (o *SearchFilterBranch) HasIsOffline() bool`

HasIsOffline returns a boolean if a field has been set.

### GetLensModel

`func (o *SearchFilterBranch) GetLensModel() StringFilterNullable`

GetLensModel returns the LensModel field if non-nil, zero value otherwise.

### GetLensModelOk

`func (o *SearchFilterBranch) GetLensModelOk() (*StringFilterNullable, bool)`

GetLensModelOk returns a tuple with the LensModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLensModel

`func (o *SearchFilterBranch) SetLensModel(v StringFilterNullable)`

SetLensModel sets LensModel field to given value.

### HasLensModel

`func (o *SearchFilterBranch) HasLensModel() bool`

HasLensModel returns a boolean if a field has been set.

### GetLibraryId

`func (o *SearchFilterBranch) GetLibraryId() IdFilterNullable`

GetLibraryId returns the LibraryId field if non-nil, zero value otherwise.

### GetLibraryIdOk

`func (o *SearchFilterBranch) GetLibraryIdOk() (*IdFilterNullable, bool)`

GetLibraryIdOk returns a tuple with the LibraryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLibraryId

`func (o *SearchFilterBranch) SetLibraryId(v IdFilterNullable)`

SetLibraryId sets LibraryId field to given value.

### HasLibraryId

`func (o *SearchFilterBranch) HasLibraryId() bool`

HasLibraryId returns a boolean if a field has been set.

### GetMake

`func (o *SearchFilterBranch) GetMake() StringFilterNullable`

GetMake returns the Make field if non-nil, zero value otherwise.

### GetMakeOk

`func (o *SearchFilterBranch) GetMakeOk() (*StringFilterNullable, bool)`

GetMakeOk returns a tuple with the Make field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMake

`func (o *SearchFilterBranch) SetMake(v StringFilterNullable)`

SetMake sets Make field to given value.

### HasMake

`func (o *SearchFilterBranch) HasMake() bool`

HasMake returns a boolean if a field has been set.

### GetModel

`func (o *SearchFilterBranch) GetModel() StringFilterNullable`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *SearchFilterBranch) GetModelOk() (*StringFilterNullable, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *SearchFilterBranch) SetModel(v StringFilterNullable)`

SetModel sets Model field to given value.

### HasModel

`func (o *SearchFilterBranch) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetOcr

`func (o *SearchFilterBranch) GetOcr() StringSimilarityFilter`

GetOcr returns the Ocr field if non-nil, zero value otherwise.

### GetOcrOk

`func (o *SearchFilterBranch) GetOcrOk() (*StringSimilarityFilter, bool)`

GetOcrOk returns a tuple with the Ocr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOcr

`func (o *SearchFilterBranch) SetOcr(v StringSimilarityFilter)`

SetOcr sets Ocr field to given value.

### HasOcr

`func (o *SearchFilterBranch) HasOcr() bool`

HasOcr returns a boolean if a field has been set.

### GetOriginalFileName

`func (o *SearchFilterBranch) GetOriginalFileName() StringPatternFilter`

GetOriginalFileName returns the OriginalFileName field if non-nil, zero value otherwise.

### GetOriginalFileNameOk

`func (o *SearchFilterBranch) GetOriginalFileNameOk() (*StringPatternFilter, bool)`

GetOriginalFileNameOk returns a tuple with the OriginalFileName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalFileName

`func (o *SearchFilterBranch) SetOriginalFileName(v StringPatternFilter)`

SetOriginalFileName sets OriginalFileName field to given value.

### HasOriginalFileName

`func (o *SearchFilterBranch) HasOriginalFileName() bool`

HasOriginalFileName returns a boolean if a field has been set.

### GetOriginalPath

`func (o *SearchFilterBranch) GetOriginalPath() StringPatternFilter`

GetOriginalPath returns the OriginalPath field if non-nil, zero value otherwise.

### GetOriginalPathOk

`func (o *SearchFilterBranch) GetOriginalPathOk() (*StringPatternFilter, bool)`

GetOriginalPathOk returns a tuple with the OriginalPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalPath

`func (o *SearchFilterBranch) SetOriginalPath(v StringPatternFilter)`

SetOriginalPath sets OriginalPath field to given value.

### HasOriginalPath

`func (o *SearchFilterBranch) HasOriginalPath() bool`

HasOriginalPath returns a boolean if a field has been set.

### GetPersonIds

`func (o *SearchFilterBranch) GetPersonIds() IdsFilter`

GetPersonIds returns the PersonIds field if non-nil, zero value otherwise.

### GetPersonIdsOk

`func (o *SearchFilterBranch) GetPersonIdsOk() (*IdsFilter, bool)`

GetPersonIdsOk returns a tuple with the PersonIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonIds

`func (o *SearchFilterBranch) SetPersonIds(v IdsFilter)`

SetPersonIds sets PersonIds field to given value.

### HasPersonIds

`func (o *SearchFilterBranch) HasPersonIds() bool`

HasPersonIds returns a boolean if a field has been set.

### GetRating

`func (o *SearchFilterBranch) GetRating() NumberFilterNullable`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *SearchFilterBranch) GetRatingOk() (*NumberFilterNullable, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *SearchFilterBranch) SetRating(v NumberFilterNullable)`

SetRating sets Rating field to given value.

### HasRating

`func (o *SearchFilterBranch) HasRating() bool`

HasRating returns a boolean if a field has been set.

### GetState

`func (o *SearchFilterBranch) GetState() StringFilterNullable`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *SearchFilterBranch) GetStateOk() (*StringFilterNullable, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *SearchFilterBranch) SetState(v StringFilterNullable)`

SetState sets State field to given value.

### HasState

`func (o *SearchFilterBranch) HasState() bool`

HasState returns a boolean if a field has been set.

### GetTagIds

`func (o *SearchFilterBranch) GetTagIds() IdsFilter`

GetTagIds returns the TagIds field if non-nil, zero value otherwise.

### GetTagIdsOk

`func (o *SearchFilterBranch) GetTagIdsOk() (*IdsFilter, bool)`

GetTagIdsOk returns a tuple with the TagIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagIds

`func (o *SearchFilterBranch) SetTagIds(v IdsFilter)`

SetTagIds sets TagIds field to given value.

### HasTagIds

`func (o *SearchFilterBranch) HasTagIds() bool`

HasTagIds returns a boolean if a field has been set.

### GetTakenAt

`func (o *SearchFilterBranch) GetTakenAt() DateFilter`

GetTakenAt returns the TakenAt field if non-nil, zero value otherwise.

### GetTakenAtOk

`func (o *SearchFilterBranch) GetTakenAtOk() (*DateFilter, bool)`

GetTakenAtOk returns a tuple with the TakenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTakenAt

`func (o *SearchFilterBranch) SetTakenAt(v DateFilter)`

SetTakenAt sets TakenAt field to given value.

### HasTakenAt

`func (o *SearchFilterBranch) HasTakenAt() bool`

HasTakenAt returns a boolean if a field has been set.

### GetTrashedAt

`func (o *SearchFilterBranch) GetTrashedAt() DateFilterNullable`

GetTrashedAt returns the TrashedAt field if non-nil, zero value otherwise.

### GetTrashedAtOk

`func (o *SearchFilterBranch) GetTrashedAtOk() (*DateFilterNullable, bool)`

GetTrashedAtOk returns a tuple with the TrashedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrashedAt

`func (o *SearchFilterBranch) SetTrashedAt(v DateFilterNullable)`

SetTrashedAt sets TrashedAt field to given value.

### HasTrashedAt

`func (o *SearchFilterBranch) HasTrashedAt() bool`

HasTrashedAt returns a boolean if a field has been set.

### GetType

`func (o *SearchFilterBranch) GetType() EnumFilterAssetType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SearchFilterBranch) GetTypeOk() (*EnumFilterAssetType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SearchFilterBranch) SetType(v EnumFilterAssetType)`

SetType sets Type field to given value.

### HasType

`func (o *SearchFilterBranch) HasType() bool`

HasType returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *SearchFilterBranch) GetUpdatedAt() DateFilter`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *SearchFilterBranch) GetUpdatedAtOk() (*DateFilter, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *SearchFilterBranch) SetUpdatedAt(v DateFilter)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *SearchFilterBranch) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetVisibility

`func (o *SearchFilterBranch) GetVisibility() EnumFilterAssetVisibility`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *SearchFilterBranch) GetVisibilityOk() (*EnumFilterAssetVisibility, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *SearchFilterBranch) SetVisibility(v EnumFilterAssetVisibility)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *SearchFilterBranch) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


