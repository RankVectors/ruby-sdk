# OpenapiClient::PageInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Page URL |  |
| **title** | **String** | Page title |  |
| **description** | **String** | Page description | [optional] |
| **word_count** | **Integer** | Page word count | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::PageInfo.new(
  url: https://example.com/page,
  title: Page Title,
  description: Page description,
  word_count: 500
)
```

