# RankVectors::GenerateSuggestionsRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **min_relevance_score** | **Float** | Minimum relevance score for suggestions | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::GenerateSuggestionsRequest.new(
  min_relevance_score: 0.7
)
```

