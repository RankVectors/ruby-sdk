# OpenapiClient::CreditsApi

All URIs are relative to *https://api.rankvectors.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**add_credits**](CreditsApi.md#add_credits) | **POST** /api/projects/{projectId}/credits | Add credits |
| [**get_credits**](CreditsApi.md#get_credits) | **GET** /api/projects/{projectId}/credits | Get credit balance |


## add_credits

> <AddCredits200Response> add_credits(project_id, add_credits_request)

Add credits

Add credits to a project (admin or payment webhook use)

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

api_instance = OpenapiClient::CreditsApi.new
project_id = 'proj-123' # String | Unique identifier for the project
add_credits_request = OpenapiClient::AddCreditsRequest.new({amount: 100}) # AddCreditsRequest | 

begin
  # Add credits
  result = api_instance.add_credits(project_id, add_credits_request)
  p result
rescue OpenapiClient::ApiError => e
  puts "Error when calling CreditsApi->add_credits: #{e}"
end
```

#### Using the add_credits_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AddCredits200Response>, Integer, Hash)> add_credits_with_http_info(project_id, add_credits_request)

```ruby
begin
  # Add credits
  data, status_code, headers = api_instance.add_credits_with_http_info(project_id, add_credits_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AddCredits200Response>
rescue OpenapiClient::ApiError => e
  puts "Error when calling CreditsApi->add_credits_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **add_credits_request** | [**AddCreditsRequest**](AddCreditsRequest.md) |  |  |

### Return type

[**AddCredits200Response**](AddCredits200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_credits

> <CreditBalance> get_credits(project_id, opts)

Get credit balance

Get credit balance and usage history for a project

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

api_instance = OpenapiClient::CreditsApi.new
project_id = 'proj-123' # String | Unique identifier for the project
opts = {
  include_history: true, # Boolean | Include usage history
  start_date: Time.parse('2013-10-20T19:20:30+01:00'), # Time | History start date (ISO 8601)
  end_date: Time.parse('2013-10-20T19:20:30+01:00') # Time | History end date (ISO 8601)
}

begin
  # Get credit balance
  result = api_instance.get_credits(project_id, opts)
  p result
rescue OpenapiClient::ApiError => e
  puts "Error when calling CreditsApi->get_credits: #{e}"
end
```

#### Using the get_credits_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreditBalance>, Integer, Hash)> get_credits_with_http_info(project_id, opts)

```ruby
begin
  # Get credit balance
  data, status_code, headers = api_instance.get_credits_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreditBalance>
rescue OpenapiClient::ApiError => e
  puts "Error when calling CreditsApi->get_credits_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **include_history** | **Boolean** | Include usage history | [optional][default to false] |
| **start_date** | **Time** | History start date (ISO 8601) | [optional] |
| **end_date** | **Time** | History end date (ISO 8601) | [optional] |

### Return type

[**CreditBalance**](CreditBalance.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

