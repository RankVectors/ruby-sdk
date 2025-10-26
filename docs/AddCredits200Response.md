# OpenapiClient::AddCredits200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  | [optional] |
| **balance** | [**CreditBalanceInfo**](CreditBalanceInfo.md) |  | [optional] |
| **message** | **String** |  | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::AddCredits200Response.new(
  success: true,
  balance: null,
  message: Successfully added 100 credits
)
```

