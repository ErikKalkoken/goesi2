# \CorporationApi

All URIs are relative to *https://esi.evetech.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetCorporationsCorporationId**](CorporationApi.md#GetCorporationsCorporationId) | **Get** /corporations/{corporation_id} | Get corporation information
[**GetCorporationsCorporationIdAlliancehistory**](CorporationApi.md#GetCorporationsCorporationIdAlliancehistory) | **Get** /corporations/{corporation_id}/alliancehistory | Get alliance history
[**GetCorporationsCorporationIdBlueprints**](CorporationApi.md#GetCorporationsCorporationIdBlueprints) | **Get** /corporations/{corporation_id}/blueprints | Get corporation blueprints
[**GetCorporationsCorporationIdContainersLogs**](CorporationApi.md#GetCorporationsCorporationIdContainersLogs) | **Get** /corporations/{corporation_id}/containers/logs | Get all corporation ALSC logs
[**GetCorporationsCorporationIdDivisions**](CorporationApi.md#GetCorporationsCorporationIdDivisions) | **Get** /corporations/{corporation_id}/divisions | Get corporation divisions
[**GetCorporationsCorporationIdFacilities**](CorporationApi.md#GetCorporationsCorporationIdFacilities) | **Get** /corporations/{corporation_id}/facilities | Get corporation facilities
[**GetCorporationsCorporationIdIcons**](CorporationApi.md#GetCorporationsCorporationIdIcons) | **Get** /corporations/{corporation_id}/icons | Get corporation icon
[**GetCorporationsCorporationIdMedals**](CorporationApi.md#GetCorporationsCorporationIdMedals) | **Get** /corporations/{corporation_id}/medals | Get corporation medals
[**GetCorporationsCorporationIdMedalsIssued**](CorporationApi.md#GetCorporationsCorporationIdMedalsIssued) | **Get** /corporations/{corporation_id}/medals/issued | Get corporation issued medals
[**GetCorporationsCorporationIdMembers**](CorporationApi.md#GetCorporationsCorporationIdMembers) | **Get** /corporations/{corporation_id}/members | Get corporation members
[**GetCorporationsCorporationIdMembersLimit**](CorporationApi.md#GetCorporationsCorporationIdMembersLimit) | **Get** /corporations/{corporation_id}/members/limit | Get corporation member limit
[**GetCorporationsCorporationIdMembersTitles**](CorporationApi.md#GetCorporationsCorporationIdMembersTitles) | **Get** /corporations/{corporation_id}/members/titles | Get corporation&#39;s members&#39; titles
[**GetCorporationsCorporationIdMembertracking**](CorporationApi.md#GetCorporationsCorporationIdMembertracking) | **Get** /corporations/{corporation_id}/membertracking | Track corporation members
[**GetCorporationsCorporationIdRoles**](CorporationApi.md#GetCorporationsCorporationIdRoles) | **Get** /corporations/{corporation_id}/roles | Get corporation member roles
[**GetCorporationsCorporationIdRolesHistory**](CorporationApi.md#GetCorporationsCorporationIdRolesHistory) | **Get** /corporations/{corporation_id}/roles/history | Get corporation member roles history
[**GetCorporationsCorporationIdShareholders**](CorporationApi.md#GetCorporationsCorporationIdShareholders) | **Get** /corporations/{corporation_id}/shareholders | Get corporation shareholders
[**GetCorporationsCorporationIdStandings**](CorporationApi.md#GetCorporationsCorporationIdStandings) | **Get** /corporations/{corporation_id}/standings | Get corporation standings
[**GetCorporationsCorporationIdStarbases**](CorporationApi.md#GetCorporationsCorporationIdStarbases) | **Get** /corporations/{corporation_id}/starbases | Get corporation starbases (POSes)
[**GetCorporationsCorporationIdStarbasesStarbaseId**](CorporationApi.md#GetCorporationsCorporationIdStarbasesStarbaseId) | **Get** /corporations/{corporation_id}/starbases/{starbase_id} | Get starbase (POS) detail
[**GetCorporationsCorporationIdStructures**](CorporationApi.md#GetCorporationsCorporationIdStructures) | **Get** /corporations/{corporation_id}/structures | Get corporation structures
[**GetCorporationsCorporationIdTitles**](CorporationApi.md#GetCorporationsCorporationIdTitles) | **Get** /corporations/{corporation_id}/titles | Get corporation titles
[**GetCorporationsNpccorps**](CorporationApi.md#GetCorporationsNpccorps) | **Get** /corporations/npccorps | Get npc corporations



## GetCorporationsCorporationId

> CorporationsCorporationIdGet GetCorporationsCorporationId(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation information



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationId(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationId`: CorporationsCorporationIdGet
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**CorporationsCorporationIdGet**](CorporationsCorporationIdGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdAlliancehistory

> []CorporationsCorporationIdAlliancehistoryGetInner GetCorporationsCorporationIdAlliancehistory(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get alliance history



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdAlliancehistory(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdAlliancehistory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdAlliancehistory`: []CorporationsCorporationIdAlliancehistoryGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdAlliancehistory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdAlliancehistoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdAlliancehistoryGetInner**](CorporationsCorporationIdAlliancehistoryGetInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdBlueprints

> []CorporationsCorporationIdBlueprintsGetInner GetCorporationsCorporationIdBlueprints(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation blueprints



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdBlueprints(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdBlueprints``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdBlueprints`: []CorporationsCorporationIdBlueprintsGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdBlueprints`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdBlueprintsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdBlueprintsGetInner**](CorporationsCorporationIdBlueprintsGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdContainersLogs

> []CorporationsCorporationIdContainersLogsGetInner GetCorporationsCorporationIdContainersLogs(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get all corporation ALSC logs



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdContainersLogs(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdContainersLogs``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdContainersLogs`: []CorporationsCorporationIdContainersLogsGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdContainersLogs`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdContainersLogsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdContainersLogsGetInner**](CorporationsCorporationIdContainersLogsGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdDivisions

> CorporationsCorporationIdDivisionsGet GetCorporationsCorporationIdDivisions(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation divisions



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdDivisions(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdDivisions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdDivisions`: CorporationsCorporationIdDivisionsGet
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdDivisions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdDivisionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**CorporationsCorporationIdDivisionsGet**](CorporationsCorporationIdDivisionsGet.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdFacilities

> []CorporationsCorporationIdFacilitiesGetInner GetCorporationsCorporationIdFacilities(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation facilities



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdFacilities(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdFacilities``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdFacilities`: []CorporationsCorporationIdFacilitiesGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdFacilities`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdFacilitiesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdFacilitiesGetInner**](CorporationsCorporationIdFacilitiesGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdIcons

> CorporationsCorporationIdIconsGet GetCorporationsCorporationIdIcons(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation icon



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdIcons(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdIcons``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdIcons`: CorporationsCorporationIdIconsGet
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdIcons`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdIconsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**CorporationsCorporationIdIconsGet**](CorporationsCorporationIdIconsGet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdMedals

> []CorporationsCorporationIdMedalsGetInner GetCorporationsCorporationIdMedals(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation medals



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdMedals(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdMedals``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdMedals`: []CorporationsCorporationIdMedalsGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdMedals`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdMedalsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdMedalsGetInner**](CorporationsCorporationIdMedalsGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdMedalsIssued

> []CorporationsCorporationIdMedalsIssuedGetInner GetCorporationsCorporationIdMedalsIssued(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation issued medals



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdMedalsIssued(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdMedalsIssued``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdMedalsIssued`: []CorporationsCorporationIdMedalsIssuedGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdMedalsIssued`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdMedalsIssuedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdMedalsIssuedGetInner**](CorporationsCorporationIdMedalsIssuedGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdMembers

> []int64 GetCorporationsCorporationIdMembers(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation members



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdMembers(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdMembers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdMembers`: []int64
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdMembers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdMembersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**[]int64**

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdMembersLimit

> int64 GetCorporationsCorporationIdMembersLimit(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation member limit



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdMembersLimit(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdMembersLimit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdMembersLimit`: int64
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdMembersLimit`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdMembersLimitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

**int64**

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdMembersTitles

> []CorporationsCorporationIdMembersTitlesGetInner GetCorporationsCorporationIdMembersTitles(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation's members' titles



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdMembersTitles(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdMembersTitles``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdMembersTitles`: []CorporationsCorporationIdMembersTitlesGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdMembersTitles`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdMembersTitlesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdMembersTitlesGetInner**](CorporationsCorporationIdMembersTitlesGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdMembertracking

> []CorporationsCorporationIdMembertrackingGetInner GetCorporationsCorporationIdMembertracking(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Track corporation members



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdMembertracking(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdMembertracking``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdMembertracking`: []CorporationsCorporationIdMembertrackingGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdMembertracking`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdMembertrackingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdMembertrackingGetInner**](CorporationsCorporationIdMembertrackingGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdRoles

> []CorporationsCorporationIdRolesGetInner GetCorporationsCorporationIdRoles(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation member roles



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdRoles(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdRoles``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdRoles`: []CorporationsCorporationIdRolesGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdRoles`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdRolesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdRolesGetInner**](CorporationsCorporationIdRolesGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdRolesHistory

> []CorporationsCorporationIdRolesHistoryGetInner GetCorporationsCorporationIdRolesHistory(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation member roles history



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdRolesHistory(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdRolesHistory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdRolesHistory`: []CorporationsCorporationIdRolesHistoryGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdRolesHistory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdRolesHistoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdRolesHistoryGetInner**](CorporationsCorporationIdRolesHistoryGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdShareholders

> []CorporationsCorporationIdShareholdersGetInner GetCorporationsCorporationIdShareholders(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation shareholders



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdShareholders(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdShareholders``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdShareholders`: []CorporationsCorporationIdShareholdersGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdShareholders`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdShareholdersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdShareholdersGetInner**](CorporationsCorporationIdShareholdersGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdStandings

> []CharactersCharacterIdStandingsGetInner GetCorporationsCorporationIdStandings(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation standings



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdStandings(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdStandings``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdStandings`: []CharactersCharacterIdStandingsGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdStandings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdStandingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CharactersCharacterIdStandingsGetInner**](CharactersCharacterIdStandingsGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdStarbases

> []CorporationsCorporationIdStarbasesGetInner GetCorporationsCorporationIdStarbases(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation starbases (POSes)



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdStarbases(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdStarbases``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdStarbases`: []CorporationsCorporationIdStarbasesGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdStarbases`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdStarbasesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdStarbasesGetInner**](CorporationsCorporationIdStarbasesGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdStarbasesStarbaseId

> CorporationsCorporationIdStarbasesStarbaseIdGet GetCorporationsCorporationIdStarbasesStarbaseId(ctx, corporationId, starbaseId).SystemId(systemId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get starbase (POS) detail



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
    starbaseId := int64(789) // int64 | 
    systemId := int64(789) // int64 | 
    xCompatibilityDate := time.Now() // string | The compatibility date for the request.
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdStarbasesStarbaseId(context.Background(), corporationId, starbaseId).SystemId(systemId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdStarbasesStarbaseId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdStarbasesStarbaseId`: CorporationsCorporationIdStarbasesStarbaseIdGet
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdStarbasesStarbaseId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 
**starbaseId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdStarbasesStarbaseIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **systemId** | **int64** |  | 
 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**CorporationsCorporationIdStarbasesStarbaseIdGet**](CorporationsCorporationIdStarbasesStarbaseIdGet.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdStructures

> []CorporationsCorporationIdStructuresGetInner GetCorporationsCorporationIdStructures(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation structures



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdStructures(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).Page(page).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdStructures``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdStructures`: []CorporationsCorporationIdStructuresGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdStructures`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdStructuresRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **page** | **int32** |  | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdStructuresGetInner**](CorporationsCorporationIdStructuresGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsCorporationIdTitles

> []CorporationsCorporationIdTitlesGetInner GetCorporationsCorporationIdTitles(ctx, corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get corporation titles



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
    acceptLanguage := "en" // string | The language to use for the response. Defaults to 'en'. (optional)
    ifNoneMatch := "ifNoneMatch_example" // string | The ETag of the previous request. A 304 will be returned if this matches the current ETag. (optional)
    xTenant := "tranquility" // string | The tenant ID for the request. Defaults to 'tranquility'. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CorporationApi.GetCorporationsCorporationIdTitles(context.Background(), corporationId).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsCorporationIdTitles``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsCorporationIdTitles`: []CorporationsCorporationIdTitlesGetInner
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsCorporationIdTitles`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**corporationId** | **int64** | The ID of the corporation | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsCorporationIdTitlesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xCompatibilityDate** | **string** | The compatibility date for the request. | 
 **acceptLanguage** | **string** | The language to use for the response. Defaults to &#39;en&#39;. | 
 **ifNoneMatch** | **string** | The ETag of the previous request. A 304 will be returned if this matches the current ETag. | 
 **xTenant** | **string** | The tenant ID for the request. Defaults to &#39;tranquility&#39;. | 

### Return type

[**[]CorporationsCorporationIdTitlesGetInner**](CorporationsCorporationIdTitlesGetInner.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCorporationsNpccorps

> []int64 GetCorporationsNpccorps(ctx).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()

Get npc corporations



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
    resp, r, err := apiClient.CorporationApi.GetCorporationsNpccorps(context.Background()).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).IfNoneMatch(ifNoneMatch).XTenant(xTenant).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CorporationApi.GetCorporationsNpccorps``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCorporationsNpccorps`: []int64
    fmt.Fprintf(os.Stdout, "Response from `CorporationApi.GetCorporationsNpccorps`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetCorporationsNpccorpsRequest struct via the builder pattern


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

