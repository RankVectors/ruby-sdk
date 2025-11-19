# RankVectors::GetUserInfo200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  | [optional] |
| **user** | [**GetUserInfo200ResponseUser**](GetUserInfo200ResponseUser.md) |  | [optional] |
| **links** | [**GetUserInfo200ResponseLinks**](GetUserInfo200ResponseLinks.md) |  | [optional] |
| **projects_count** | **Integer** |  | [optional] |
| **recent_usage** | **Float** | Recent usage (pages indexed in last 30 days) | [optional] |

## Example

```ruby
require 'rankvectors'

instance = RankVectors::GetUserInfo200Response.new(
  success: true,
  user: null,
  links: null,
  projects_count: 3,
  recent_usage: 15.5
)
```

