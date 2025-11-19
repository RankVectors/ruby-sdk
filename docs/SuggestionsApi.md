# RankVectors::SuggestionsApi

All URIs are relative to *https://api.rankvectors.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**delete_suggestion**](SuggestionsApi.md#delete_suggestion) | **DELETE** /api/projects/{projectId}/suggestions/{suggestionId} | Delete suggestion |
| [**generate_suggestions**](SuggestionsApi.md#generate_suggestions) | **POST** /api/projects/{projectId}/suggestions | Generate link suggestions |
| [**get_suggestions**](SuggestionsApi.md#get_suggestions) | **GET** /api/projects/{projectId}/suggestions | Get link suggestions |
| [**update_suggestion**](SuggestionsApi.md#update_suggestion) | **PATCH** /api/projects/{projectId}/suggestions/{suggestionId} | Update suggestion status |


## delete_suggestion

> <DeleteSuggestion200Response> delete_suggestion(project_id, suggestion_id)

Delete suggestion

Delete a link suggestion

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

api_instance = RankVectors::SuggestionsApi.new
project_id = 'proj-123' # String | Unique identifier for the project
suggestion_id = 'sugg-123' # String | Unique identifier for the suggestion

begin
  # Delete suggestion
  result = api_instance.delete_suggestion(project_id, suggestion_id)
  p result
rescue RankVectors::ApiError => e
  puts "Error when calling SuggestionsApi->delete_suggestion: #{e}"
end
```

#### Using the delete_suggestion_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteSuggestion200Response>, Integer, Hash)> delete_suggestion_with_http_info(project_id, suggestion_id)

```ruby
begin
  # Delete suggestion
  data, status_code, headers = api_instance.delete_suggestion_with_http_info(project_id, suggestion_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteSuggestion200Response>
rescue RankVectors::ApiError => e
  puts "Error when calling SuggestionsApi->delete_suggestion_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **suggestion_id** | **String** | Unique identifier for the suggestion |  |

### Return type

[**DeleteSuggestion200Response**](DeleteSuggestion200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## generate_suggestions

> <GenerateSuggestions200Response> generate_suggestions(project_id, opts)

Generate link suggestions

Generate new AI-powered link suggestions for a project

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

api_instance = RankVectors::SuggestionsApi.new
project_id = 'proj-123' # String | Unique identifier for the project
opts = {
  generate_suggestions_request: RankVectors::GenerateSuggestionsRequest.new # GenerateSuggestionsRequest | 
}

begin
  # Generate link suggestions
  result = api_instance.generate_suggestions(project_id, opts)
  p result
rescue RankVectors::ApiError => e
  puts "Error when calling SuggestionsApi->generate_suggestions: #{e}"
end
```

#### Using the generate_suggestions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GenerateSuggestions200Response>, Integer, Hash)> generate_suggestions_with_http_info(project_id, opts)

```ruby
begin
  # Generate link suggestions
  data, status_code, headers = api_instance.generate_suggestions_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GenerateSuggestions200Response>
rescue RankVectors::ApiError => e
  puts "Error when calling SuggestionsApi->generate_suggestions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **generate_suggestions_request** | [**GenerateSuggestionsRequest**](GenerateSuggestionsRequest.md) |  | [optional] |

### Return type

[**GenerateSuggestions200Response**](GenerateSuggestions200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_suggestions

> <Array<Suggestion>> get_suggestions(project_id, opts)

Get link suggestions

Get AI-generated link suggestions for a project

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

api_instance = RankVectors::SuggestionsApi.new
project_id = 'proj-123' # String | Unique identifier for the project
opts = {
  status: 'pending' # String | Filter suggestions by status
}

begin
  # Get link suggestions
  result = api_instance.get_suggestions(project_id, opts)
  p result
rescue RankVectors::ApiError => e
  puts "Error when calling SuggestionsApi->get_suggestions: #{e}"
end
```

#### Using the get_suggestions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<Suggestion>>, Integer, Hash)> get_suggestions_with_http_info(project_id, opts)

```ruby
begin
  # Get link suggestions
  data, status_code, headers = api_instance.get_suggestions_with_http_info(project_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<Suggestion>>
rescue RankVectors::ApiError => e
  puts "Error when calling SuggestionsApi->get_suggestions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **status** | **String** | Filter suggestions by status | [optional] |

### Return type

[**Array&lt;Suggestion&gt;**](Suggestion.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_suggestion

> <Suggestion> update_suggestion(project_id, suggestion_id, update_suggestion_request)

Update suggestion status

Update the status of a link suggestion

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

api_instance = RankVectors::SuggestionsApi.new
project_id = 'proj-123' # String | Unique identifier for the project
suggestion_id = 'sugg-123' # String | Unique identifier for the suggestion
update_suggestion_request = RankVectors::UpdateSuggestionRequest.new({status: 'approved'}) # UpdateSuggestionRequest | 

begin
  # Update suggestion status
  result = api_instance.update_suggestion(project_id, suggestion_id, update_suggestion_request)
  p result
rescue RankVectors::ApiError => e
  puts "Error when calling SuggestionsApi->update_suggestion: #{e}"
end
```

#### Using the update_suggestion_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Suggestion>, Integer, Hash)> update_suggestion_with_http_info(project_id, suggestion_id, update_suggestion_request)

```ruby
begin
  # Update suggestion status
  data, status_code, headers = api_instance.update_suggestion_with_http_info(project_id, suggestion_id, update_suggestion_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Suggestion>
rescue RankVectors::ApiError => e
  puts "Error when calling SuggestionsApi->update_suggestion_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Unique identifier for the project |  |
| **suggestion_id** | **String** | Unique identifier for the suggestion |  |
| **update_suggestion_request** | [**UpdateSuggestionRequest**](UpdateSuggestionRequest.md) |  |  |

### Return type

[**Suggestion**](Suggestion.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

