# RankVectors::ContentVerificationApi

All URIs are relative to *https://api.rankvectors.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_page_changes**](ContentVerificationApi.md#get_page_changes) | **GET** /api/projects/{projectId}/changes | Get page changes |
| [**verify_content**](ContentVerificationApi.md#verify_content) | **POST** /api/projects/{projectId}/verify-content | Verify page content |


## get_page_changes

> <GetPageChanges200Response> get_page_changes(project_id, opts)

Get page changes

Get change history for pages in a project

### Examples

```ruby
require 'time'
require 'rankvectors'
# setup authorization
RankVectors.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = RankVectors::ContentVerificationApi.new
project_id = 'proj-123' # String | Unique identifier for the project
opts = {
  status: 'new', # String | Filter by change status
  page_id: 'page_id_example', # String | Filter by page ID
  limit: 56 # Integer | Results per page
}

begin
  # Get page changes
  result = api_instance.get_page_changes(project_id, opts)
  p result
rescue RankVectors::ApiError => e
  puts "Error when calling ContentVerificationApi->get_page_changes: #{e}"
end
```

#### Using the get_page_changes_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPageChanges200Response>, Integer, Hash)> get_page_changes_with_http_info(project_id, opts)

```ruby
begin
  # Get page changes
  data, status_code, headers = api_instance.get_page_changes_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPageChanges200Response>
rescue RankVectors::ApiError => e
  puts "Error when calling ContentVerificationApi->get_page_changes_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **status** | **String** | Filter by change status | [optional] |
| **page_id** | **String** | Filter by page ID | [optional] |
| **limit** | **Integer** | Results per page | [optional][default to 50] |

### Return type

[**GetPageChanges200Response**](GetPageChanges200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## verify_content

> <VerifyContent200Response> verify_content(project_id, verify_content_request)

Verify page content

Check if page content has changed since last crawl

### Examples

```ruby
require 'time'
require 'rankvectors'
# setup authorization
RankVectors.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = RankVectors::ContentVerificationApi.new
project_id = 'proj-123' # String | Unique identifier for the project
verify_content_request = RankVectors::VerifyContentRequest.new({page_url: 'https://example.com/page', suggestion_id: 'sugg-123'}) # VerifyContentRequest | 

begin
  # Verify page content
  result = api_instance.verify_content(project_id, verify_content_request)
  p result
rescue RankVectors::ApiError => e
  puts "Error when calling ContentVerificationApi->verify_content: #{e}"
end
```

#### Using the verify_content_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<VerifyContent200Response>, Integer, Hash)> verify_content_with_http_info(project_id, verify_content_request)

```ruby
begin
  # Verify page content
  data, status_code, headers = api_instance.verify_content_with_http_info(project_id, verify_content_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <VerifyContent200Response>
rescue RankVectors::ApiError => e
  puts "Error when calling ContentVerificationApi->verify_content_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **verify_content_request** | [**VerifyContentRequest**](VerifyContentRequest.md) |  |  |

### Return type

[**VerifyContent200Response**](VerifyContent200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

