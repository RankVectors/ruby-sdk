# RankVectors::UpdateApiKeyRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | New name for the API key | [optional] |
| **is_active** | **Boolean** | Activate or deactivate the key | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::UpdateApiKeyRequest.new(
  name: null,
  is_active: null
)
```

