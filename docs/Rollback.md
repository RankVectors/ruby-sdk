# OpenapiClient::Rollback

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique rollback identifier |  |
| **reason** | **String** | Reason for rollback |  |
| **created_at** | **Time** | Rollback timestamp |  |
| **credits_refunded** | **Float** | Credits refunded | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::Rollback.new(
  id: rollback-123,
  reason: Incorrect link placement,
  created_at: 2025-01-15T10:00Z,
  credits_refunded: 0.5
)
```

