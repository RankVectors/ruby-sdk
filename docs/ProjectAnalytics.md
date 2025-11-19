# RankVectors::ProjectAnalytics

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **implementation_stats** | [**ProjectAnalyticsImplementationStats**](ProjectAnalyticsImplementationStats.md) |  |  |
| **suggestion_stats** | [**ProjectAnalyticsSuggestionStats**](ProjectAnalyticsSuggestionStats.md) |  |  |
| **sync_stats** | [**ProjectAnalyticsSyncStats**](ProjectAnalyticsSyncStats.md) |  |  |
| **content_stats** | [**ProjectAnalyticsContentStats**](ProjectAnalyticsContentStats.md) |  |  |
| **top_source_pages** | **Array&lt;Object&gt;** |  | [optional] |
| **top_target_pages** | **Array&lt;Object&gt;** |  | [optional] |
| **orphaned_pages** | **Array&lt;Object&gt;** |  | [optional] |
| **high_performing_pages** | **Array&lt;Object&gt;** |  | [optional] |
| **most_suggested_pages** | **Array&lt;Object&gt;** |  | [optional] |
| **most_linked_to_pages** | **Array&lt;Object&gt;** |  | [optional] |
| **recent_implementations** | [**Array&lt;Implementation&gt;**](Implementation.md) |  | [optional] |
| **recent_suggestions** | [**Array&lt;Suggestion&gt;**](Suggestion.md) |  | [optional] |
| **recent_syncs** | **Array&lt;Object&gt;** |  | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::ProjectAnalytics.new(
  implementation_stats: null,
  suggestion_stats: null,
  sync_stats: null,
  content_stats: null,
  top_source_pages: null,
  top_target_pages: null,
  orphaned_pages: null,
  high_performing_pages: null,
  most_suggested_pages: null,
  most_linked_to_pages: null,
  recent_implementations: null,
  recent_suggestions: null,
  recent_syncs: null
)
```

