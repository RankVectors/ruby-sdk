# RankVectors::UsageHistoryItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Usage item identifier |  |
| **action** | **String** | Action performed |  |
| **pages_affected** | **Integer** | Links/pages affected | [optional] |
| **created_at** | **Time** | Usage timestamp |  |
| **metadata** | **Hash&lt;String, Object&gt;** | Additional metadata | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::UsageHistoryItem.new(
  id: usage-1,
  action: link_implemented,
  pages_affected: 1,
  created_at: 2025-01-15T10:00Z,
  metadata: {&quot;suggestionId&quot;:&quot;sugg-123&quot;,&quot;implementationId&quot;:&quot;impl-123&quot;}
)
```

