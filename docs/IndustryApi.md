# \IndustryApi

All URIs are relative to *https://esi.evetech.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetCharactersCharacterIdIndustryJobs**](IndustryApi.md#GetCharactersCharacterIdIndustryJobs) | **Get** /characters/{character_id}/industry/jobs | List character industry jobs
[**GetCharactersCharacterIdMining**](IndustryApi.md#GetCharactersCharacterIdMining) | **Get** /characters/{character_id}/mining | Character mining ledger
[**GetCorporationCorporationIdMiningExtractions**](IndustryApi.md#GetCorporationCorporationIdMiningExtractions) | **Get** /corporation/{corporation_id}/mining/extractions | Moon extraction timers
[**GetCorporationCorporationIdMiningObservers**](IndustryApi.md#GetCorporationCorporationIdMiningObservers) | **Get** /corporation/{corporation_id}/mining/observers | Corporation mining observers
[**GetCorporationCorporationIdMiningObserversObserverId**](IndustryApi.md#GetCorporationCorporationIdMiningObserversObserverId) | **Get** /corporation/{corporation_id}/mining/observers/{observer_id} | Observed corporation mining
[**GetCorporationsCorporationIdIndustryJobs**](IndustryApi.md#GetCorporationsCorporationIdIndustryJobs) | **Get** /corporations/{corporation_id}/industry/jobs | List corporation industry jobs
[**GetIndustryFacilities**](IndustryApi.md#GetIndustryFacilities) | **Get** /industry/facilities | List industry facilities
[**GetIndustrySystems**](IndustryApi.md#GetIndustrySystems) | **Get** /industry/systems | List solar system cost indices



## GetCharactersCharacterIdIndustryJobs

> []CharactersCharacterIdIndustryJobsGetInner GetCharactersCharacterIdIndustryJobs(ctx, characterId).XCompatibilityDate(xCompatibilityDate).IncludeCompleted(includeCompleted).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

List character industry jobs



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "github.com/ErikKalkoken/goesi2"
)

func main() {
    characterId := int64(789) // int64 | The ID of the character
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    includeCompleted := true // bool |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IndustryApi.GetCharactersCharacterIdIndustryJobs(context.Background(), characterId).XCompatibilityDate(xCompatibilityDate).IncludeCompleted(includeCompleted).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IndustryApi.GetCharactersCharacterIdIndustryJobs``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCharactersCharacterIdIndustryJobs`: []CharactersCharacterIdIndustryJobsGetInner
    fmt.Fprintf(os.Stdout, "Response from `IndustryApi.GetCharactersCharacterIdIndustryJobs`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**characterId** | **int64** | The ID of the character | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCharactersCharacterIdIndustryJobsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **includeCompleted** | **bool** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CharactersCharacterIdIndustryJobsGetInner**](CharactersCharacterIdIndustryJobsGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCharactersCharacterIdMining

> []CharactersCharacterIdMiningGetInner GetCharactersCharacterIdMining(ctx, characterId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Character mining ledger



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "github.com/ErikKalkoken/goesi2"
)

func main() {
    characterId := int64(789) // int64 | The ID of the character
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    page := int32(56) // int32 |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IndustryApi.GetCharactersCharacterIdMining(context.Background(), characterId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IndustryApi.GetCharactersCharacterIdMining``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCharactersCharacterIdMining`: []CharactersCharacterIdMiningGetInner
    fmt.Fprintf(os.Stdout, "Response from `IndustryApi.GetCharactersCharacterIdMining`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**characterId** | **int64** | The ID of the character | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCharactersCharacterIdMiningRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CharactersCharacterIdMiningGetInner**](CharactersCharacterIdMiningGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationCorporationIdMiningExtractions

> []CorporationCorporationIdMiningExtractionsGetInner GetCorporationCorporationIdMiningExtractions(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Moon extraction timers



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "github.com/ErikKalkoken/goesi2"
)

func main() {
    corporationId := int64(789) // int64 | The ID of the corporation
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    page := int32(56) // int32 |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IndustryApi.GetCorporationCorporationIdMiningExtractions(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IndustryApi.GetCorporationCorporationIdMiningExtractions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationCorporationIdMiningExtractions`: []CorporationCorporationIdMiningExtractionsGetInner
    fmt.Fprintf(os.Stdout, "Response from `IndustryApi.GetCorporationCorporationIdMiningExtractions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationCorporationIdMiningExtractionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationCorporationIdMiningExtractionsGetInner**](CorporationCorporationIdMiningExtractionsGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationCorporationIdMiningObservers

> []CorporationCorporationIdMiningObserversGetInner GetCorporationCorporationIdMiningObservers(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Corporation mining observers



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "github.com/ErikKalkoken/goesi2"
)

func main() {
    corporationId := int64(789) // int64 | The ID of the corporation
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    page := int32(56) // int32 |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IndustryApi.GetCorporationCorporationIdMiningObservers(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IndustryApi.GetCorporationCorporationIdMiningObservers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationCorporationIdMiningObservers`: []CorporationCorporationIdMiningObserversGetInner
    fmt.Fprintf(os.Stdout, "Response from `IndustryApi.GetCorporationCorporationIdMiningObservers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationCorporationIdMiningObserversRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationCorporationIdMiningObserversGetInner**](CorporationCorporationIdMiningObserversGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationCorporationIdMiningObserversObserverId

> []CorporationCorporationIdMiningObserversObserverIdGetInner GetCorporationCorporationIdMiningObserversObserverId(ctx, corporationId, observerId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Observed corporation mining



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "github.com/ErikKalkoken/goesi2"
)

func main() {
    corporationId := int64(789) // int64 | The ID of the corporation
    observerId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    page := int32(56) // int32 |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IndustryApi.GetCorporationCorporationIdMiningObserversObserverId(context.Background(), corporationId, observerId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IndustryApi.GetCorporationCorporationIdMiningObserversObserverId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationCorporationIdMiningObserversObserverId`: []CorporationCorporationIdMiningObserversObserverIdGetInner
    fmt.Fprintf(os.Stdout, "Response from `IndustryApi.GetCorporationCorporationIdMiningObserversObserverId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 
**observerId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationCorporationIdMiningObserversObserverIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationCorporationIdMiningObserversObserverIdGetInner**](CorporationCorporationIdMiningObserversObserverIdGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdIndustryJobs

> []CorporationsCorporationIdIndustryJobsGetInner GetCorporationsCorporationIdIndustryJobs(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).IncludeCompleted(includeCompleted).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

List corporation industry jobs



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "github.com/ErikKalkoken/goesi2"
)

func main() {
    corporationId := int64(789) // int64 | The ID of the corporation
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    includeCompleted := true // bool |  (optional) (default to false)
    page := int32(56) // int32 |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IndustryApi.GetCorporationsCorporationIdIndustryJobs(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).IncludeCompleted(includeCompleted).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IndustryApi.GetCorporationsCorporationIdIndustryJobs``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdIndustryJobs`: []CorporationsCorporationIdIndustryJobsGetInner
    fmt.Fprintf(os.Stdout, "Response from `IndustryApi.GetCorporationsCorporationIdIndustryJobs`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdIndustryJobsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **includeCompleted** | **bool** |  | [default to false]
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdIndustryJobsGetInner**](CorporationsCorporationIdIndustryJobsGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIndustryFacilities

> []IndustryFacilitiesGetInner GetIndustryFacilities(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

List industry facilities



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "github.com/ErikKalkoken/goesi2"
)

func main() {
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IndustryApi.GetIndustryFacilities(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IndustryApi.GetIndustryFacilities``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetIndustryFacilities`: []IndustryFacilitiesGetInner
    fmt.Fprintf(os.Stdout, "Response from `IndustryApi.GetIndustryFacilities`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetIndustryFacilitiesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]IndustryFacilitiesGetInner**](IndustryFacilitiesGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIndustrySystems

> []IndustrySystemsGetInner GetIndustrySystems(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

List solar system cost indices



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "github.com/ErikKalkoken/goesi2"
)

func main() {
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IndustryApi.GetIndustrySystems(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IndustryApi.GetIndustrySystems``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetIndustrySystems`: []IndustrySystemsGetInner
    fmt.Fprintf(os.Stdout, "Response from `IndustryApi.GetIndustrySystems`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetIndustrySystemsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]IndustrySystemsGetInner**](IndustrySystemsGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

