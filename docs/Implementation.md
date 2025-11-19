# RankVectors::Implementation

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique implementation identifier |  |
| **status** | **String** | Implementation status |  |
| **platform** | **String** | Platform used |  |
| **implementation_method** | **String** | Implementation method | [optional] |
| **credits_used** | **Float** | Credits consumed | [optional] |
| **created_at** | **Time** | Implementation start timestamp |  |
| **completed_at** | **Time** | Implementation completion timestamp | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | Platform-specific metadata | [optional] |
| **suggestion** | [**Suggestion**](Suggestion.md) |  |  |
| **rollbacks** | [**Array&lt;Rollback&gt;**](Rollback.md) | Rollback history | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::Implementation.new(
  id: impl-123,
  status: success,
  platform: custom,
  implementation_method: api,
  credits_used: 1,
  created_at: 2025-01-15T10:00Z,
  completed_at: 2025-01-15T10:00:05Z,
  metadata: {&quot;postId&quot;:456,&quot;postUrl&quot;:&quot;https://example.com/source&quot;},
  suggestion: null,
  rollbacks: null
)
```

