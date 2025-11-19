# RankVectors::CreateApiKeyRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Name for the API key |  |
| **expires_at** | **Time** | Optional expiration date | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::CreateApiKeyRequest.new(
  name: WordPress Plugin,
  expires_at: 2025-12-31T23:59:59Z
)
```

