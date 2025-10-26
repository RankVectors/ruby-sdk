# OpenapiClient::ImplementationResult

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** | Whether implementation succeeded |  |
| **implementation_id** | **String** | Implementation identifier | [optional] |
| **credits_used** | **Float** | Credits consumed | [optional] |
| **error** | **String** | Error message if failed | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::ImplementationResult.new(
  success: true,
  implementation_id: impl-123,
  credits_used: 1,
  error: Insufficient credits
)
```

