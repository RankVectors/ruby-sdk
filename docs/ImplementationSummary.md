# OpenapiClient::ImplementationSummary

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total** | **Integer** | Total number of implementations |  |
| **succeeded** | **Integer** | Number of successful implementations |  |
| **failed** | **Integer** | Number of failed implementations |  |
| **credits_used** | **Float** | Total credits used |  |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::ImplementationSummary.new(
  total: 2,
  succeeded: 2,
  failed: 0,
  credits_used: 2
)
```

