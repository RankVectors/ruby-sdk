# RankVectors::PagesApi

All URIs are relative to *https://api.rankvectors.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**batch_sync_pages**](PagesApi.md#batch_sync_pages) | **POST** /api/projects/{projectId}/pages/batch | Batch sync pages |
| [**list_pages**](PagesApi.md#list_pages) | **GET** /api/projects/{projectId}/pages | List pages |


## batch_sync_pages

> <BatchSyncPages200Response> batch_sync_pages(project_id, batch_sync_pages_request)

Batch sync pages

Sync multiple pages to a project (used by WordPress and other integrations)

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

api_instance = RankVectors::PagesApi.new
project_id = 'proj-123' # String | Unique identifier for the project
batch_sync_pages_request = RankVectors::BatchSyncPagesRequest.new({pages: [RankVectors::PageData.new({url: 'https://example.com/page'})]}) # BatchSyncPagesRequest | 

begin
  # Batch sync pages
  result = api_instance.batch_sync_pages(project_id, batch_sync_pages_request)
  p result
rescue RankVectors::ApiError => e
  puts "Error when calling PagesApi->batch_sync_pages: #{e}"
end
```

#### Using the batch_sync_pages_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BatchSyncPages200Response>, Integer, Hash)> batch_sync_pages_with_http_info(project_id, batch_sync_pages_request)

```ruby
begin
  # Batch sync pages
  data, status_code, headers = api_instance.batch_sync_pages_with_http_info(project_id, batch_sync_pages_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BatchSyncPages200Response>
rescue RankVectors::ApiError => e
  puts "Error when calling PagesApi->batch_sync_pages_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **batch_sync_pages_request** | [**BatchSyncPagesRequest**](BatchSyncPagesRequest.md) |  |  |

### Return type

[**BatchSyncPages200Response**](BatchSyncPages200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## list_pages

> <ListPages200Response> list_pages(project_id, opts)

List pages

Get a list of pages for a project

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

api_instance = RankVectors::PagesApi.new
project_id = 'proj-123' # String | Unique identifier for the project
opts = {
  limit: 56, # Integer | Results per page
  offset: 56 # Integer | Pagination offset
}

begin
  # List pages
  result = api_instance.list_pages(project_id, opts)
  p result
rescue RankVectors::ApiError => e
  puts "Error when calling PagesApi->list_pages: #{e}"
end
```

#### Using the list_pages_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListPages200Response>, Integer, Hash)> list_pages_with_http_info(project_id, opts)

```ruby
begin
  # List pages
  data, status_code, headers = api_instance.list_pages_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListPages200Response>
rescue RankVectors::ApiError => e
  puts "Error when calling PagesApi->list_pages_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **limit** | **Integer** | Results per page | [optional][default to 50] |
| **offset** | **Integer** | Pagination offset | [optional][default to 0] |

### Return type

[**ListPages200Response**](ListPages200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

