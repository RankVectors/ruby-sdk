# RankVectors::ApiKey

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | API key identifier |  |
| **name** | **String** | API key name |  |
| **created_at** | **Time** | Creation timestamp |  |
| **expires_at** | **Time** | Expiration timestamp | [optional] |
| **is_active** | **Boolean** | Whether the key is active |  |
| **last_used_at** | **Time** | Last usage timestamp | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::ApiKey.new(
  id: key-123,
  name: WordPress Plugin,
  created_at: 2025-01-15T10:00Z,
  expires_at: 2025-12-31T23:59:59Z,
  is_active: true,
  last_used_at: 2025-01-20T15:30Z
)
```

