# \CodeRepositoriesAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAzureDevopsCodeRepositoryIntegration**](CodeRepositoriesAPI.md#CreateAzureDevopsCodeRepositoryIntegration) | **Post** /api/v2/code-repositories/integrations/azure-devops | Create an Azure DevOps integration
[**DeleteAzureDevopsCodeRepositoryIntegration**](CodeRepositoriesAPI.md#DeleteAzureDevopsCodeRepositoryIntegration) | **Delete** /api/v2/code-repositories/integrations/azure-devops/{integration_id} | Delete an Azure DevOps integration
[**DeleteAzureDevopsCodeRepositorySettings**](CodeRepositoriesAPI.md#DeleteAzureDevopsCodeRepositorySettings) | **Delete** /api/v2/code-repositories/integrations/azure-devops/{integration_id}/settings | Reset an Azure DevOps integration&#39;s settings
[**DeleteBitbucketCodeRepositoryIntegration**](CodeRepositoriesAPI.md#DeleteBitbucketCodeRepositoryIntegration) | **Delete** /api/v2/code-repositories/integrations/bitbucket/{integration_id} | Delete a Bitbucket integration
[**DeleteBitbucketCodeRepositorySettings**](CodeRepositoriesAPI.md#DeleteBitbucketCodeRepositorySettings) | **Delete** /api/v2/code-repositories/integrations/bitbucket/{integration_id}/settings | Reset a Bitbucket integration&#39;s settings
[**DeleteCodeRepositoryIntegration**](CodeRepositoriesAPI.md#DeleteCodeRepositoryIntegration) | **Delete** /api/v2/code-repositories/integrations/{integration_id} | Delete a code repository integration
[**DeleteGithubCodeRepositoryIntegration**](CodeRepositoriesAPI.md#DeleteGithubCodeRepositoryIntegration) | **Delete** /api/v2/code-repositories/integrations/github/{integration_id} | Delete a GitHub integration
[**DeleteGithubCodeRepositorySettings**](CodeRepositoriesAPI.md#DeleteGithubCodeRepositorySettings) | **Delete** /api/v2/code-repositories/integrations/github/{integration_id}/settings | Reset a GitHub integration&#39;s settings
[**DeleteGitlabCodeRepositoryIntegration**](CodeRepositoriesAPI.md#DeleteGitlabCodeRepositoryIntegration) | **Delete** /api/v2/code-repositories/integrations/gitlab/{integration_id} | Delete a GitLab integration
[**DeleteGitlabCodeRepositorySettings**](CodeRepositoriesAPI.md#DeleteGitlabCodeRepositorySettings) | **Delete** /api/v2/code-repositories/integrations/gitlab/{integration_id}/settings | Reset a GitLab integration&#39;s settings
[**GetAzureDevopsCodeRepositoryIntegration**](CodeRepositoriesAPI.md#GetAzureDevopsCodeRepositoryIntegration) | **Get** /api/v2/code-repositories/integrations/azure-devops/{integration_id} | Get an Azure DevOps integration
[**GetAzureDevopsCodeRepositorySettings**](CodeRepositoriesAPI.md#GetAzureDevopsCodeRepositorySettings) | **Get** /api/v2/code-repositories/integrations/azure-devops/{integration_id}/settings | Get an Azure DevOps integration&#39;s settings
[**GetBitbucketCodeRepositoryIntegration**](CodeRepositoriesAPI.md#GetBitbucketCodeRepositoryIntegration) | **Get** /api/v2/code-repositories/integrations/bitbucket/{integration_id} | Get a Bitbucket integration
[**GetBitbucketCodeRepositorySettings**](CodeRepositoriesAPI.md#GetBitbucketCodeRepositorySettings) | **Get** /api/v2/code-repositories/integrations/bitbucket/{integration_id}/settings | Get a Bitbucket integration&#39;s settings
[**GetCodeRepositoryIntegration**](CodeRepositoriesAPI.md#GetCodeRepositoryIntegration) | **Get** /api/v2/code-repositories/integrations/{integration_id} | Get a code repository integration
[**GetGithubCodeRepositoryInstallUrl**](CodeRepositoriesAPI.md#GetGithubCodeRepositoryInstallUrl) | **Get** /api/v2/code-repositories/integrations/github/install-url | Get the GitHub app install URL
[**GetGithubCodeRepositoryIntegration**](CodeRepositoriesAPI.md#GetGithubCodeRepositoryIntegration) | **Get** /api/v2/code-repositories/integrations/github/{integration_id} | Get a GitHub integration
[**GetGithubCodeRepositorySettings**](CodeRepositoriesAPI.md#GetGithubCodeRepositorySettings) | **Get** /api/v2/code-repositories/integrations/github/{integration_id}/settings | Get a GitHub integration&#39;s settings
[**GetGitlabCodeRepositoryIntegration**](CodeRepositoriesAPI.md#GetGitlabCodeRepositoryIntegration) | **Get** /api/v2/code-repositories/integrations/gitlab/{integration_id} | Get a GitLab integration
[**GetGitlabCodeRepositorySettings**](CodeRepositoriesAPI.md#GetGitlabCodeRepositorySettings) | **Get** /api/v2/code-repositories/integrations/gitlab/{integration_id}/settings | Get a GitLab integration&#39;s settings
[**ListAzureDevopsCodeRepositoryProjects**](CodeRepositoriesAPI.md#ListAzureDevopsCodeRepositoryProjects) | **Get** /api/v2/code-repositories/integrations/azure-devops/{integration_id}/available-repositories | List the Azure DevOps repositories an integration can see
[**ListBitbucketCodeRepositoryRepos**](CodeRepositoriesAPI.md#ListBitbucketCodeRepositoryRepos) | **Get** /api/v2/code-repositories/integrations/bitbucket/{integration_id}/available-repositories | List the repositories in a Bitbucket workspace
[**ListCodeRepositoryIntegrations**](CodeRepositoriesAPI.md#ListCodeRepositoryIntegrations) | **Get** /api/v2/code-repositories/integrations | List code repository integrations
[**ListGitlabCodeRepositoryProjects**](CodeRepositoriesAPI.md#ListGitlabCodeRepositoryProjects) | **Get** /api/v2/code-repositories/integrations/gitlab/{integration_id}/available-repositories | List the GitLab projects an integration can see
[**UpdateAzureDevopsCodeRepositoryIntegration**](CodeRepositoriesAPI.md#UpdateAzureDevopsCodeRepositoryIntegration) | **Patch** /api/v2/code-repositories/integrations/azure-devops/{integration_id} | Update an Azure DevOps integration
[**UpdateAzureDevopsCodeRepositorySettings**](CodeRepositoriesAPI.md#UpdateAzureDevopsCodeRepositorySettings) | **Patch** /api/v2/code-repositories/integrations/azure-devops/{integration_id}/settings | Update an Azure DevOps integration&#39;s settings
[**UpdateBitbucketCodeRepositorySettings**](CodeRepositoriesAPI.md#UpdateBitbucketCodeRepositorySettings) | **Patch** /api/v2/code-repositories/integrations/bitbucket/{integration_id}/settings | Update a Bitbucket integration&#39;s settings
[**UpdateGithubCodeRepositoryIntegration**](CodeRepositoriesAPI.md#UpdateGithubCodeRepositoryIntegration) | **Patch** /api/v2/code-repositories/integrations/github/{integration_id} | Update a GitHub integration
[**UpdateGithubCodeRepositorySettings**](CodeRepositoriesAPI.md#UpdateGithubCodeRepositorySettings) | **Patch** /api/v2/code-repositories/integrations/github/{integration_id}/settings | Update a GitHub integration&#39;s settings
[**UpdateGitlabCodeRepositoryIntegration**](CodeRepositoriesAPI.md#UpdateGitlabCodeRepositoryIntegration) | **Patch** /api/v2/code-repositories/integrations/gitlab/{integration_id} | Update a GitLab integration
[**UpdateGitlabCodeRepositorySettings**](CodeRepositoriesAPI.md#UpdateGitlabCodeRepositorySettings) | **Patch** /api/v2/code-repositories/integrations/gitlab/{integration_id}/settings | Update a GitLab integration&#39;s settings



## CreateAzureDevopsCodeRepositoryIntegration

> CodeRepositoryIntegrationOut CreateAzureDevopsCodeRepositoryIntegration(ctx).AzureDevopsCodeRepositoryIntegrationIn(azureDevopsCodeRepositoryIntegrationIn).Execute()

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
	azureDevopsCodeRepositoryIntegrationIn := *openapiclient.NewAzureDevopsCodeRepositoryIntegrationIn("Organization_example", "PersonalAccessToken_example") // AzureDevopsCodeRepositoryIntegrationIn | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.CreateAzureDevopsCodeRepositoryIntegration(context.Background()).AzureDevopsCodeRepositoryIntegrationIn(azureDevopsCodeRepositoryIntegrationIn).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.CreateAzureDevopsCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAzureDevopsCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.CreateAzureDevopsCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAzureDevopsCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **azureDevopsCodeRepositoryIntegrationIn** | [**AzureDevopsCodeRepositoryIntegrationIn**](AzureDevopsCodeRepositoryIntegrationIn.md) |  | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteAzureDevopsCodeRepositoryIntegration

> DeleteAzureDevopsCodeRepositoryIntegration(ctx, integrationId).Execute()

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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteAzureDevopsCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteAzureDevopsCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAzureDevopsCodeRepositoryIntegrationRequest struct via the builder pattern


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


## DeleteAzureDevopsCodeRepositorySettings

> DeleteAzureDevopsCodeRepositorySettings(ctx, integrationId).Execute()

Reset an Azure DevOps integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteAzureDevopsCodeRepositorySettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteAzureDevopsCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAzureDevopsCodeRepositorySettingsRequest struct via the builder pattern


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


## DeleteBitbucketCodeRepositoryIntegration

> DeleteBitbucketCodeRepositoryIntegration(ctx, integrationId).Execute()

Delete a Bitbucket integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteBitbucketCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteBitbucketCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteBitbucketCodeRepositoryIntegrationRequest struct via the builder pattern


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


## DeleteBitbucketCodeRepositorySettings

> DeleteBitbucketCodeRepositorySettings(ctx, integrationId).Execute()

Reset a Bitbucket integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteBitbucketCodeRepositorySettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteBitbucketCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteBitbucketCodeRepositorySettingsRequest struct via the builder pattern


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


## DeleteCodeRepositoryIntegration

> DeleteCodeRepositoryIntegration(ctx, integrationId).Execute()

Delete a code repository integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteCodeRepositoryIntegrationRequest struct via the builder pattern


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


## DeleteGithubCodeRepositoryIntegration

> DeleteGithubCodeRepositoryIntegration(ctx, integrationId).Execute()

Delete a GitHub integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteGithubCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteGithubCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteGithubCodeRepositoryIntegrationRequest struct via the builder pattern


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


## DeleteGithubCodeRepositorySettings

> DeleteGithubCodeRepositorySettings(ctx, integrationId).Execute()

Reset a GitHub integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteGithubCodeRepositorySettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteGithubCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteGithubCodeRepositorySettingsRequest struct via the builder pattern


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


## DeleteGitlabCodeRepositoryIntegration

> DeleteGitlabCodeRepositoryIntegration(ctx, integrationId).Execute()

Delete a GitLab integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteGitlabCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteGitlabCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteGitlabCodeRepositoryIntegrationRequest struct via the builder pattern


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


## DeleteGitlabCodeRepositorySettings

> DeleteGitlabCodeRepositorySettings(ctx, integrationId).Execute()

Reset a GitLab integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CodeRepositoriesAPI.DeleteGitlabCodeRepositorySettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.DeleteGitlabCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteGitlabCodeRepositorySettingsRequest struct via the builder pattern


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


## GetAzureDevopsCodeRepositoryIntegration

> CodeRepositoryIntegrationOut GetAzureDevopsCodeRepositoryIntegration(ctx, integrationId).Execute()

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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetAzureDevopsCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetAzureDevopsCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAzureDevopsCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetAzureDevopsCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAzureDevopsCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAzureDevopsCodeRepositorySettings

> AzureDevopsCodeRepositorySettingsOut GetAzureDevopsCodeRepositorySettings(ctx, integrationId).Execute()

Get an Azure DevOps integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetAzureDevopsCodeRepositorySettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetAzureDevopsCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAzureDevopsCodeRepositorySettings`: AzureDevopsCodeRepositorySettingsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetAzureDevopsCodeRepositorySettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAzureDevopsCodeRepositorySettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AzureDevopsCodeRepositorySettingsOut**](AzureDevopsCodeRepositorySettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBitbucketCodeRepositoryIntegration

> CodeRepositoryIntegrationOut GetBitbucketCodeRepositoryIntegration(ctx, integrationId).Execute()

Get a Bitbucket integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetBitbucketCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetBitbucketCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBitbucketCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetBitbucketCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBitbucketCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBitbucketCodeRepositorySettings

> BitbucketCodeRepositorySettingsOut GetBitbucketCodeRepositorySettings(ctx, integrationId).Execute()

Get a Bitbucket integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetBitbucketCodeRepositorySettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetBitbucketCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBitbucketCodeRepositorySettings`: BitbucketCodeRepositorySettingsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetBitbucketCodeRepositorySettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBitbucketCodeRepositorySettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BitbucketCodeRepositorySettingsOut**](BitbucketCodeRepositorySettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCodeRepositoryIntegration

> CodeRepositoryIntegrationOut GetCodeRepositoryIntegration(ctx, integrationId).Execute()

Get a code repository integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetGithubCodeRepositoryInstallUrl

> GithubCodeRepositoryInstallUrlOut GetGithubCodeRepositoryInstallUrl(ctx).Execute()

Get the GitHub app install URL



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
	resp, r, err := apiClient.CodeRepositoriesAPI.GetGithubCodeRepositoryInstallUrl(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetGithubCodeRepositoryInstallUrl``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetGithubCodeRepositoryInstallUrl`: GithubCodeRepositoryInstallUrlOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetGithubCodeRepositoryInstallUrl`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetGithubCodeRepositoryInstallUrlRequest struct via the builder pattern


### Return type

[**GithubCodeRepositoryInstallUrlOut**](GithubCodeRepositoryInstallUrlOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetGithubCodeRepositoryIntegration

> CodeRepositoryIntegrationOut GetGithubCodeRepositoryIntegration(ctx, integrationId).Execute()

Get a GitHub integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetGithubCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetGithubCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetGithubCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetGithubCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetGithubCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetGithubCodeRepositorySettings

> GithubCodeRepositorySettingsOut GetGithubCodeRepositorySettings(ctx, integrationId).Execute()

Get a GitHub integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetGithubCodeRepositorySettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetGithubCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetGithubCodeRepositorySettings`: GithubCodeRepositorySettingsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetGithubCodeRepositorySettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetGithubCodeRepositorySettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GithubCodeRepositorySettingsOut**](GithubCodeRepositorySettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetGitlabCodeRepositoryIntegration

> CodeRepositoryIntegrationOut GetGitlabCodeRepositoryIntegration(ctx, integrationId).Execute()

Get a GitLab integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetGitlabCodeRepositoryIntegration(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetGitlabCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetGitlabCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetGitlabCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetGitlabCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetGitlabCodeRepositorySettings

> GitlabCodeRepositorySettingsOut GetGitlabCodeRepositorySettings(ctx, integrationId).Execute()

Get a GitLab integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.GetGitlabCodeRepositorySettings(context.Background(), integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.GetGitlabCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetGitlabCodeRepositorySettings`: GitlabCodeRepositorySettingsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.GetGitlabCodeRepositorySettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetGitlabCodeRepositorySettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GitlabCodeRepositorySettingsOut**](GitlabCodeRepositorySettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAzureDevopsCodeRepositoryProjects

> AzureDevopsAvailableRepositoriesOut ListAzureDevopsCodeRepositoryProjects(ctx, integrationId).Search(search).Execute()

List the Azure DevOps repositories an integration can see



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	search := "search_example" // string | Only repositories whose name, or whose project's name, contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.ListAzureDevopsCodeRepositoryProjects(context.Background(), integrationId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.ListAzureDevopsCodeRepositoryProjects``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAzureDevopsCodeRepositoryProjects`: AzureDevopsAvailableRepositoriesOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.ListAzureDevopsCodeRepositoryProjects`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAzureDevopsCodeRepositoryProjectsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Only repositories whose name, or whose project&#39;s name, contains this text, ignoring case. | 

### Return type

[**AzureDevopsAvailableRepositoriesOut**](AzureDevopsAvailableRepositoriesOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListBitbucketCodeRepositoryRepos

> BitbucketAvailableRepositoriesOut ListBitbucketCodeRepositoryRepos(ctx, integrationId).Workspace(workspace).Search(search).Execute()

List the repositories in a Bitbucket workspace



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	workspace := "workspace_example" // string | The workspace's slug, as in its Bitbucket address, such as `acme`.
	search := "search_example" // string | Only repositories whose name contains this text, ignoring case. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.ListBitbucketCodeRepositoryRepos(context.Background(), integrationId).Workspace(workspace).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.ListBitbucketCodeRepositoryRepos``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListBitbucketCodeRepositoryRepos`: BitbucketAvailableRepositoriesOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.ListBitbucketCodeRepositoryRepos`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListBitbucketCodeRepositoryReposRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **workspace** | **string** | The workspace&#39;s slug, as in its Bitbucket address, such as &#x60;acme&#x60;. | 
 **search** | **string** | Only repositories whose name contains this text, ignoring case. | 

### Return type

[**BitbucketAvailableRepositoriesOut**](BitbucketAvailableRepositoriesOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListCodeRepositoryIntegrations

> []CodeRepositoryIntegrationOut ListCodeRepositoryIntegrations(ctx).Type_(type_).Execute()

List code repository integrations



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
	type_ := openapiclient.CodeRepositoryProvider("github") // CodeRepositoryProvider | Only integrations on this code host. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.ListCodeRepositoryIntegrations(context.Background()).Type_(type_).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.ListCodeRepositoryIntegrations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListCodeRepositoryIntegrations`: []CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.ListCodeRepositoryIntegrations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListCodeRepositoryIntegrationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type_** | [**CodeRepositoryProvider**](CodeRepositoryProvider.md) | Only integrations on this code host. | 

### Return type

[**[]CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListGitlabCodeRepositoryProjects

> GitlabAvailableProjectsOut ListGitlabCodeRepositoryProjects(ctx, integrationId).Search(search).Execute()

List the GitLab projects an integration can see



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	search := "search_example" // string | Only projects whose name or path contains this text. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.ListGitlabCodeRepositoryProjects(context.Background(), integrationId).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.ListGitlabCodeRepositoryProjects``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListGitlabCodeRepositoryProjects`: GitlabAvailableProjectsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.ListGitlabCodeRepositoryProjects`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListGitlabCodeRepositoryProjectsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Only projects whose name or path contains this text. | 

### Return type

[**GitlabAvailableProjectsOut**](GitlabAvailableProjectsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAzureDevopsCodeRepositoryIntegration

> CodeRepositoryIntegrationOut UpdateAzureDevopsCodeRepositoryIntegration(ctx, integrationId).AzureDevopsCodeRepositoryIntegrationPatch(azureDevopsCodeRepositoryIntegrationPatch).Execute()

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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	azureDevopsCodeRepositoryIntegrationPatch := *openapiclient.NewAzureDevopsCodeRepositoryIntegrationPatch() // AzureDevopsCodeRepositoryIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.UpdateAzureDevopsCodeRepositoryIntegration(context.Background(), integrationId).AzureDevopsCodeRepositoryIntegrationPatch(azureDevopsCodeRepositoryIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.UpdateAzureDevopsCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAzureDevopsCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.UpdateAzureDevopsCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAzureDevopsCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **azureDevopsCodeRepositoryIntegrationPatch** | [**AzureDevopsCodeRepositoryIntegrationPatch**](AzureDevopsCodeRepositoryIntegrationPatch.md) |  | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAzureDevopsCodeRepositorySettings

> AzureDevopsCodeRepositorySettingsOut UpdateAzureDevopsCodeRepositorySettings(ctx, integrationId).AzureDevopsCodeRepositorySettingsPatch(azureDevopsCodeRepositorySettingsPatch).Execute()

Update an Azure DevOps integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	azureDevopsCodeRepositorySettingsPatch := *openapiclient.NewAzureDevopsCodeRepositorySettingsPatch() // AzureDevopsCodeRepositorySettingsPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.UpdateAzureDevopsCodeRepositorySettings(context.Background(), integrationId).AzureDevopsCodeRepositorySettingsPatch(azureDevopsCodeRepositorySettingsPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.UpdateAzureDevopsCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAzureDevopsCodeRepositorySettings`: AzureDevopsCodeRepositorySettingsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.UpdateAzureDevopsCodeRepositorySettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAzureDevopsCodeRepositorySettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **azureDevopsCodeRepositorySettingsPatch** | [**AzureDevopsCodeRepositorySettingsPatch**](AzureDevopsCodeRepositorySettingsPatch.md) |  | 

### Return type

[**AzureDevopsCodeRepositorySettingsOut**](AzureDevopsCodeRepositorySettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateBitbucketCodeRepositorySettings

> BitbucketCodeRepositorySettingsOut UpdateBitbucketCodeRepositorySettings(ctx, integrationId).BitbucketCodeRepositorySettingsPatch(bitbucketCodeRepositorySettingsPatch).Execute()

Update a Bitbucket integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	bitbucketCodeRepositorySettingsPatch := *openapiclient.NewBitbucketCodeRepositorySettingsPatch() // BitbucketCodeRepositorySettingsPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.UpdateBitbucketCodeRepositorySettings(context.Background(), integrationId).BitbucketCodeRepositorySettingsPatch(bitbucketCodeRepositorySettingsPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.UpdateBitbucketCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateBitbucketCodeRepositorySettings`: BitbucketCodeRepositorySettingsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.UpdateBitbucketCodeRepositorySettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateBitbucketCodeRepositorySettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **bitbucketCodeRepositorySettingsPatch** | [**BitbucketCodeRepositorySettingsPatch**](BitbucketCodeRepositorySettingsPatch.md) |  | 

### Return type

[**BitbucketCodeRepositorySettingsOut**](BitbucketCodeRepositorySettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateGithubCodeRepositoryIntegration

> CodeRepositoryIntegrationOut UpdateGithubCodeRepositoryIntegration(ctx, integrationId).CodeRepositoryIntegrationPatch(codeRepositoryIntegrationPatch).Execute()

Update a GitHub integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	codeRepositoryIntegrationPatch := *openapiclient.NewCodeRepositoryIntegrationPatch() // CodeRepositoryIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.UpdateGithubCodeRepositoryIntegration(context.Background(), integrationId).CodeRepositoryIntegrationPatch(codeRepositoryIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.UpdateGithubCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateGithubCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.UpdateGithubCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateGithubCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **codeRepositoryIntegrationPatch** | [**CodeRepositoryIntegrationPatch**](CodeRepositoryIntegrationPatch.md) |  | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateGithubCodeRepositorySettings

> GithubCodeRepositorySettingsOut UpdateGithubCodeRepositorySettings(ctx, integrationId).GithubCodeRepositorySettingsPatch(githubCodeRepositorySettingsPatch).Execute()

Update a GitHub integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	githubCodeRepositorySettingsPatch := *openapiclient.NewGithubCodeRepositorySettingsPatch() // GithubCodeRepositorySettingsPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.UpdateGithubCodeRepositorySettings(context.Background(), integrationId).GithubCodeRepositorySettingsPatch(githubCodeRepositorySettingsPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.UpdateGithubCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateGithubCodeRepositorySettings`: GithubCodeRepositorySettingsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.UpdateGithubCodeRepositorySettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateGithubCodeRepositorySettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **githubCodeRepositorySettingsPatch** | [**GithubCodeRepositorySettingsPatch**](GithubCodeRepositorySettingsPatch.md) |  | 

### Return type

[**GithubCodeRepositorySettingsOut**](GithubCodeRepositorySettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateGitlabCodeRepositoryIntegration

> CodeRepositoryIntegrationOut UpdateGitlabCodeRepositoryIntegration(ctx, integrationId).CodeRepositoryIntegrationPatch(codeRepositoryIntegrationPatch).Execute()

Update a GitLab integration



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	codeRepositoryIntegrationPatch := *openapiclient.NewCodeRepositoryIntegrationPatch() // CodeRepositoryIntegrationPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.UpdateGitlabCodeRepositoryIntegration(context.Background(), integrationId).CodeRepositoryIntegrationPatch(codeRepositoryIntegrationPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.UpdateGitlabCodeRepositoryIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateGitlabCodeRepositoryIntegration`: CodeRepositoryIntegrationOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.UpdateGitlabCodeRepositoryIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateGitlabCodeRepositoryIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **codeRepositoryIntegrationPatch** | [**CodeRepositoryIntegrationPatch**](CodeRepositoryIntegrationPatch.md) |  | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateGitlabCodeRepositorySettings

> GitlabCodeRepositorySettingsOut UpdateGitlabCodeRepositorySettings(ctx, integrationId).GitlabCodeRepositorySettingsPatch(gitlabCodeRepositorySettingsPatch).Execute()

Update a GitLab integration's settings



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
	integrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the code repository integration, as returned when it is created or listed.
	gitlabCodeRepositorySettingsPatch := *openapiclient.NewGitlabCodeRepositorySettingsPatch() // GitlabCodeRepositorySettingsPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CodeRepositoriesAPI.UpdateGitlabCodeRepositorySettings(context.Background(), integrationId).GitlabCodeRepositorySettingsPatch(gitlabCodeRepositorySettingsPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CodeRepositoriesAPI.UpdateGitlabCodeRepositorySettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateGitlabCodeRepositorySettings`: GitlabCodeRepositorySettingsOut
	fmt.Fprintf(os.Stdout, "Response from `CodeRepositoriesAPI.UpdateGitlabCodeRepositorySettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**integrationId** | **string** | Id of the code repository integration, as returned when it is created or listed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateGitlabCodeRepositorySettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **gitlabCodeRepositorySettingsPatch** | [**GitlabCodeRepositorySettingsPatch**](GitlabCodeRepositorySettingsPatch.md) |  | 

### Return type

[**GitlabCodeRepositorySettingsOut**](GitlabCodeRepositorySettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

