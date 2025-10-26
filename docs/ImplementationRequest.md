# OpenapiClient::ImplementationRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **suggestion_ids** | **Array&lt;String&gt;** | Array of suggestion IDs to implement |  |
| **platform** | **String** | Platform type |  |
| **credentials** | [**CustomCredentials**](CustomCredentials.md) |  |  |
| **skip_content_verification** | **Boolean** | Skip content change detection | [optional][default to false] |
| **implementation_method** | **String** | Implementation method | [optional][default to &#39;api&#39;] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::ImplementationRequest.new(
  suggestion_ids: [&quot;sugg-1&quot;,&quot;sugg-2&quot;],
  platform: custom,
  credentials: null,
  skip_content_verification: false,
  implementation_method: api
)
```

