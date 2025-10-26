# OpenapiClient::Suggestion

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique suggestion identifier |  |
| **project_id** | **String** | Project identifier |  |
| **status** | **String** | Suggestion status |  |
| **relevance_score** | **Float** | AI-calculated relevance score (0-1) |  |
| **anchor_text** | **String** | Suggested anchor text |  |
| **context** | **String** | Context where the link should be placed | [optional] |
| **source_page** | [**PageInfo**](PageInfo.md) |  |  |
| **target_page** | [**PageInfo**](PageInfo.md) |  |  |
| **reasoning** | **String** | AI reasoning for the suggestion | [optional] |
| **created_at** | **Time** | Suggestion creation timestamp |  |
| **updated_at** | **Time** | Last update timestamp | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::Suggestion.new(
  id: sugg-123,
  project_id: proj-123,
  status: pending,
  relevance_score: 0.85,
  anchor_text: internal linking,
  context: Learn more about internal linking strategies.,
  source_page: null,
  target_page: null,
  reasoning: High semantic similarity between source and target content,
  created_at: 2025-01-15T10:00Z,
  updated_at: 2025-01-15T10:00Z
)
```

