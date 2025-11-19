# RankVectors::Page

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Page identifier |  |
| **project_id** | **String** | Project identifier |  |
| **url** | **String** | Page URL |  |
| **title** | **String** | Page title | [optional] |
| **word_count** | **Integer** | Word count | [optional] |
| **internal_links** | **Array&lt;Object&gt;** | Internal links on the page | [optional] |
| **external_links** | **Array&lt;Object&gt;** | External links on the page | [optional] |
| **synced_at** | **Time** | Last sync timestamp | [optional] |
| **updated_at** | **Time** | Last update timestamp | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::Page.new(
  id: page-123,
  project_id: proj-123,
  url: https://example.com/page,
  title: Page Title,
  word_count: 500,
  internal_links: [],
  external_links: [],
  synced_at: 2025-01-15T10:00Z,
  updated_at: 2025-01-15T10:00Z
)
```

