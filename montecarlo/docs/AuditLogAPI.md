# \AuditLogAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListAuditLogEntries**](AuditLogAPI.md#ListAuditLogEntries) | **Get** /api/v2/audit-log/entries | List your account&#39;s audit log entries



## ListAuditLogEntries

> PagedAuditLogEntryOut ListAuditLogEntries(ctx).StartTime(startTime).EndTime(endTime).ActorEmails(actorEmails).ActorTypes(actorTypes).EventTypes(eventTypes).Outcomes(outcomes).ObjectRefs(objectRefs).IncludeReadOnlyCalls(includeReadOnlyCalls).Cursor(cursor).Limit(limit).WithCount(withCount).Execute()

List your account's audit log entries



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	startTime := time.Now() // time.Time | The start of the time range, inclusive, as ISO 8601.
	endTime := time.Now() // time.Time | The end of the time range, as ISO 8601. Defaults to now. (optional)
	actorEmails := "actorEmails_example" // string | Comma-separated emails. Only entries by these identities. Every Monte Carlo AI agent is listed under one shared address, which matches them all; `actor_types=agent` does too. At most 100 emails. (optional)
	actorTypes := "actorTypes_example" // string | Comma-separated kinds of identity. Only entries by these kinds. Takes `person`, `service_api_key`, `mc_staff`, `agent`. (optional)
	eventTypes := "eventTypes_example" // string | Comma-separated event types. Only entries of these types. Takes `API Called`, `UserLogin`, `UserLogout`, `PII Inventory Viewed`, `PII Sample Rows Viewed`, `PII Inventory Exported`, `Agent MCP Tool Called`. (optional)
	outcomes := "outcomes_example" // string | Comma-separated outcomes. Only entries with these outcomes. Takes `succeeded`, `failed`, `denied`, `unknown`. (optional)
	objectRefs := "objectRefs_example" // string | Comma-separated IDs the call received, each as `name:value`, such as `warehouse_id:<uuid>`. A bare `name` matches any value of that argument. Several values for one name match any of them. Every name must match. A value that contains a comma can't be filtered on. At most 100 names with 1000 values each. (optional)
	includeReadOnlyCalls := true // bool | `true` to include read-only API calls. `false`, the default, leaves them out. (optional) (default to false)
	cursor := "cursor_example" // string | Position to continue from, as returned in `next_cursor` by the previous page. Omit it to start from the first page. The value is opaque; do not build or modify one. (optional)
	limit := int32(56) // int32 | Maximum number of items to return, between 1 and 100. (optional) (default to 50)
	withCount := true // bool | Whether to also return the total number of items across every page, in `count`. Off by default: counting costs an extra query. (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AuditLogAPI.ListAuditLogEntries(context.Background()).StartTime(startTime).EndTime(endTime).ActorEmails(actorEmails).ActorTypes(actorTypes).EventTypes(eventTypes).Outcomes(outcomes).ObjectRefs(objectRefs).IncludeReadOnlyCalls(includeReadOnlyCalls).Cursor(cursor).Limit(limit).WithCount(withCount).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AuditLogAPI.ListAuditLogEntries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAuditLogEntries`: PagedAuditLogEntryOut
	fmt.Fprintf(os.Stdout, "Response from `AuditLogAPI.ListAuditLogEntries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAuditLogEntriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **startTime** | **time.Time** | The start of the time range, inclusive, as ISO 8601. | 
 **endTime** | **time.Time** | The end of the time range, as ISO 8601. Defaults to now. | 
 **actorEmails** | **string** | Comma-separated emails. Only entries by these identities. Every Monte Carlo AI agent is listed under one shared address, which matches them all; &#x60;actor_types&#x3D;agent&#x60; does too. At most 100 emails. | 
 **actorTypes** | **string** | Comma-separated kinds of identity. Only entries by these kinds. Takes &#x60;person&#x60;, &#x60;service_api_key&#x60;, &#x60;mc_staff&#x60;, &#x60;agent&#x60;. | 
 **eventTypes** | **string** | Comma-separated event types. Only entries of these types. Takes &#x60;API Called&#x60;, &#x60;UserLogin&#x60;, &#x60;UserLogout&#x60;, &#x60;PII Inventory Viewed&#x60;, &#x60;PII Sample Rows Viewed&#x60;, &#x60;PII Inventory Exported&#x60;, &#x60;Agent MCP Tool Called&#x60;. | 
 **outcomes** | **string** | Comma-separated outcomes. Only entries with these outcomes. Takes &#x60;succeeded&#x60;, &#x60;failed&#x60;, &#x60;denied&#x60;, &#x60;unknown&#x60;. | 
 **objectRefs** | **string** | Comma-separated IDs the call received, each as &#x60;name:value&#x60;, such as &#x60;warehouse_id:&lt;uuid&gt;&#x60;. A bare &#x60;name&#x60; matches any value of that argument. Several values for one name match any of them. Every name must match. A value that contains a comma can&#39;t be filtered on. At most 100 names with 1000 values each. | 
 **includeReadOnlyCalls** | **bool** | &#x60;true&#x60; to include read-only API calls. &#x60;false&#x60;, the default, leaves them out. | [default to false]
 **cursor** | **string** | Position to continue from, as returned in &#x60;next_cursor&#x60; by the previous page. Omit it to start from the first page. The value is opaque; do not build or modify one. | 
 **limit** | **int32** | Maximum number of items to return, between 1 and 100. | [default to 50]
 **withCount** | **bool** | Whether to also return the total number of items across every page, in &#x60;count&#x60;. Off by default: counting costs an extra query. | [default to false]

### Return type

[**PagedAuditLogEntryOut**](PagedAuditLogEntryOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

