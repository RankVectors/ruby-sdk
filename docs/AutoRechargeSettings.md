# OpenapiClient::AutoRechargeSettings

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **enabled** | **Boolean** | Whether auto-recharge is enabled |  |
| **threshold** | **Float** | Credit threshold for auto-recharge |  |
| **amount** | **Float** | Amount to recharge |  |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::AutoRechargeSettings.new(
  enabled: false,
  threshold: 10,
  amount: 500
)
```

