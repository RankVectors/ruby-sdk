# OpenapiClient::Error

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **error** | **String** | Error message |  |
| **details** | **String** | Additional error details | [optional] |
| **code** | **String** | Error code | [optional] |
| **name** | **String** | Error name | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::Error.new(
  error: Invalid parameters,
  details: Name and domain are required,
  code: VALIDATION_ERROR,
  name: ValidationError
)
```

