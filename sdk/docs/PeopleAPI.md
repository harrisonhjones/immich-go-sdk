# \PeopleAPI

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreatePerson**](PeopleAPI.md#CreatePerson) | **Post** /people | Create a person
[**DeletePeople**](PeopleAPI.md#DeletePeople) | **Delete** /people | Delete people
[**DeletePerson**](PeopleAPI.md#DeletePerson) | **Delete** /people/{id} | Delete person
[**GetAllPeople**](PeopleAPI.md#GetAllPeople) | **Get** /people | Get all people
[**GetPerson**](PeopleAPI.md#GetPerson) | **Get** /people/{id} | Get a person
[**GetPersonStatistics**](PeopleAPI.md#GetPersonStatistics) | **Get** /people/{id}/statistics | Get person statistics
[**GetPersonThumbnail**](PeopleAPI.md#GetPersonThumbnail) | **Get** /people/{id}/thumbnail | Get person thumbnail
[**GetUsersForPeople**](PeopleAPI.md#GetUsersForPeople) | **Get** /people/users | Get people access
[**MergePeople**](PeopleAPI.md#MergePeople) | **Post** /people/merge | Merge people
[**MergePersonLegacy**](PeopleAPI.md#MergePersonLegacy) | **Post** /people/{id}/merge | Merge people
[**ReassignFaces**](PeopleAPI.md#ReassignFaces) | **Put** /people/{id}/reassign | Reassign faces
[**RemoveUsersFromPeople**](PeopleAPI.md#RemoveUsersFromPeople) | **Delete** /people/users | Remove users from people
[**UpdatePeople**](PeopleAPI.md#UpdatePeople) | **Put** /people | Update people
[**UpdatePerson**](PeopleAPI.md#UpdatePerson) | **Patch** /people/{id} | Update person
[**UpsertPeopleUsers**](PeopleAPI.md#UpsertPeopleUsers) | **Put** /people/users | Upsert user access



## CreatePerson

> PersonResponseDto CreatePerson(ctx).PersonCreateDto(personCreateDto).Execute()

Create a person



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
	personCreateDto := *openapiclient.NewPersonCreateDto() // PersonCreateDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PeopleAPI.CreatePerson(context.Background()).PersonCreateDto(personCreateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.CreatePerson``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePerson`: PersonResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.CreatePerson`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePersonRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **personCreateDto** | [**PersonCreateDto**](PersonCreateDto.md) |  | 

### Return type

[**PersonResponseDto**](PersonResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeletePeople

> DeletePeople(ctx).PeopleDeleteDto(peopleDeleteDto).Execute()

Delete people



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
	peopleDeleteDto := *openapiclient.NewPeopleDeleteDto([]string{"Ids_example"}) // PeopleDeleteDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.PeopleAPI.DeletePeople(context.Background()).PeopleDeleteDto(peopleDeleteDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.DeletePeople``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDeletePeopleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **peopleDeleteDto** | [**PeopleDeleteDto**](PeopleDeleteDto.md) |  | 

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


## DeletePerson

> DeletePerson(ctx, id).PersonDeleteDto(personDeleteDto).Execute()

Delete person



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
	personDeleteDto := *openapiclient.NewPersonDeleteDto() // PersonDeleteDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.PeopleAPI.DeletePerson(context.Background(), id).PersonDeleteDto(personDeleteDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.DeletePerson``: %v\n", err)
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

Other parameters are passed through a pointer to a apiDeletePersonRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **personDeleteDto** | [**PersonDeleteDto**](PersonDeleteDto.md) |  | 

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


## GetAllPeople

> PeopleResponseDto GetAllPeople(ctx).ClosestAssetId(closestAssetId).ClosestPersonId(closestPersonId).IsFavorite(isFavorite).IsHidden(isHidden).Name(name).Page(page).SharedById(sharedById).SharedWithId(sharedWithId).Size(size).WithHidden(withHidden).Execute()

Get all people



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
	closestAssetId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Closest asset ID for similarity search (optional)
	closestPersonId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Closest person ID for similarity search (optional)
	isFavorite := true // bool | Filter by favorite status (optional)
	isHidden := true // bool | Filter by hidden status (optional)
	name := "name_example" // string | Filter by person name (optional)
	page := int64(789) // int64 | Page number for pagination (optional) (default to 1)
	sharedById := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only include people to which the user gave access (optional)
	sharedWithId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only include people to which the user was given access (optional)
	size := int32(56) // int32 | Number of items per page (optional) (default to 500)
	withHidden := true // bool | Include hidden people (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PeopleAPI.GetAllPeople(context.Background()).ClosestAssetId(closestAssetId).ClosestPersonId(closestPersonId).IsFavorite(isFavorite).IsHidden(isHidden).Name(name).Page(page).SharedById(sharedById).SharedWithId(sharedWithId).Size(size).WithHidden(withHidden).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.GetAllPeople``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllPeople`: PeopleResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.GetAllPeople`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAllPeopleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **closestAssetId** | **string** | Closest asset ID for similarity search | 
 **closestPersonId** | **string** | Closest person ID for similarity search | 
 **isFavorite** | **bool** | Filter by favorite status | 
 **isHidden** | **bool** | Filter by hidden status | 
 **name** | **string** | Filter by person name | 
 **page** | **int64** | Page number for pagination | [default to 1]
 **sharedById** | **string** | Only include people to which the user gave access | 
 **sharedWithId** | **string** | Only include people to which the user was given access | 
 **size** | **int32** | Number of items per page | [default to 500]
 **withHidden** | **bool** | Include hidden people | 

### Return type

[**PeopleResponseDto**](PeopleResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPerson

> PersonResponseDto GetPerson(ctx, id).Execute()

Get a person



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
	resp, r, err := apiClient.PeopleAPI.GetPerson(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.GetPerson``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPerson`: PersonResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.GetPerson`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPersonRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PersonResponseDto**](PersonResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPersonStatistics

> PersonStatisticsResponseDto GetPersonStatistics(ctx, id).Execute()

Get person statistics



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
	resp, r, err := apiClient.PeopleAPI.GetPersonStatistics(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.GetPersonStatistics``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPersonStatistics`: PersonStatisticsResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.GetPersonStatistics`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPersonStatisticsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PersonStatisticsResponseDto**](PersonStatisticsResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPersonThumbnail

> *os.File GetPersonThumbnail(ctx, id).Execute()

Get person thumbnail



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
	resp, r, err := apiClient.PeopleAPI.GetPersonThumbnail(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.GetPersonThumbnail``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPersonThumbnail`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.GetPersonThumbnail`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPersonThumbnailRequest struct via the builder pattern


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


## GetUsersForPeople

> []PersonUsersResponseDtoInner GetUsersForPeople(ctx).Direction(direction).PersonId(personId).Role(role).SharedById(sharedById).SharedWithId(sharedWithId).Execute()

Get people access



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
	direction := openapiclient.SharingDirection("shared-by") // SharingDirection |  (optional)
	personId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Person ID (optional)
	role := openapiclient.PersonUserRole("read") // PersonUserRole | Role of user (optional)
	sharedById := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | User ID of the user that gave access (optional)
	sharedWithId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | User ID of the user that was given access (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PeopleAPI.GetUsersForPeople(context.Background()).Direction(direction).PersonId(personId).Role(role).SharedById(sharedById).SharedWithId(sharedWithId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.GetUsersForPeople``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUsersForPeople`: []PersonUsersResponseDtoInner
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.GetUsersForPeople`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUsersForPeopleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **direction** | [**SharingDirection**](SharingDirection.md) |  | 
 **personId** | **string** | Person ID | 
 **role** | [**PersonUserRole**](PersonUserRole.md) | Role of user | 
 **sharedById** | **string** | User ID of the user that gave access | 
 **sharedWithId** | **string** | User ID of the user that was given access | 

### Return type

[**[]PersonUsersResponseDtoInner**](PersonUsersResponseDtoInner.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## MergePeople

> []BulkIdResponseDto MergePeople(ctx).MergePersonDto(mergePersonDto).Execute()

Merge people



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
	mergePersonDto := *openapiclient.NewMergePersonDto([]string{"Ids_example"}) // MergePersonDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PeopleAPI.MergePeople(context.Background()).MergePersonDto(mergePersonDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.MergePeople``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `MergePeople`: []BulkIdResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.MergePeople`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiMergePeopleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mergePersonDto** | [**MergePersonDto**](MergePersonDto.md) |  | 

### Return type

[**[]BulkIdResponseDto**](BulkIdResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## MergePersonLegacy

> []BulkIdResponseDto MergePersonLegacy(ctx, id).MergePersonDto(mergePersonDto).Execute()

Merge people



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
	mergePersonDto := *openapiclient.NewMergePersonDto([]string{"Ids_example"}) // MergePersonDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PeopleAPI.MergePersonLegacy(context.Background(), id).MergePersonDto(mergePersonDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.MergePersonLegacy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `MergePersonLegacy`: []BulkIdResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.MergePersonLegacy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiMergePersonLegacyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **mergePersonDto** | [**MergePersonDto**](MergePersonDto.md) |  | 

### Return type

[**[]BulkIdResponseDto**](BulkIdResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReassignFaces

> []PersonResponseDto ReassignFaces(ctx, id).AssetFaceUpdateDto(assetFaceUpdateDto).Execute()

Reassign faces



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
	assetFaceUpdateDto := *openapiclient.NewAssetFaceUpdateDto([]openapiclient.AssetFaceUpdateItem{*openapiclient.NewAssetFaceUpdateItem("AssetId_example", "PersonId_example")}) // AssetFaceUpdateDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PeopleAPI.ReassignFaces(context.Background(), id).AssetFaceUpdateDto(assetFaceUpdateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.ReassignFaces``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReassignFaces`: []PersonResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.ReassignFaces`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReassignFacesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **assetFaceUpdateDto** | [**AssetFaceUpdateDto**](AssetFaceUpdateDto.md) |  | 

### Return type

[**[]PersonResponseDto**](PersonResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemoveUsersFromPeople

> RemoveUsersFromPeople(ctx).PersonUsersDeleteDtoInner(personUsersDeleteDtoInner).Execute()

Remove users from people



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
	personUsersDeleteDtoInner := []openapiclient.PersonUsersDeleteDtoInner{*openapiclient.NewPersonUsersDeleteDtoInner("PersonId_example", "SharedWithId_example")} // []PersonUsersDeleteDtoInner | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.PeopleAPI.RemoveUsersFromPeople(context.Background()).PersonUsersDeleteDtoInner(personUsersDeleteDtoInner).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.RemoveUsersFromPeople``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiRemoveUsersFromPeopleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **personUsersDeleteDtoInner** | [**[]PersonUsersDeleteDtoInner**](PersonUsersDeleteDtoInner.md) |  | 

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


## UpdatePeople

> []BulkIdResponseDto UpdatePeople(ctx).PeopleUpdateDto(peopleUpdateDto).Execute()

Update people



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
	peopleUpdateDto := *openapiclient.NewPeopleUpdateDto([]openapiclient.PeopleUpdateItem{*openapiclient.NewPeopleUpdateItem("Id_example")}) // PeopleUpdateDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PeopleAPI.UpdatePeople(context.Background()).PeopleUpdateDto(peopleUpdateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.UpdatePeople``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePeople`: []BulkIdResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.UpdatePeople`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePeopleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **peopleUpdateDto** | [**PeopleUpdateDto**](PeopleUpdateDto.md) |  | 

### Return type

[**[]BulkIdResponseDto**](BulkIdResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePerson

> PersonResponseDto UpdatePerson(ctx, id).PersonUpdateDto(personUpdateDto).Execute()

Update person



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
	personUpdateDto := *openapiclient.NewPersonUpdateDto() // PersonUpdateDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PeopleAPI.UpdatePerson(context.Background(), id).PersonUpdateDto(personUpdateDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.UpdatePerson``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePerson`: PersonResponseDto
	fmt.Fprintf(os.Stdout, "Response from `PeopleAPI.UpdatePerson`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePersonRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **personUpdateDto** | [**PersonUpdateDto**](PersonUpdateDto.md) |  | 

### Return type

[**PersonResponseDto**](PersonResponseDto.md)

### Authorization

[cookie](../README.md#cookie), [api_key](../README.md#api_key), [bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpsertPeopleUsers

> UpsertPeopleUsers(ctx).PeopleUsersUpsertDto(peopleUsersUpsertDto).Execute()

Upsert user access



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
	peopleUsersUpsertDto := *openapiclient.NewPeopleUsersUpsertDto(openapiclient.PersonUserRole("read"), []string{"SharedWithIds_example"}) // PeopleUsersUpsertDto | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.PeopleAPI.UpsertPeopleUsers(context.Background()).PeopleUsersUpsertDto(peopleUsersUpsertDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PeopleAPI.UpsertPeopleUsers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpsertPeopleUsersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **peopleUsersUpsertDto** | [**PeopleUsersUpsertDto**](PeopleUsersUpsertDto.md) |  | 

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

