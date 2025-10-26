# OpenapiClient::RollbackImplementationRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **reason** | **String** | Reason for rollback |  |
| **credentials** | [**CustomCredentials**](CustomCredentials.md) |  | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::RollbackImplementationRequest.new(
  reason: Incorrect link placement,
  credentials: null
)
```

