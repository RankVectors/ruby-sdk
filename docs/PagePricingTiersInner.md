# RankVectors::PagePricingTiersInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [optional] |
| **name** | **String** |  | [optional] |
| **monthly_price** | **Float** |  | [optional] |
| **annual_price** | **Float** |  | [optional] |
| **page_limit** | **Integer** |  | [optional] |
| **description** | **String** |  | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::PagePricingTiersInner.new(
  id: starter,
  name: Growth,
  monthly_price: 29,
  annual_price: 290,
  page_limit: 5000,
  description: null
)
```

