# OpenapiClient::RollbackImplementation200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  | [optional] |
| **credits_refunded** | **Float** | Credits refunded (50% of implementation cost) | [optional] |
| **message** | **String** |  | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::RollbackImplementation200Response.new(
  success: true,
  credits_refunded: 0.5,
  message: Successfully rolled back implementation. 0.5 credits refunded.
)
```

