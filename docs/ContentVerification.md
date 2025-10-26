# OpenapiClient::ContentVerification

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **safe** | **Boolean** | Whether it&#39;s safe to implement the link |  |
| **reason** | **String** | Reason for the verification result |  |
| **change_result** | [**ChangeResult**](ChangeResult.md) |  | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::ContentVerification.new(
  safe: true,
  reason: Page is same,
  change_result: null
)
```

