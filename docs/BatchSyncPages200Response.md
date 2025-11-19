# RankVectors::BatchSyncPages200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  | [optional] |
| **synced** | **Integer** | Number of pages synced | [optional] |
| **skipped** | **Integer** | Number of pages skipped | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::BatchSyncPages200Response.new(
  success: true,
  synced: 10,
  skipped: 0
)
```

