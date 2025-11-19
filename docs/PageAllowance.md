# RankVectors::PageAllowance

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **allowance** | [**PageAllowanceInfo**](PageAllowanceInfo.md) |  | [optional] |
| **usage_history** | [**Array&lt;PageAllowanceUsageHistoryInner&gt;**](PageAllowanceUsageHistoryInner.md) |  | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::PageAllowance.new(
  allowance: null,
  usage_history: null
)
```

