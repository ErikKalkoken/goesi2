# \UniverseApi

All URIs are relative to *https://esi.evetech.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetUniverseAncestries**](UniverseApi.md#GetUniverseAncestries) | **Get** /universe/ancestries | Get ancestries
[**GetUniverseAsteroidBeltsAsteroidBeltId**](UniverseApi.md#GetUniverseAsteroidBeltsAsteroidBeltId) | **Get** /universe/asteroid_belts/{asteroid_belt_id} | Get asteroid belt information
[**GetUniverseBloodlines**](UniverseApi.md#GetUniverseBloodlines) | **Get** /universe/bloodlines | Get bloodlines
[**GetUniverseCategories**](UniverseApi.md#GetUniverseCategories) | **Get** /universe/categories | Get item categories
[**GetUniverseCategoriesCategoryId**](UniverseApi.md#GetUniverseCategoriesCategoryId) | **Get** /universe/categories/{category_id} | Get item category information
[**GetUniverseConstellations**](UniverseApi.md#GetUniverseConstellations) | **Get** /universe/constellations | Get constellations
[**GetUniverseConstellationsConstellationId**](UniverseApi.md#GetUniverseConstellationsConstellationId) | **Get** /universe/constellations/{constellation_id} | Get constellation information
[**GetUniverseFactions**](UniverseApi.md#GetUniverseFactions) | **Get** /universe/factions | Get factions
[**GetUniverseGraphics**](UniverseApi.md#GetUniverseGraphics) | **Get** /universe/graphics | Get graphics
[**GetUniverseGraphicsGraphicId**](UniverseApi.md#GetUniverseGraphicsGraphicId) | **Get** /universe/graphics/{graphic_id} | Get graphic information
[**GetUniverseGroups**](UniverseApi.md#GetUniverseGroups) | **Get** /universe/groups | Get item groups
[**GetUniverseGroupsGroupId**](UniverseApi.md#GetUniverseGroupsGroupId) | **Get** /universe/groups/{group_id} | Get item group information
[**GetUniverseMoonsMoonId**](UniverseApi.md#GetUniverseMoonsMoonId) | **Get** /universe/moons/{moon_id} | Get moon information
[**GetUniversePlanetsPlanetId**](UniverseApi.md#GetUniversePlanetsPlanetId) | **Get** /universe/planets/{planet_id} | Get planet information
[**GetUniverseRaces**](UniverseApi.md#GetUniverseRaces) | **Get** /universe/races | Get character races
[**GetUniverseRegions**](UniverseApi.md#GetUniverseRegions) | **Get** /universe/regions | Get regions
[**GetUniverseRegionsRegionId**](UniverseApi.md#GetUniverseRegionsRegionId) | **Get** /universe/regions/{region_id} | Get region information
[**GetUniverseStargatesStargateId**](UniverseApi.md#GetUniverseStargatesStargateId) | **Get** /universe/stargates/{stargate_id} | Get stargate information
[**GetUniverseStarsStarId**](UniverseApi.md#GetUniverseStarsStarId) | **Get** /universe/stars/{star_id} | Get star information
[**GetUniverseStationsStationId**](UniverseApi.md#GetUniverseStationsStationId) | **Get** /universe/stations/{station_id} | Get station information
[**GetUniverseStructures**](UniverseApi.md#GetUniverseStructures) | **Get** /universe/structures | List all public structures
[**GetUniverseStructuresStructureId**](UniverseApi.md#GetUniverseStructuresStructureId) | **Get** /universe/structures/{structure_id} | Get structure information
[**GetUniverseSystemJumps**](UniverseApi.md#GetUniverseSystemJumps) | **Get** /universe/system_jumps | Get system jumps
[**GetUniverseSystemKills**](UniverseApi.md#GetUniverseSystemKills) | **Get** /universe/system_kills | Get system kills
[**GetUniverseSystems**](UniverseApi.md#GetUniverseSystems) | **Get** /universe/systems | Get solar systems
[**GetUniverseSystemsSystemId**](UniverseApi.md#GetUniverseSystemsSystemId) | **Get** /universe/systems/{system_id} | Get solar system information
[**GetUniverseTypes**](UniverseApi.md#GetUniverseTypes) | **Get** /universe/types | Get types
[**GetUniverseTypesTypeId**](UniverseApi.md#GetUniverseTypesTypeId) | **Get** /universe/types/{type_id} | Get type information
[**PostUniverseIds**](UniverseApi.md#PostUniverseIds) | **Post** /universe/ids | Bulk names to IDs
[**PostUniverseNames**](UniverseApi.md#PostUniverseNames) | **Post** /universe/names | Get names and categories for a set of IDs



## GetUniverseAncestries

> []UniverseAncestriesGetInner GetUniverseAncestries(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get ancestries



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
    resp, r, err := apiClient.UniverseApi.GetUniverseAncestries(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseAncestries``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseAncestries`: []UniverseAncestriesGetInner
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseAncestries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseAncestriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]UniverseAncestriesGetInner**](UniverseAncestriesGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseAsteroidBeltsAsteroidBeltId

> UniverseAsteroidBeltsAsteroidBeltIdGet GetUniverseAsteroidBeltsAsteroidBeltId(ctx, asteroidBeltId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get asteroid belt information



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
    asteroidBeltId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseAsteroidBeltsAsteroidBeltId(context.Background(), asteroidBeltId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseAsteroidBeltsAsteroidBeltId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseAsteroidBeltsAsteroidBeltId`: UniverseAsteroidBeltsAsteroidBeltIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseAsteroidBeltsAsteroidBeltId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**asteroidBeltId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseAsteroidBeltsAsteroidBeltIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseAsteroidBeltsAsteroidBeltIdGet**](UniverseAsteroidBeltsAsteroidBeltIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseBloodlines

> []UniverseBloodlinesGetInner GetUniverseBloodlines(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get bloodlines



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
    resp, r, err := apiClient.UniverseApi.GetUniverseBloodlines(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseBloodlines``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseBloodlines`: []UniverseBloodlinesGetInner
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseBloodlines`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseBloodlinesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]UniverseBloodlinesGetInner**](UniverseBloodlinesGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseCategories

> []int64 GetUniverseCategories(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get item categories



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
    resp, r, err := apiClient.UniverseApi.GetUniverseCategories(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseCategories``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseCategories`: []int64
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseCategories`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseCategoriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseCategoriesCategoryId

> UniverseCategoriesCategoryIdGet GetUniverseCategoriesCategoryId(ctx, categoryId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get item category information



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
    categoryId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseCategoriesCategoryId(context.Background(), categoryId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseCategoriesCategoryId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseCategoriesCategoryId`: UniverseCategoriesCategoryIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseCategoriesCategoryId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**categoryId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseCategoriesCategoryIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseCategoriesCategoryIdGet**](UniverseCategoriesCategoryIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseConstellations

> []int64 GetUniverseConstellations(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get constellations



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
    resp, r, err := apiClient.UniverseApi.GetUniverseConstellations(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseConstellations``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseConstellations`: []int64
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseConstellations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseConstellationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseConstellationsConstellationId

> UniverseConstellationsConstellationIdGet GetUniverseConstellationsConstellationId(ctx, constellationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get constellation information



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
    constellationId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseConstellationsConstellationId(context.Background(), constellationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseConstellationsConstellationId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseConstellationsConstellationId`: UniverseConstellationsConstellationIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseConstellationsConstellationId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**constellationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseConstellationsConstellationIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseConstellationsConstellationIdGet**](UniverseConstellationsConstellationIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseFactions

> []UniverseFactionsGetInner GetUniverseFactions(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get factions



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
    resp, r, err := apiClient.UniverseApi.GetUniverseFactions(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseFactions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseFactions`: []UniverseFactionsGetInner
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseFactions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseFactionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]UniverseFactionsGetInner**](UniverseFactionsGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseGraphics

> []int64 GetUniverseGraphics(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get graphics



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
    resp, r, err := apiClient.UniverseApi.GetUniverseGraphics(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseGraphics``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseGraphics`: []int64
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseGraphics`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseGraphicsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseGraphicsGraphicId

> UniverseGraphicsGraphicIdGet GetUniverseGraphicsGraphicId(ctx, graphicId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get graphic information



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
    graphicId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseGraphicsGraphicId(context.Background(), graphicId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseGraphicsGraphicId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseGraphicsGraphicId`: UniverseGraphicsGraphicIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseGraphicsGraphicId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**graphicId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseGraphicsGraphicIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseGraphicsGraphicIdGet**](UniverseGraphicsGraphicIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseGroups

> []int64 GetUniverseGroups(ctx).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get item groups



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
    page := int32(56) // int32 |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseGroups(context.Background()).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseGroups``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseGroups`: []int64
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseGroups`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseGroupsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseGroupsGroupId

> UniverseGroupsGroupIdGet GetUniverseGroupsGroupId(ctx, groupId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get item group information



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
    groupId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseGroupsGroupId(context.Background(), groupId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseGroupsGroupId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseGroupsGroupId`: UniverseGroupsGroupIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseGroupsGroupId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**groupId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseGroupsGroupIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseGroupsGroupIdGet**](UniverseGroupsGroupIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseMoonsMoonId

> UniverseMoonsMoonIdGet GetUniverseMoonsMoonId(ctx, moonId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get moon information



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
    moonId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseMoonsMoonId(context.Background(), moonId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseMoonsMoonId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseMoonsMoonId`: UniverseMoonsMoonIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseMoonsMoonId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**moonId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseMoonsMoonIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseMoonsMoonIdGet**](UniverseMoonsMoonIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniversePlanetsPlanetId

> UniversePlanetsPlanetIdGet GetUniversePlanetsPlanetId(ctx, planetId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get planet information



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
    planetId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniversePlanetsPlanetId(context.Background(), planetId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniversePlanetsPlanetId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniversePlanetsPlanetId`: UniversePlanetsPlanetIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniversePlanetsPlanetId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**planetId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniversePlanetsPlanetIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniversePlanetsPlanetIdGet**](UniversePlanetsPlanetIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseRaces

> []UniverseRacesGetInner GetUniverseRaces(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get character races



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
    resp, r, err := apiClient.UniverseApi.GetUniverseRaces(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseRaces``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseRaces`: []UniverseRacesGetInner
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseRaces`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseRacesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]UniverseRacesGetInner**](UniverseRacesGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseRegions

> []int64 GetUniverseRegions(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get regions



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
    resp, r, err := apiClient.UniverseApi.GetUniverseRegions(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseRegions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseRegions`: []int64
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseRegions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseRegionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseRegionsRegionId

> UniverseRegionsRegionIdGet GetUniverseRegionsRegionId(ctx, regionId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get region information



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
    regionId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseRegionsRegionId(context.Background(), regionId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseRegionsRegionId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseRegionsRegionId`: UniverseRegionsRegionIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseRegionsRegionId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**regionId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseRegionsRegionIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseRegionsRegionIdGet**](UniverseRegionsRegionIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseStargatesStargateId

> UniverseStargatesStargateIdGet GetUniverseStargatesStargateId(ctx, stargateId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get stargate information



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
    stargateId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseStargatesStargateId(context.Background(), stargateId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseStargatesStargateId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseStargatesStargateId`: UniverseStargatesStargateIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseStargatesStargateId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**stargateId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseStargatesStargateIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseStargatesStargateIdGet**](UniverseStargatesStargateIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseStarsStarId

> UniverseStarsStarIdGet GetUniverseStarsStarId(ctx, starId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get star information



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
    starId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseStarsStarId(context.Background(), starId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseStarsStarId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseStarsStarId`: UniverseStarsStarIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseStarsStarId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**starId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseStarsStarIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseStarsStarIdGet**](UniverseStarsStarIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseStationsStationId

> UniverseStationsStationIdGet GetUniverseStationsStationId(ctx, stationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get station information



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
    stationId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseStationsStationId(context.Background(), stationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseStationsStationId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseStationsStationId`: UniverseStationsStationIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseStationsStationId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**stationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseStationsStationIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseStationsStationIdGet**](UniverseStationsStationIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseStructures

> []int64 GetUniverseStructures(ctx).XCompatibilityDate(xCompatibilityDate).Filter(filter).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

List all public structures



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
    filter := "filter_example" // string |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseStructures(context.Background()).XCompatibilityDate(xCompatibilityDate).Filter(filter).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseStructures``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseStructures`: []int64
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseStructures`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseStructuresRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **filter** | **string** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseStructuresStructureId

> UniverseStructuresStructureIdGet GetUniverseStructuresStructureId(ctx, structureId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get structure information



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
    structureId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseStructuresStructureId(context.Background(), structureId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseStructuresStructureId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseStructuresStructureId`: UniverseStructuresStructureIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseStructuresStructureId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**structureId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseStructuresStructureIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseStructuresStructureIdGet**](UniverseStructuresStructureIdGet.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseSystemJumps

> []UniverseSystemJumpsGetInner GetUniverseSystemJumps(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get system jumps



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
    resp, r, err := apiClient.UniverseApi.GetUniverseSystemJumps(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseSystemJumps``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseSystemJumps`: []UniverseSystemJumpsGetInner
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseSystemJumps`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseSystemJumpsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]UniverseSystemJumpsGetInner**](UniverseSystemJumpsGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseSystemKills

> []UniverseSystemKillsGetInner GetUniverseSystemKills(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get system kills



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
    resp, r, err := apiClient.UniverseApi.GetUniverseSystemKills(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseSystemKills``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseSystemKills`: []UniverseSystemKillsGetInner
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseSystemKills`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseSystemKillsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]UniverseSystemKillsGetInner**](UniverseSystemKillsGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseSystems

> []int64 GetUniverseSystems(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get solar systems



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
    resp, r, err := apiClient.UniverseApi.GetUniverseSystems(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseSystems``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseSystems`: []int64
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseSystems`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseSystemsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseSystemsSystemId

> UniverseSystemsSystemIdGet GetUniverseSystemsSystemId(ctx, systemId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get solar system information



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
    systemId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseSystemsSystemId(context.Background(), systemId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseSystemsSystemId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseSystemsSystemId`: UniverseSystemsSystemIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseSystemsSystemId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**systemId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseSystemsSystemIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseSystemsSystemIdGet**](UniverseSystemsSystemIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseTypes

> []int64 GetUniverseTypes(ctx).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get types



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
    page := int32(56) // int32 |  (optional)
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseTypes(context.Background()).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseTypes``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseTypes`: []int64
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseTypes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUniverseTypesTypeId

> UniverseTypesTypeIdGet GetUniverseTypesTypeId(ctx, typeId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get type information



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
    typeId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.GetUniverseTypesTypeId(context.Background(), typeId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.GetUniverseTypesTypeId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetUniverseTypesTypeId`: UniverseTypesTypeIdGet
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.GetUniverseTypesTypeId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**typeId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUniverseTypesTypeIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**UniverseTypesTypeIdGet**](UniverseTypesTypeIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostUniverseIds

> UniverseIdsPost PostUniverseIds(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).RequestBody(requestBody).Execute()

Bulk names to IDs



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
    requestBody := []string{"Property_example"} // []string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.PostUniverseIds(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).RequestBody(requestBody).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.PostUniverseIds``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `PostUniverseIds`: UniverseIdsPost
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.PostUniverseIds`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostUniverseIdsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 
 **requestBody** | **[]string** |  | 

### Return type

[**UniverseIdsPost**](UniverseIdsPost.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostUniverseNames

> []UniverseNamesPostInner PostUniverseNames(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).RequestBody(requestBody).Execute()

Get names and categories for a set of IDs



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
    requestBody := []int64{int64(123)} // []int64 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.UniverseApi.PostUniverseNames(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).RequestBody(requestBody).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `UniverseApi.PostUniverseNames``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `PostUniverseNames`: []UniverseNamesPostInner
    fmt.Fprintf(os.Stdout, "Response from `UniverseApi.PostUniverseNames`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostUniverseNamesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 
 **requestBody** | **[]int64** |  | 

### Return type

[**[]UniverseNamesPostInner**](UniverseNamesPostInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

