# OpenapiClient::SpendingLimitStatus

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **enabled** | **Boolean** | Whether spending limit is enabled |  |
| **limit** | **Float** | Spending limit |  |
| **used** | **Float** | Amount used |  |
| **remaining** | **Float** | Amount remaining |  |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::SpendingLimitStatus.new(
  enabled: true,
  limit: 100,
  used: 25.5,
  remaining: 74.5
)
```

