# RankVectors::ImplementationSummary

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total** | **Integer** | Total number of implementations |  |
| **succeeded** | **Integer** | Number of successful implementations |  |
| **failed** | **Integer** | Number of failed implementations |  |
| **pages_affected** | **Integer** | Total links/pages affected |  |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::ImplementationSummary.new(
  total: 2,
  succeeded: 2,
  failed: 0,
  pages_affected: 2
)
```

