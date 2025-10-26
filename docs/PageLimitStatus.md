# OpenapiClient::PageLimitStatus

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Page limit |  |
| **used** | **Integer** | Pages used |  |
| **remaining** | **Integer** | Pages remaining |  |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::PageLimitStatus.new(
  limit: 1000,
  used: 150,
  remaining: 850
)
```

