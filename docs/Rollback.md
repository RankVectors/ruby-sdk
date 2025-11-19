# RankVectors::Rollback

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique rollback identifier |  |
| **reason** | **String** | Reason for rollback |  |
| **created_at** | **Time** | Rollback timestamp |  |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::Rollback.new(
  id: rollback-123,
  reason: Incorrect link placement,
  created_at: 2025-01-15T10:00Z
)
```

