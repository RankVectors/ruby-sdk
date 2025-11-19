# RankVectors::PageAllowanceInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pages_total** | **Integer** | Total pages allowed (tier + packs) |  |
| **pages_used** | **Integer** | Pages currently indexed across all projects |  |
| **pages_remaining** | **Integer** | Remaining pages before upgrade or page pack |  |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::PageAllowanceInfo.new(
  pages_total: 20000,
  pages_used: 13450,
  pages_remaining: 6550
)
```

