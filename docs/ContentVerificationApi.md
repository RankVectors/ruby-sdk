# OpenapiClient::ContentVerificationApi

All URIs are relative to *https://api.rankvectors.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**verify_content**](ContentVerificationApi.md#verify_content) | **POST** /api/projects/{projectId}/verify-content | Verify page content |


## verify_content

> <VerifyContent200Response> verify_content(project_id, verify_content_request)

Verify page content

Check if page content has changed since last crawl

### Examples

```ruby
require 'time'
require 'openapi_client'
# setup authorization
OpenapiClient.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = OpenapiClient::ContentVerificationApi.new
project_id = 'proj-123' # String | Unique identifier for the project
verify_content_request = OpenapiClient::VerifyContentRequest.new({page_url: 'https://example.com/page', suggestion_id: 'sugg-123'}) # VerifyContentRequest | 

begin
  # Verify page content
  result = api_instance.verify_content(project_id, verify_content_request)
  p result
rescue OpenapiClient::ApiError => e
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
rescue OpenapiClient::ApiError => e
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

