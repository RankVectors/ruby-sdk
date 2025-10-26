# OpenapiClient::ListImplementations200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  | [optional] |
| **implementations** | [**Array&lt;Implementation&gt;**](Implementation.md) |  | [optional] |
| **count** | **Integer** | Number of implementations returned | [optional] |
| **filters** | **Object** | Applied filters | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::ListImplementations200Response.new(
  success: true,
  implementations: null,
  count: 25,
  filters: null
)
```

