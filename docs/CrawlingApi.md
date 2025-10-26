# OpenapiClient::CrawlingApi

All URIs are relative to *https://api.rankvectors.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_crawl_history**](CrawlingApi.md#get_crawl_history) | **GET** /api/projects/{projectId}/crawl | Get crawl history |
| [**start_crawl**](CrawlingApi.md#start_crawl) | **POST** /api/projects/{projectId}/crawl | Start website crawl |


## get_crawl_history

> <Array<Crawl>> get_crawl_history(project_id)

Get crawl history

Get the crawl history for a project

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

api_instance = OpenapiClient::CrawlingApi.new
project_id = 'proj-123' # String | Unique identifier for the project

begin
  # Get crawl history
  result = api_instance.get_crawl_history(project_id)
  p result
rescue OpenapiClient::ApiError => e
  puts "Error when calling CrawlingApi->get_crawl_history: #{e}"
end
```

#### Using the get_crawl_history_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<Crawl>>, Integer, Hash)> get_crawl_history_with_http_info(project_id)

```ruby
begin
  # Get crawl history
  data, status_code, headers = api_instance.get_crawl_history_with_http_info(project_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<Crawl>>
rescue OpenapiClient::ApiError => e
  puts "Error when calling CrawlingApi->get_crawl_history_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |

### Return type

[**Array&lt;Crawl&gt;**](Crawl.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## start_crawl

> <Crawl> start_crawl(project_id, opts)

Start website crawl

Start crawling a website to analyze content for link opportunities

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

api_instance = OpenapiClient::CrawlingApi.new
project_id = 'proj-123' # String | Unique identifier for the project
opts = {
  start_crawl_request: OpenapiClient::StartCrawlRequest.new # StartCrawlRequest | 
}

begin
  # Start website crawl
  result = api_instance.start_crawl(project_id, opts)
  p result
rescue OpenapiClient::ApiError => e
  puts "Error when calling CrawlingApi->start_crawl: #{e}"
end
```

#### Using the start_crawl_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Crawl>, Integer, Hash)> start_crawl_with_http_info(project_id, opts)

```ruby
begin
  # Start website crawl
  data, status_code, headers = api_instance.start_crawl_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Crawl>
rescue OpenapiClient::ApiError => e
  puts "Error when calling CrawlingApi->start_crawl_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **start_crawl_request** | [**StartCrawlRequest**](StartCrawlRequest.md) |  | [optional] |

### Return type

[**Crawl**](Crawl.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

