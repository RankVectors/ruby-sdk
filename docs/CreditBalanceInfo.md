# OpenapiClient::CreditBalanceInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **project_id** | **String** | Project identifier |  |
| **credits_total** | **Float** | Total credits purchased |  |
| **credits_used** | **Float** | Credits consumed |  |
| **credits_remaining** | **Float** | Credits remaining |  |
| **last_reset_at** | **Time** | Last credit reset timestamp | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::CreditBalanceInfo.new(
  project_id: proj-123,
  credits_total: 100,
  credits_used: 25.5,
  credits_remaining: 74.5,
  last_reset_at: 2025-01-01T00:00Z
)
```

