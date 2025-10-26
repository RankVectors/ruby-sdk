# OpenapiClient::AddCreditsRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **Float** | Number of credits to add |  |
| **source** | **String** | Source of credits | [optional][default to &#39;manual_addition&#39;] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::AddCreditsRequest.new(
  amount: 100,
  source: purchase
)
```

