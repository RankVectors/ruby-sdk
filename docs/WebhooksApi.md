# OpenapiClient::WebhooksApi

All URIs are relative to *https://api.rankvectors.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_implementation_instructions**](WebhooksApi.md#get_implementation_instructions) | **GET** /api/webhook/implement-link | Get implementation instructions |
| [**report_implementation_status**](WebhooksApi.md#report_implementation_status) | **POST** /api/webhook/implement-link | Report implementation status |


## get_implementation_instructions

> <ImplementationInstructions> get_implementation_instructions(suggestion_id)

Get implementation instructions

Get step-by-step instructions for implementing a link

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

api_instance = OpenapiClient::WebhooksApi.new
suggestion_id = 'sugg-123' # String | ID of the suggestion to implement

begin
  # Get implementation instructions
  result = api_instance.get_implementation_instructions(suggestion_id)
  p result
rescue OpenapiClient::ApiError => e
  puts "Error when calling WebhooksApi->get_implementation_instructions: #{e}"
end
```

#### Using the get_implementation_instructions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ImplementationInstructions>, Integer, Hash)> get_implementation_instructions_with_http_info(suggestion_id)

```ruby
begin
  # Get implementation instructions
  data, status_code, headers = api_instance.get_implementation_instructions_with_http_info(suggestion_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ImplementationInstructions>
rescue OpenapiClient::ApiError => e
  puts "Error when calling WebhooksApi->get_implementation_instructions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **suggestion_id** | **String** | ID of the suggestion to implement |  |

### Return type

[**ImplementationInstructions**](ImplementationInstructions.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## report_implementation_status

> <ReportImplementationStatus200Response> report_implementation_status(report_implementation_status_request)

Report implementation status

Report the status of a link implementation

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

api_instance = OpenapiClient::WebhooksApi.new
report_implementation_status_request = OpenapiClient::ReportImplementationStatusRequest.new({suggestion_id: 'sugg-123', api_key: 'rv_1234567890abcdef', status: 'success'}) # ReportImplementationStatusRequest | 

begin
  # Report implementation status
  result = api_instance.report_implementation_status(report_implementation_status_request)
  p result
rescue OpenapiClient::ApiError => e
  puts "Error when calling WebhooksApi->report_implementation_status: #{e}"
end
```

#### Using the report_implementation_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ReportImplementationStatus200Response>, Integer, Hash)> report_implementation_status_with_http_info(report_implementation_status_request)

```ruby
begin
  # Report implementation status
  data, status_code, headers = api_instance.report_implementation_status_with_http_info(report_implementation_status_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ReportImplementationStatus200Response>
rescue OpenapiClient::ApiError => e
  puts "Error when calling WebhooksApi->report_implementation_status_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **report_implementation_status_request** | [**ReportImplementationStatusRequest**](ReportImplementationStatusRequest.md) |  |  |

### Return type

[**ReportImplementationStatus200Response**](ReportImplementationStatus200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

