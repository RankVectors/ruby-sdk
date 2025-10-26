# OpenapiClient::ImplementationResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** | Whether any implementations succeeded |  |
| **results** | [**Array&lt;ImplementationResult&gt;**](ImplementationResult.md) | Individual implementation results |  |
| **summary** | [**ImplementationSummary**](ImplementationSummary.md) |  |  |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::ImplementationResponse.new(
  success: true,
  results: null,
  summary: null
)
```

