# \NotificationsAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAzureDevopsNotificationIntegration**](NotificationsAPI.md#CreateAzureDevopsNotificationIntegration) | **Post** /api/v2/notifications/integrations/azure-devops | Create an Azure DevOps integration
[**CreateDatadogNotificationIntegration**](NotificationsAPI.md#CreateDatadogNotificationIntegration) | **Post** /api/v2/notifications/integrations/datadog | Create a Datadog integration
[**CreateJiraNotificationIntegration**](NotificationsAPI.md#CreateJiraNotificationIntegration) | **Post** /api/v2/notifications/integrations/jira | Create a Jira integration
[**CreateOpsgenieNotificationIntegration**](NotificationsAPI.md#CreateOpsgenieNotificationIntegration) | **Post** /api/v2/notifications/integrations/opsgenie | Create an Opsgenie integration
[**CreatePagerdutyNotificationIntegration**](NotificationsAPI.md#CreatePagerdutyNotificationIntegration) | **Post** /api/v2/notifications/integrations/pagerduty | Create a PagerDuty integration
[**CreateServicenowNotificationIntegration**](NotificationsAPI.md#CreateServicenowNotificationIntegration) | **Post** /api/v2/notifications/integrations/servicenow | Create a ServiceNow integration
[**CreateWebexNotificationIntegration**](NotificationsAPI.md#CreateWebexNotificationIntegration) | **Post** /api/v2/notifications/integrations/webex | Create a Webex integration
[**DeleteAzureDevopsNotificationIntegration**](NotificationsAPI.md#DeleteAzureDevopsNotificationIntegration) | **Delete** /api/v2/notifications/integrations/azure-devops/{integration_id} | Delete an Azure DevOps integration
[**DeleteDatadogNotificationIntegration**](NotificationsAPI.md#DeleteDatadogNotificationIntegration) | **Delete** /api/v2/notifications/integrations/datadog/{integration_id} | Delete a Datadog integration
[**DeleteJiraNotificationIntegration**](NotificationsAPI.md#DeleteJiraNotificationIntegration) | **Delete** /api/v2/notifications/integrations/jira/{integration_id} | Delete a Jira integration
[**DeleteMsteamsNotificationIntegration**](NotificationsAPI.md#DeleteMsteamsNotificationIntegration) | **Delete** /api/v2/notifications/integrations/msteams/{integration_id} | Unlink a Microsoft Teams notification integration
[**DeleteNotificationIntegration**](NotificationsAPI.md#DeleteNotificationIntegration) | **Delete** /api/v2/notifications/integrations/{integration_id} | Delete a notification integration
[**DeleteOpsgenieNotificationIntegration**](NotificationsAPI.md#DeleteOpsgenieNotificationIntegration) | **Delete** /api/v2/notifications/integrations/opsgenie/{integration_id} | Delete an Opsgenie integration
[**DeletePagerdutyNotificationIntegration**](NotificationsAPI.md#DeletePagerdutyNotificationIntegration) | **Delete** /api/v2/notifications/integrations/pagerduty/{integration_id} | Delete a PagerDuty integration
[**DeleteServicenowNotificationIntegration**](NotificationsAPI.md#DeleteServicenowNotificationIntegration) | **Delete** /api/v2/notifications/integrations/servicenow/{integration_id} | Delete a ServiceNow integration
[**DeleteSlackNotificationIntegration**](NotificationsAPI.md#DeleteSlackNotificationIntegration) | **Delete** /api/v2/notifications/integrations/slack/{integration_id} | Disconnect a Slack notification integration
[**DeleteSlackNotificationSettings**](NotificationsAPI.md#DeleteSlackNotificationSettings) | **Delete** /api/v2/notifications/integrations/slack/{integration_id}/settings | Reset a Slack workspace&#39;s alert settings
[**DeleteWebexNotificationIntegration**](NotificationsAPI.md#DeleteWebexNotificationIntegration) | **Delete** /api/v2/notifications/integrations/webex/{integration_id} | Delete a Webex integration
[**GetAzureDevopsNotificationIntegration**](NotificationsAPI.md#GetAzureDevopsNotificationIntegration) | **Get** /api/v2/notifications/integrations/azure-devops/{integration_id} | Get an Azure DevOps integration
[**GetDatadogNotificationIntegration**](NotificationsAPI.md#GetDatadogNotificationIntegration) | **Get** /api/v2/notifications/integrations/datadog/{integration_id} | Get a Datadog integration
[**GetJiraNotificationIntegration**](NotificationsAPI.md#GetJiraNotificationIntegration) | **Get** /api/v2/notifications/integrations/jira/{integration_id} | Get a Jira integration
[**GetMsteamsNotificationIntegration**](NotificationsAPI.md#GetMsteamsNotificationIntegration) | **Get** /api/v2/notifications/integrations/msteams/{integration_id} | Get a Microsoft Teams notification integration
[**GetMsteamsNotificationIntegrationInstallUrl**](NotificationsAPI.md#GetMsteamsNotificationIntegrationInstallUrl) | **Get** /api/v2/notifications/integrations/msteams/install-url | Get the Microsoft Teams app install URL
[**GetNotificationIntegration**](NotificationsAPI.md#GetNotificationIntegration) | **Get** /api/v2/notifications/integrations/{integration_id} | Get a notification integration
[**GetOpsgenieNotificationIntegration**](NotificationsAPI.md#GetOpsgenieNotificationIntegration) | **Get** /api/v2/notifications/integrations/opsgenie/{integration_id} | Get an Opsgenie integration
[**GetPagerdutyNotificationIntegration**](NotificationsAPI.md#GetPagerdutyNotificationIntegration) | **Get** /api/v2/notifications/integrations/pagerduty/{integration_id} | Get a PagerDuty integration
[**GetServicenowNotificationIntegration**](NotificationsAPI.md#GetServicenowNotificationIntegration) | **Get** /api/v2/notifications/integrations/servicenow/{integration_id} | Get a ServiceNow integration
[**GetSlackNotificationIntegration**](NotificationsAPI.md#GetSlackNotificationIntegration) | **Get** /api/v2/notifications/integrations/slack/{integration_id} | Get a Slack notification integration
[**GetSlackNotificationIntegrationByWorkspace**](NotificationsAPI.md#GetSlackNotificationIntegrationByWorkspace) | **Get** /api/v2/notifications/integrations/slack/lookup | Find a Slack notification integration by workspace
[**GetSlackNotificationIntegrationInstallUrl**](NotificationsAPI.md#GetSlackNotificationIntegrationInstallUrl) | **Get** /api/v2/notifications/integrations/slack/install-url | Get the Slack app install URL
[**GetSlackNotificationSettings**](NotificationsAPI.md#GetSlackNotificationSettings) | **Get** /api/v2/notifications/integrations/slack/{integration_id}/settings | Get a Slack workspace&#39;s alert settings
[**GetWebexNotificationIntegration**](NotificationsAPI.md#GetWebexNotificationIntegration) | **Get** /api/v2/notifications/integrations/webex/{integration_id} | Get a Webex integration
[**ListAzureDevopsNotificationProjects**](NotificationsAPI.md#ListAzureDevopsNotificationProjects) | **Get** /api/v2/notifications/integrations/azure-devops/{integration_id}/projects | List the projects an Azure DevOps integration can see
[**ListAzureDevopsNotificationWorkItemTypes**](NotificationsAPI.md#ListAzureDevopsNotificationWorkItemTypes) | **Get** /api/v2/notifications/integrations/azure-devops/{integration_id}/work-item-types | List the work item types in an Azure DevOps project
[**ListDatadogNotificationIntegrationIncidentTypes**](NotificationsAPI.md#ListDatadogNotificationIntegrationIncidentTypes) | **Get** /api/v2/notifications/integrations/datadog/{integration_id}/incident-types | List a Datadog integration&#39;s incident types
[**ListJiraNotificationIntegrationIssueTypes**](NotificationsAPI.md#ListJiraNotificationIntegrationIssueTypes) | **Get** /api/v2/notifications/integrations/jira/{integration_id}/issue-types | List the issue types of a Jira project
[**ListJiraNotificationIntegrationProjects**](NotificationsAPI.md#ListJiraNotificationIntegrationProjects) | **Get** /api/v2/notifications/integrations/jira/{integration_id}/projects | List the projects a Jira integration can see
[**ListMsteamsNotificationIntegrationChannels**](NotificationsAPI.md#ListMsteamsNotificationIntegrationChannels) | **Get** /api/v2/notifications/integrations/msteams/{integration_id}/channels | List a Microsoft Teams team&#39;s channels
[**ListNotificationIntegrations**](NotificationsAPI.md#ListNotificationIntegrations) | **Get** /api/v2/notifications/integrations | List notification integrations
[**ListServicenowNotificationIntegrationIncidentFields**](NotificationsAPI.md#ListServicenowNotificationIntegrationIncidentFields) | **Get** /api/v2/notifications/integrations/servicenow/{integration_id}/incident-fields | List the incident fields a ServiceNow integration can fill in
[**ListSlackNotificationIntegrationChannels**](NotificationsAPI.md#ListSlackNotificationIntegrationChannels) | **Get** /api/v2/notifications/integrations/slack/{integration_id}/channels | List a Slack workspace&#39;s channels
[**UpdateAzureDevopsNotificationIntegration**](NotificationsAPI.md#UpdateAzureDevopsNotificationIntegration) | **Patch** /api/v2/notifications/integrations/azure-devops/{integration_id} | Update an Azure DevOps integration
[**UpdateDatadogNotificationIntegration**](NotificationsAPI.md#UpdateDatadogNotificationIntegration) | **Patch** /api/v2/notifications/integrations/datadog/{integration_id} | Update a Datadog integration
[**UpdateJiraNotificationIntegration**](NotificationsAPI.md#UpdateJiraNotificationIntegration) | **Patch** /api/v2/notifications/integrations/jira/{integration_id} | Update a Jira integration
[**UpdateOpsgenieNotificationIntegration**](NotificationsAPI.md#UpdateOpsgenieNotificationIntegration) | **Patch** /api/v2/notifications/integrations/opsgenie/{integration_id} | Update an Opsgenie integration
[**UpdatePagerdutyNotificationIntegration**](NotificationsAPI.md#UpdatePagerdutyNotificationIntegration) | **Patch** /api/v2/notifications/integrations/pagerduty/{integration_id} | Update a PagerDuty integration
[**UpdateServicenowNotificationIntegration**](NotificationsAPI.md#UpdateServicenowNotificationIntegration) | **Patch** /api/v2/notifications/integrations/servicenow/{integration_id} | Update a ServiceNow integration
[**UpdateSlackNotificationSettings**](NotificationsAPI.md#UpdateSlackNotificationSettings) | **Patch** /api/v2/notifications/integrations/slack/{integration_id}/settings | Update a Slack workspace&#39;s alert settings
[**UpdateWebexNotificationIntegration**](NotificationsAPI.md#UpdateWebexNotificationIntegration) | **Patch** /api/v2/notifications/integrations/webex/{integration_id} | Update a Webex integration
[**ValidateAzureDevopsNotificationIntegration**](NotificationsAPI.md#ValidateAzureDevopsNotificationIntegration) | **Post** /api/v2/notifications/integrations/azure-devops/validate | Check an Azure DevOps personal access token
[**ValidateDatadogNotificationIntegration**](NotificationsAPI.md#ValidateDatadogNotificationIntegration) | **Post** /api/v2/notifications/integrations/datadog/validate | Check Datadog keys
[**ValidateJiraNotificationIntegration**](NotificationsAPI.md#ValidateJiraNotificationIntegration) | **Post** /api/v2/notifications/integrations/jira/validate | Check Jira sign-in details
[**ValidateOpsgenieNotificationIntegration**](NotificationsAPI.md#ValidateOpsgenieNotificationIntegration) | **Post** /api/v2/notifications/integrations/opsgenie/validate | Check an Opsgenie API key
[**ValidatePagerdutyNotificationIntegration**](NotificationsAPI.md#ValidatePagerdutyNotificationIntegration) | **Post** /api/v2/notifications/integrations/pagerduty/validate | Check a PagerDuty routing key
[**ValidateServicenowNotificationIntegration**](NotificationsAPI.md#ValidateServicenowNotificationIntegration) | **Post** /api/v2/notifications/integrations/servicenow/validate | Check ServiceNow sign-in details
[**ValidateWebexNotificationIntegration**](NotificationsAPI.md#ValidateWebexNotificationIntegration) | **Post** /api/v2/notifications/integrations/webex/validate | Check a Webex bot token



## CreateAzureDevopsNotificationIntegration

> AzureDevopsNotificationIntegrationOut CreateAzureDevopsNotificationIntegration(ctx).AzureDevopsNotificationIntegrationIn(azureDevopsNotificationIntegrationIn).Execute()

Create an Azure DevOps integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	azureDevopsNotificationIntegrationIn := *openapiclient.NewAzureDevopsNotificationIntegrationIn("Name_example", "Organization_example", "PersonalAccessToken_example") // AzureDevopsNotificationIntegrationIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.CreateAzureDevopsNotificationIntegration(context.Background()).AzureDevopsNotificationIntegrationIn(azureDevopsNotificationIntegrationIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.CreateAzureDevopsNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAzureDevopsNotificationIntegration`: AzureDevopsNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.CreateAzureDevopsNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAzureDevopsNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **azureDevopsNotificationIntegrationIn** | [**AzureDevopsNotificationIntegrationIn**](AzureDevopsNotificationIntegrationIn.md) |  | 

### Return type

[**AzureDevopsNotificationIntegrationOut**](AzureDevopsNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateDatadogNotificationIntegration

> DatadogNotificationIntegrationOut CreateDatadogNotificationIntegration(ctx).DatadogNotificationIntegrationIn(datadogNotificationIntegrationIn).Execute()

Create a Datadog integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	datadogNotificationIntegrationIn := *openapiclient.NewDatadogNotificationIntegrationIn("Site_example", "ApiKey_example", "ApplicationKey_example", "Name_example") // DatadogNotificationIntegrationIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.CreateDatadogNotificationIntegration(context.Background()).DatadogNotificationIntegrationIn(datadogNotificationIntegrationIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.CreateDatadogNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateDatadogNotificationIntegration`: DatadogNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.CreateDatadogNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateDatadogNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **datadogNotificationIntegrationIn** | [**DatadogNotificationIntegrationIn**](DatadogNotificationIntegrationIn.md) |  | 

### Return type

[**DatadogNotificationIntegrationOut**](DatadogNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateJiraNotificationIntegration

> JiraNotificationIntegrationOut CreateJiraNotificationIntegration(ctx).JiraNotificationIntegrationIn(jiraNotificationIntegrationIn).Execute()

Create a Jira integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	jiraNotificationIntegrationIn := *openapiclient.NewJiraNotificationIntegrationIn("ServerUrl_example", "Token_example", "Name_example") // JiraNotificationIntegrationIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.CreateJiraNotificationIntegration(context.Background()).JiraNotificationIntegrationIn(jiraNotificationIntegrationIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.CreateJiraNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateJiraNotificationIntegration`: JiraNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.CreateJiraNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateJiraNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jiraNotificationIntegrationIn** | [**JiraNotificationIntegrationIn**](JiraNotificationIntegrationIn.md) |  | 

### Return type

[**JiraNotificationIntegrationOut**](JiraNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateOpsgenieNotificationIntegration

> OpsgenieNotificationIntegrationOut CreateOpsgenieNotificationIntegration(ctx).OpsgenieNotificationIntegrationIn(opsgenieNotificationIntegrationIn).Execute()

Create an Opsgenie integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	opsgenieNotificationIntegrationIn := *openapiclient.NewOpsgenieNotificationIntegrationIn("Name_example", "ApiKey_example", openapiclient.OpsgenieRegion("us")) // OpsgenieNotificationIntegrationIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.CreateOpsgenieNotificationIntegration(context.Background()).OpsgenieNotificationIntegrationIn(opsgenieNotificationIntegrationIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.CreateOpsgenieNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateOpsgenieNotificationIntegration`: OpsgenieNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.CreateOpsgenieNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateOpsgenieNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **opsgenieNotificationIntegrationIn** | [**OpsgenieNotificationIntegrationIn**](OpsgenieNotificationIntegrationIn.md) |  | 

### Return type

[**OpsgenieNotificationIntegrationOut**](OpsgenieNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreatePagerdutyNotificationIntegration

> PagerDutyNotificationIntegrationOut CreatePagerdutyNotificationIntegration(ctx).PagerDutyNotificationIntegrationIn(pagerDutyNotificationIntegrationIn).Execute()

Create a PagerDuty integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	pagerDutyNotificationIntegrationIn := *openapiclient.NewPagerDutyNotificationIntegrationIn("Name_example", "RoutingKey_example") // PagerDutyNotificationIntegrationIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.CreatePagerdutyNotificationIntegration(context.Background()).PagerDutyNotificationIntegrationIn(pagerDutyNotificationIntegrationIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.CreatePagerdutyNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePagerdutyNotificationIntegration`: PagerDutyNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.CreatePagerdutyNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePagerdutyNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pagerDutyNotificationIntegrationIn** | [**PagerDutyNotificationIntegrationIn**](PagerDutyNotificationIntegrationIn.md) |  | 

### Return type

[**PagerDutyNotificationIntegrationOut**](PagerDutyNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateServicenowNotificationIntegration

> ServiceNowNotificationIntegrationOut CreateServicenowNotificationIntegration(ctx).ServiceNowNotificationIntegrationIn(serviceNowNotificationIntegrationIn).Execute()

Create a ServiceNow integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	serviceNowNotificationIntegrationIn := *openapiclient.NewServiceNowNotificationIntegrationIn("InstanceName_example", "Name_example") // ServiceNowNotificationIntegrationIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.CreateServicenowNotificationIntegration(context.Background()).ServiceNowNotificationIntegrationIn(serviceNowNotificationIntegrationIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.CreateServicenowNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateServicenowNotificationIntegration`: ServiceNowNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.CreateServicenowNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateServicenowNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **serviceNowNotificationIntegrationIn** | [**ServiceNowNotificationIntegrationIn**](ServiceNowNotificationIntegrationIn.md) |  | 

### Return type

[**ServiceNowNotificationIntegrationOut**](ServiceNowNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateWebexNotificationIntegration

> WebexNotificationIntegrationOut CreateWebexNotificationIntegration(ctx).WebexNotificationIntegrationIn(webexNotificationIntegrationIn).Execute()

Create a Webex integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	webexNotificationIntegrationIn := *openapiclient.NewWebexNotificationIntegrationIn("Name_example", "BotToken_example") // WebexNotificationIntegrationIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.CreateWebexNotificationIntegration(context.Background()).WebexNotificationIntegrationIn(webexNotificationIntegrationIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.CreateWebexNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateWebexNotificationIntegration`: WebexNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.CreateWebexNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateWebexNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webexNotificationIntegrationIn** | [**WebexNotificationIntegrationIn**](WebexNotificationIntegrationIn.md) |  | 

### Return type

[**WebexNotificationIntegrationOut**](WebexNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteAzureDevopsNotificationIntegration

> DeleteAzureDevopsNotificationIntegration(ctx, integrationId).Execute()

Delete an Azure DevOps integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteAzureDevopsNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteAzureDevopsNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAzureDevopsNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteDatadogNotificationIntegration

> DeleteDatadogNotificationIntegration(ctx, integrationId).Execute()

Delete a Datadog integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteDatadogNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteDatadogNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteDatadogNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteJiraNotificationIntegration

> DeleteJiraNotificationIntegration(ctx, integrationId).Execute()

Delete a Jira integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteJiraNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteJiraNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteJiraNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteMsteamsNotificationIntegration

> DeleteMsteamsNotificationIntegration(ctx, integrationId).Execute()

Unlink a Microsoft Teams notification integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteMsteamsNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteMsteamsNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMsteamsNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteNotificationIntegration

> DeleteNotificationIntegration(ctx, integrationId).Execute()

Delete a notification integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteOpsgenieNotificationIntegration

> DeleteOpsgenieNotificationIntegration(ctx, integrationId).Execute()

Delete an Opsgenie integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteOpsgenieNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteOpsgenieNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteOpsgenieNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeletePagerdutyNotificationIntegration

> DeletePagerdutyNotificationIntegration(ctx, integrationId).Execute()

Delete a PagerDuty integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeletePagerdutyNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeletePagerdutyNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeletePagerdutyNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteServicenowNotificationIntegration

> DeleteServicenowNotificationIntegration(ctx, integrationId).Execute()

Delete a ServiceNow integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteServicenowNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteServicenowNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteServicenowNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteSlackNotificationIntegration

> DeleteSlackNotificationIntegration(ctx, integrationId).Execute()

Disconnect a Slack notification integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteSlackNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteSlackNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSlackNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteSlackNotificationSettings

> DeleteSlackNotificationSettings(ctx, integrationId).Execute()

Reset a Slack workspace's alert settings



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteSlackNotificationSettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteSlackNotificationSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSlackNotificationSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteWebexNotificationIntegration

> DeleteWebexNotificationIntegration(ctx, integrationId).Execute()

Delete a Webex integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.DeleteWebexNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.DeleteWebexNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteWebexNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAzureDevopsNotificationIntegration

> AzureDevopsNotificationIntegrationOut GetAzureDevopsNotificationIntegration(ctx, integrationId).Execute()

Get an Azure DevOps integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetAzureDevopsNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetAzureDevopsNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAzureDevopsNotificationIntegration`: AzureDevopsNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetAzureDevopsNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAzureDevopsNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AzureDevopsNotificationIntegrationOut**](AzureDevopsNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetDatadogNotificationIntegration

> DatadogNotificationIntegrationOut GetDatadogNotificationIntegration(ctx, integrationId).Execute()

Get a Datadog integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetDatadogNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetDatadogNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDatadogNotificationIntegration`: DatadogNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetDatadogNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDatadogNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DatadogNotificationIntegrationOut**](DatadogNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetJiraNotificationIntegration

> JiraNotificationIntegrationOut GetJiraNotificationIntegration(ctx, integrationId).Execute()

Get a Jira integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetJiraNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetJiraNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetJiraNotificationIntegration`: JiraNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetJiraNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetJiraNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**JiraNotificationIntegrationOut**](JiraNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMsteamsNotificationIntegration

> MsTeamsNotificationIntegrationOut GetMsteamsNotificationIntegration(ctx, integrationId).Execute()

Get a Microsoft Teams notification integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetMsteamsNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetMsteamsNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMsteamsNotificationIntegration`: MsTeamsNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetMsteamsNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMsteamsNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**MsTeamsNotificationIntegrationOut**](MsTeamsNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMsteamsNotificationIntegrationInstallUrl

> MsTeamsNotificationIntegrationInstallUrlOut GetMsteamsNotificationIntegrationInstallUrl(ctx).Execute()

Get the Microsoft Teams app install URL



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetMsteamsNotificationIntegrationInstallUrl(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetMsteamsNotificationIntegrationInstallUrl``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMsteamsNotificationIntegrationInstallUrl`: MsTeamsNotificationIntegrationInstallUrlOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetMsteamsNotificationIntegrationInstallUrl`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetMsteamsNotificationIntegrationInstallUrlRequest struct via the builder pattern


### Return type

[**MsTeamsNotificationIntegrationInstallUrlOut**](MsTeamsNotificationIntegrationInstallUrlOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetNotificationIntegration

> NotificationIntegrationOut GetNotificationIntegration(ctx, integrationId).Execute()

Get a notification integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNotificationIntegration`: NotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**NotificationIntegrationOut**](NotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetOpsgenieNotificationIntegration

> OpsgenieNotificationIntegrationOut GetOpsgenieNotificationIntegration(ctx, integrationId).Execute()

Get an Opsgenie integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetOpsgenieNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetOpsgenieNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetOpsgenieNotificationIntegration`: OpsgenieNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetOpsgenieNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetOpsgenieNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**OpsgenieNotificationIntegrationOut**](OpsgenieNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPagerdutyNotificationIntegration

> PagerDutyNotificationIntegrationOut GetPagerdutyNotificationIntegration(ctx, integrationId).Execute()

Get a PagerDuty integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetPagerdutyNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetPagerdutyNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPagerdutyNotificationIntegration`: PagerDutyNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetPagerdutyNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPagerdutyNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PagerDutyNotificationIntegrationOut**](PagerDutyNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServicenowNotificationIntegration

> ServiceNowNotificationIntegrationOut GetServicenowNotificationIntegration(ctx, integrationId).Execute()

Get a ServiceNow integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetServicenowNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetServicenowNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServicenowNotificationIntegration`: ServiceNowNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetServicenowNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServicenowNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ServiceNowNotificationIntegrationOut**](ServiceNowNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSlackNotificationIntegration

> SlackNotificationIntegrationOut GetSlackNotificationIntegration(ctx, integrationId).Execute()

Get a Slack notification integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetSlackNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetSlackNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSlackNotificationIntegration`: SlackNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetSlackNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSlackNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**SlackNotificationIntegrationOut**](SlackNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSlackNotificationIntegrationByWorkspace

> SlackNotificationIntegrationOut GetSlackNotificationIntegrationByWorkspace(ctx).TeamId(teamId).EnterpriseId(enterpriseId).Execute()

Find a Slack notification integration by workspace



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	teamId := "teamId_example" // string | The Slack workspace id, such as `T0123ABCD`. (optional)
	enterpriseId := "enterpriseId_example" // string | The Enterprise Grid organization id, for an app installed across the whole organization. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetSlackNotificationIntegrationByWorkspace(context.Background()).TeamId(teamId).EnterpriseId(enterpriseId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetSlackNotificationIntegrationByWorkspace``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSlackNotificationIntegrationByWorkspace`: SlackNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetSlackNotificationIntegrationByWorkspace`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetSlackNotificationIntegrationByWorkspaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **teamId** | **string** | The Slack workspace id, such as &#x60;T0123ABCD&#x60;. | 
 **enterpriseId** | **string** | The Enterprise Grid organization id, for an app installed across the whole organization. | 

### Return type

[**SlackNotificationIntegrationOut**](SlackNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSlackNotificationIntegrationInstallUrl

> SlackNotificationIntegrationInstallUrlOut GetSlackNotificationIntegrationInstallUrl(ctx).Execute()

Get the Slack app install URL



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetSlackNotificationIntegrationInstallUrl(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetSlackNotificationIntegrationInstallUrl``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSlackNotificationIntegrationInstallUrl`: SlackNotificationIntegrationInstallUrlOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetSlackNotificationIntegrationInstallUrl`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSlackNotificationIntegrationInstallUrlRequest struct via the builder pattern


### Return type

[**SlackNotificationIntegrationInstallUrlOut**](SlackNotificationIntegrationInstallUrlOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSlackNotificationSettings

> SlackNotificationSettingsOut GetSlackNotificationSettings(ctx, integrationId).Execute()

Get a Slack workspace's alert settings



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetSlackNotificationSettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetSlackNotificationSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSlackNotificationSettings`: SlackNotificationSettingsOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetSlackNotificationSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSlackNotificationSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**SlackNotificationSettingsOut**](SlackNotificationSettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWebexNotificationIntegration

> WebexNotificationIntegrationOut GetWebexNotificationIntegration(ctx, integrationId).Execute()

Get a Webex integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetWebexNotificationIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetWebexNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWebexNotificationIntegration`: WebexNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetWebexNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWebexNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**WebexNotificationIntegrationOut**](WebexNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAzureDevopsNotificationProjects

> AzureDevopsProjectsOut ListAzureDevopsNotificationProjects(ctx, integrationId).Search(search).Execute()

List the projects an Azure DevOps integration can see



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	search := "search_example" // string | Only projects whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListAzureDevopsNotificationProjects(context.Background(), integrationId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListAzureDevopsNotificationProjects``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAzureDevopsNotificationProjects`: AzureDevopsProjectsOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListAzureDevopsNotificationProjects`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAzureDevopsNotificationProjectsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Only projects whose name contains this text, ignoring case. | 

### Return type

[**AzureDevopsProjectsOut**](AzureDevopsProjectsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAzureDevopsNotificationWorkItemTypes

> AzureDevopsWorkItemTypesOut ListAzureDevopsNotificationWorkItemTypes(ctx, integrationId).Project(project).Search(search).Execute()

List the work item types in an Azure DevOps project



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	project := "project_example" // string | The project's name or id, as the projects list returns it.
	search := "search_example" // string | Only work item types whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListAzureDevopsNotificationWorkItemTypes(context.Background(), integrationId).Project(project).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListAzureDevopsNotificationWorkItemTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAzureDevopsNotificationWorkItemTypes`: AzureDevopsWorkItemTypesOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListAzureDevopsNotificationWorkItemTypes`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAzureDevopsNotificationWorkItemTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **project** | **string** | The project&#39;s name or id, as the projects list returns it. | 
 **search** | **string** | Only work item types whose name contains this text, ignoring case. | 

### Return type

[**AzureDevopsWorkItemTypesOut**](AzureDevopsWorkItemTypesOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListDatadogNotificationIntegrationIncidentTypes

> DatadogIncidentTypesOut ListDatadogNotificationIntegrationIncidentTypes(ctx, integrationId).Search(search).Execute()

List a Datadog integration's incident types



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	search := "search_example" // string | Only incident types whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListDatadogNotificationIntegrationIncidentTypes(context.Background(), integrationId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListDatadogNotificationIntegrationIncidentTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListDatadogNotificationIntegrationIncidentTypes`: DatadogIncidentTypesOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListDatadogNotificationIntegrationIncidentTypes`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListDatadogNotificationIntegrationIncidentTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Only incident types whose name contains this text, ignoring case. | 

### Return type

[**DatadogIncidentTypesOut**](DatadogIncidentTypesOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListJiraNotificationIntegrationIssueTypes

> JiraIssueTypesOut ListJiraNotificationIntegrationIssueTypes(ctx, integrationId).ProjectId(projectId).Search(search).Execute()

List the issue types of a Jira project



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	projectId := "projectId_example" // string | The project whose issue types to list, by the `id` `list_jira_notification_integration_projects` returns.
	search := "search_example" // string | Only issue types whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListJiraNotificationIntegrationIssueTypes(context.Background(), integrationId).ProjectId(projectId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListJiraNotificationIntegrationIssueTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListJiraNotificationIntegrationIssueTypes`: JiraIssueTypesOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListJiraNotificationIntegrationIssueTypes`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListJiraNotificationIntegrationIssueTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectId** | **string** | The project whose issue types to list, by the &#x60;id&#x60; &#x60;list_jira_notification_integration_projects&#x60; returns. | 
 **search** | **string** | Only issue types whose name contains this text, ignoring case. | 

### Return type

[**JiraIssueTypesOut**](JiraIssueTypesOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListJiraNotificationIntegrationProjects

> JiraProjectsOut ListJiraNotificationIntegrationProjects(ctx, integrationId).Search(search).Execute()

List the projects a Jira integration can see



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	search := "search_example" // string | Only projects whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListJiraNotificationIntegrationProjects(context.Background(), integrationId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListJiraNotificationIntegrationProjects``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListJiraNotificationIntegrationProjects`: JiraProjectsOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListJiraNotificationIntegrationProjects`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListJiraNotificationIntegrationProjectsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Only projects whose name contains this text, ignoring case. | 

### Return type

[**JiraProjectsOut**](JiraProjectsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListMsteamsNotificationIntegrationChannels

> MsTeamsChannelsOut ListMsteamsNotificationIntegrationChannels(ctx, integrationId).Search(search).Execute()

List a Microsoft Teams team's channels



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	search := "search_example" // string | Only channels whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListMsteamsNotificationIntegrationChannels(context.Background(), integrationId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListMsteamsNotificationIntegrationChannels``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListMsteamsNotificationIntegrationChannels`: MsTeamsChannelsOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListMsteamsNotificationIntegrationChannels`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMsteamsNotificationIntegrationChannelsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Only channels whose name contains this text, ignoring case. | 

### Return type

[**MsTeamsChannelsOut**](MsTeamsChannelsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListNotificationIntegrations

> []NotificationIntegrationOut ListNotificationIntegrations(ctx).Kind(kind).Search(search).Execute()

List notification integrations



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	kind := openapiclient.NotificationIntegrationKind("jira") // NotificationIntegrationKind | Only integrations with the tool of this kind. (optional)
	search := "search_example" // string | Only integrations whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListNotificationIntegrations(context.Background()).Kind(kind).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListNotificationIntegrations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListNotificationIntegrations`: []NotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListNotificationIntegrations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListNotificationIntegrationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | [**NotificationIntegrationKind**](NotificationIntegrationKind.md) | Only integrations with the tool of this kind. | 
 **search** | **string** | Only integrations whose name contains this text, ignoring case. | 

### Return type

[**[]NotificationIntegrationOut**](NotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListServicenowNotificationIntegrationIncidentFields

> ServiceNowIncidentFieldsOut ListServicenowNotificationIntegrationIncidentFields(ctx, integrationId).Search(search).Execute()

List the incident fields a ServiceNow integration can fill in



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	search := "search_example" // string | Only fields whose label contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListServicenowNotificationIntegrationIncidentFields(context.Background(), integrationId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListServicenowNotificationIntegrationIncidentFields``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListServicenowNotificationIntegrationIncidentFields`: ServiceNowIncidentFieldsOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListServicenowNotificationIntegrationIncidentFields`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListServicenowNotificationIntegrationIncidentFieldsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Only fields whose label contains this text, ignoring case. | 

### Return type

[**ServiceNowIncidentFieldsOut**](ServiceNowIncidentFieldsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSlackNotificationIntegrationChannels

> SlackChannelsOut ListSlackNotificationIntegrationChannels(ctx, integrationId).Search(search).Execute()

List a Slack workspace's channels



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	search := "search_example" // string | Only channels whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ListSlackNotificationIntegrationChannels(context.Background(), integrationId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ListSlackNotificationIntegrationChannels``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSlackNotificationIntegrationChannels`: SlackChannelsOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ListSlackNotificationIntegrationChannels`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListSlackNotificationIntegrationChannelsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Only channels whose name contains this text, ignoring case. | 

### Return type

[**SlackChannelsOut**](SlackChannelsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAzureDevopsNotificationIntegration

> AzureDevopsNotificationIntegrationOut UpdateAzureDevopsNotificationIntegration(ctx, integrationId).AzureDevopsNotificationIntegrationPatch(azureDevopsNotificationIntegrationPatch).Execute()

Update an Azure DevOps integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	azureDevopsNotificationIntegrationPatch := *openapiclient.NewAzureDevopsNotificationIntegrationPatch() // AzureDevopsNotificationIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.UpdateAzureDevopsNotificationIntegration(context.Background(), integrationId).AzureDevopsNotificationIntegrationPatch(azureDevopsNotificationIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.UpdateAzureDevopsNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAzureDevopsNotificationIntegration`: AzureDevopsNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.UpdateAzureDevopsNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAzureDevopsNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **azureDevopsNotificationIntegrationPatch** | [**AzureDevopsNotificationIntegrationPatch**](AzureDevopsNotificationIntegrationPatch.md) |  | 

### Return type

[**AzureDevopsNotificationIntegrationOut**](AzureDevopsNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateDatadogNotificationIntegration

> DatadogNotificationIntegrationOut UpdateDatadogNotificationIntegration(ctx, integrationId).DatadogNotificationIntegrationPatch(datadogNotificationIntegrationPatch).Execute()

Update a Datadog integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	datadogNotificationIntegrationPatch := *openapiclient.NewDatadogNotificationIntegrationPatch() // DatadogNotificationIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.UpdateDatadogNotificationIntegration(context.Background(), integrationId).DatadogNotificationIntegrationPatch(datadogNotificationIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.UpdateDatadogNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateDatadogNotificationIntegration`: DatadogNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.UpdateDatadogNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateDatadogNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **datadogNotificationIntegrationPatch** | [**DatadogNotificationIntegrationPatch**](DatadogNotificationIntegrationPatch.md) |  | 

### Return type

[**DatadogNotificationIntegrationOut**](DatadogNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateJiraNotificationIntegration

> JiraNotificationIntegrationOut UpdateJiraNotificationIntegration(ctx, integrationId).JiraNotificationIntegrationPatch(jiraNotificationIntegrationPatch).Execute()

Update a Jira integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	jiraNotificationIntegrationPatch := *openapiclient.NewJiraNotificationIntegrationPatch() // JiraNotificationIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.UpdateJiraNotificationIntegration(context.Background(), integrationId).JiraNotificationIntegrationPatch(jiraNotificationIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.UpdateJiraNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateJiraNotificationIntegration`: JiraNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.UpdateJiraNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateJiraNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **jiraNotificationIntegrationPatch** | [**JiraNotificationIntegrationPatch**](JiraNotificationIntegrationPatch.md) |  | 

### Return type

[**JiraNotificationIntegrationOut**](JiraNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateOpsgenieNotificationIntegration

> OpsgenieNotificationIntegrationOut UpdateOpsgenieNotificationIntegration(ctx, integrationId).OpsgenieNotificationIntegrationPatch(opsgenieNotificationIntegrationPatch).Execute()

Update an Opsgenie integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	opsgenieNotificationIntegrationPatch := *openapiclient.NewOpsgenieNotificationIntegrationPatch() // OpsgenieNotificationIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.UpdateOpsgenieNotificationIntegration(context.Background(), integrationId).OpsgenieNotificationIntegrationPatch(opsgenieNotificationIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.UpdateOpsgenieNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateOpsgenieNotificationIntegration`: OpsgenieNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.UpdateOpsgenieNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateOpsgenieNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **opsgenieNotificationIntegrationPatch** | [**OpsgenieNotificationIntegrationPatch**](OpsgenieNotificationIntegrationPatch.md) |  | 

### Return type

[**OpsgenieNotificationIntegrationOut**](OpsgenieNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePagerdutyNotificationIntegration

> PagerDutyNotificationIntegrationOut UpdatePagerdutyNotificationIntegration(ctx, integrationId).PagerDutyNotificationIntegrationPatch(pagerDutyNotificationIntegrationPatch).Execute()

Update a PagerDuty integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	pagerDutyNotificationIntegrationPatch := *openapiclient.NewPagerDutyNotificationIntegrationPatch() // PagerDutyNotificationIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.UpdatePagerdutyNotificationIntegration(context.Background(), integrationId).PagerDutyNotificationIntegrationPatch(pagerDutyNotificationIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.UpdatePagerdutyNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePagerdutyNotificationIntegration`: PagerDutyNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.UpdatePagerdutyNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePagerdutyNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pagerDutyNotificationIntegrationPatch** | [**PagerDutyNotificationIntegrationPatch**](PagerDutyNotificationIntegrationPatch.md) |  | 

### Return type

[**PagerDutyNotificationIntegrationOut**](PagerDutyNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateServicenowNotificationIntegration

> ServiceNowNotificationIntegrationOut UpdateServicenowNotificationIntegration(ctx, integrationId).ServiceNowNotificationIntegrationPatch(serviceNowNotificationIntegrationPatch).Execute()

Update a ServiceNow integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	serviceNowNotificationIntegrationPatch := *openapiclient.NewServiceNowNotificationIntegrationPatch() // ServiceNowNotificationIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.UpdateServicenowNotificationIntegration(context.Background(), integrationId).ServiceNowNotificationIntegrationPatch(serviceNowNotificationIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.UpdateServicenowNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateServicenowNotificationIntegration`: ServiceNowNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.UpdateServicenowNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateServicenowNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serviceNowNotificationIntegrationPatch** | [**ServiceNowNotificationIntegrationPatch**](ServiceNowNotificationIntegrationPatch.md) |  | 

### Return type

[**ServiceNowNotificationIntegrationOut**](ServiceNowNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateSlackNotificationSettings

> SlackNotificationSettingsOut UpdateSlackNotificationSettings(ctx, integrationId).SlackNotificationSettingsPatch(slackNotificationSettingsPatch).Execute()

Update a Slack workspace's alert settings



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	slackNotificationSettingsPatch := *openapiclient.NewSlackNotificationSettingsPatch() // SlackNotificationSettingsPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.UpdateSlackNotificationSettings(context.Background(), integrationId).SlackNotificationSettingsPatch(slackNotificationSettingsPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.UpdateSlackNotificationSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateSlackNotificationSettings`: SlackNotificationSettingsOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.UpdateSlackNotificationSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSlackNotificationSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **slackNotificationSettingsPatch** | [**SlackNotificationSettingsPatch**](SlackNotificationSettingsPatch.md) |  | 

### Return type

[**SlackNotificationSettingsOut**](SlackNotificationSettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateWebexNotificationIntegration

> WebexNotificationIntegrationOut UpdateWebexNotificationIntegration(ctx, integrationId).WebexNotificationIntegrationPatch(webexNotificationIntegrationPatch).Execute()

Update a Webex integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the notification integration, as returned when it is created or listed.
	webexNotificationIntegrationPatch := *openapiclient.NewWebexNotificationIntegrationPatch() // WebexNotificationIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.UpdateWebexNotificationIntegration(context.Background(), integrationId).WebexNotificationIntegrationPatch(webexNotificationIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.UpdateWebexNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateWebexNotificationIntegration`: WebexNotificationIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.UpdateWebexNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the notification integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateWebexNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **webexNotificationIntegrationPatch** | [**WebexNotificationIntegrationPatch**](WebexNotificationIntegrationPatch.md) |  | 

### Return type

[**WebexNotificationIntegrationOut**](WebexNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateAzureDevopsNotificationIntegration

> NotificationIntegrationValidationOut ValidateAzureDevopsNotificationIntegration(ctx).AzureDevopsNotificationIntegrationValidateIn(azureDevopsNotificationIntegrationValidateIn).Execute()

Check an Azure DevOps personal access token



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	azureDevopsNotificationIntegrationValidateIn := *openapiclient.NewAzureDevopsNotificationIntegrationValidateIn("Organization_example", "PersonalAccessToken_example") // AzureDevopsNotificationIntegrationValidateIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ValidateAzureDevopsNotificationIntegration(context.Background()).AzureDevopsNotificationIntegrationValidateIn(azureDevopsNotificationIntegrationValidateIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ValidateAzureDevopsNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateAzureDevopsNotificationIntegration`: NotificationIntegrationValidationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ValidateAzureDevopsNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidateAzureDevopsNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **azureDevopsNotificationIntegrationValidateIn** | [**AzureDevopsNotificationIntegrationValidateIn**](AzureDevopsNotificationIntegrationValidateIn.md) |  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateDatadogNotificationIntegration

> NotificationIntegrationValidationOut ValidateDatadogNotificationIntegration(ctx).DatadogNotificationIntegrationValidateIn(datadogNotificationIntegrationValidateIn).Execute()

Check Datadog keys



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	datadogNotificationIntegrationValidateIn := *openapiclient.NewDatadogNotificationIntegrationValidateIn("Site_example", "ApiKey_example", "ApplicationKey_example") // DatadogNotificationIntegrationValidateIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ValidateDatadogNotificationIntegration(context.Background()).DatadogNotificationIntegrationValidateIn(datadogNotificationIntegrationValidateIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ValidateDatadogNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateDatadogNotificationIntegration`: NotificationIntegrationValidationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ValidateDatadogNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidateDatadogNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **datadogNotificationIntegrationValidateIn** | [**DatadogNotificationIntegrationValidateIn**](DatadogNotificationIntegrationValidateIn.md) |  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateJiraNotificationIntegration

> NotificationIntegrationValidationOut ValidateJiraNotificationIntegration(ctx).JiraNotificationIntegrationValidateIn(jiraNotificationIntegrationValidateIn).Execute()

Check Jira sign-in details



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	jiraNotificationIntegrationValidateIn := *openapiclient.NewJiraNotificationIntegrationValidateIn("ServerUrl_example", "Token_example") // JiraNotificationIntegrationValidateIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ValidateJiraNotificationIntegration(context.Background()).JiraNotificationIntegrationValidateIn(jiraNotificationIntegrationValidateIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ValidateJiraNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateJiraNotificationIntegration`: NotificationIntegrationValidationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ValidateJiraNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidateJiraNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jiraNotificationIntegrationValidateIn** | [**JiraNotificationIntegrationValidateIn**](JiraNotificationIntegrationValidateIn.md) |  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateOpsgenieNotificationIntegration

> NotificationIntegrationValidationOut ValidateOpsgenieNotificationIntegration(ctx).OpsgenieNotificationIntegrationValidateIn(opsgenieNotificationIntegrationValidateIn).Execute()

Check an Opsgenie API key



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	opsgenieNotificationIntegrationValidateIn := *openapiclient.NewOpsgenieNotificationIntegrationValidateIn("ApiKey_example", openapiclient.OpsgenieRegion("us")) // OpsgenieNotificationIntegrationValidateIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ValidateOpsgenieNotificationIntegration(context.Background()).OpsgenieNotificationIntegrationValidateIn(opsgenieNotificationIntegrationValidateIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ValidateOpsgenieNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateOpsgenieNotificationIntegration`: NotificationIntegrationValidationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ValidateOpsgenieNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidateOpsgenieNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **opsgenieNotificationIntegrationValidateIn** | [**OpsgenieNotificationIntegrationValidateIn**](OpsgenieNotificationIntegrationValidateIn.md) |  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidatePagerdutyNotificationIntegration

> NotificationIntegrationValidationOut ValidatePagerdutyNotificationIntegration(ctx).PagerDutyNotificationIntegrationValidateIn(pagerDutyNotificationIntegrationValidateIn).Execute()

Check a PagerDuty routing key



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	pagerDutyNotificationIntegrationValidateIn := *openapiclient.NewPagerDutyNotificationIntegrationValidateIn("RoutingKey_example") // PagerDutyNotificationIntegrationValidateIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ValidatePagerdutyNotificationIntegration(context.Background()).PagerDutyNotificationIntegrationValidateIn(pagerDutyNotificationIntegrationValidateIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ValidatePagerdutyNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidatePagerdutyNotificationIntegration`: NotificationIntegrationValidationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ValidatePagerdutyNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidatePagerdutyNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pagerDutyNotificationIntegrationValidateIn** | [**PagerDutyNotificationIntegrationValidateIn**](PagerDutyNotificationIntegrationValidateIn.md) |  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateServicenowNotificationIntegration

> NotificationIntegrationValidationOut ValidateServicenowNotificationIntegration(ctx).ServiceNowNotificationIntegrationValidateIn(serviceNowNotificationIntegrationValidateIn).Execute()

Check ServiceNow sign-in details



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	serviceNowNotificationIntegrationValidateIn := *openapiclient.NewServiceNowNotificationIntegrationValidateIn("InstanceName_example") // ServiceNowNotificationIntegrationValidateIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ValidateServicenowNotificationIntegration(context.Background()).ServiceNowNotificationIntegrationValidateIn(serviceNowNotificationIntegrationValidateIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ValidateServicenowNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateServicenowNotificationIntegration`: NotificationIntegrationValidationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ValidateServicenowNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidateServicenowNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **serviceNowNotificationIntegrationValidateIn** | [**ServiceNowNotificationIntegrationValidateIn**](ServiceNowNotificationIntegrationValidateIn.md) |  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateWebexNotificationIntegration

> NotificationIntegrationValidationOut ValidateWebexNotificationIntegration(ctx).WebexNotificationIntegrationValidateIn(webexNotificationIntegrationValidateIn).Execute()

Check a Webex bot token



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/monte-carlo-data/mc-sdk-go/montecarlo"
)

func main() {
	webexNotificationIntegrationValidateIn := *openapiclient.NewWebexNotificationIntegrationValidateIn("BotToken_example") // WebexNotificationIntegrationValidateIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ValidateWebexNotificationIntegration(context.Background()).WebexNotificationIntegrationValidateIn(webexNotificationIntegrationValidateIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ValidateWebexNotificationIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateWebexNotificationIntegration`: NotificationIntegrationValidationOut
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ValidateWebexNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidateWebexNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webexNotificationIntegrationValidateIn** | [**WebexNotificationIntegrationValidateIn**](WebexNotificationIntegrationValidateIn.md) |  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

