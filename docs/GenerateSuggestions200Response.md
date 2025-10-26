# OpenapiClient::GenerateSuggestions200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  | [optional] |
| **count** | **Integer** | Number of suggestions generated | [optional] |
| **opportunities** | [**Array&lt;LinkOpportunity&gt;**](LinkOpportunity.md) | Top 10 opportunities preview | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::GenerateSuggestions200Response.new(
  success: true,
  count: 15,
  opportunities: null
)
```

