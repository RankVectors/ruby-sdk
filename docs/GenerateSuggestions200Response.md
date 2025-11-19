# RankVectors::GenerateSuggestions200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  | [optional] |
| **count** | **Integer** | Number of suggestions generated | [optional] |
| **auto_approved** | **Integer** | Number of suggestions auto-approved | [optional] |
| **opportunities** | [**Array&lt;LinkOpportunity&gt;**](LinkOpportunity.md) | Top 10 opportunities preview | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::GenerateSuggestions200Response.new(
  success: true,
  count: 15,
  auto_approved: 10,
  opportunities: null
)
```

