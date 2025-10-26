# OpenapiClient::CreditBalance

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  |  |
| **balance** | [**CreditBalanceInfo**](CreditBalanceInfo.md) |  |  |
| **page_limit** | [**PageLimitStatus**](PageLimitStatus.md) |  |  |
| **spending_limit** | [**SpendingLimitStatus**](SpendingLimitStatus.md) |  |  |
| **auto_recharge** | [**AutoRechargeSettings**](AutoRechargeSettings.md) |  |  |
| **current_period** | [**PeriodCharges**](PeriodCharges.md) |  |  |
| **usage_history** | [**Array&lt;UsageHistoryItem&gt;**](UsageHistoryItem.md) | Usage history (if requested) | [optional] |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::CreditBalance.new(
  success: true,
  balance: null,
  page_limit: null,
  spending_limit: null,
  auto_recharge: null,
  current_period: null,
  usage_history: null
)
```

