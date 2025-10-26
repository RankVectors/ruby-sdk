# OpenapiClient::PeriodCharges

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **start_date** | **Time** | Period start date |  |
| **end_date** | **Time** | Period end date |  |
| **total_charges** | **Float** | Total charges for the period |  |

## Example

```ruby
require 'openapi_client'

instance = OpenapiClient::PeriodCharges.new(
  start_date: 2025-01-01T00:00Z,
  end_date: 2025-01-31T23:59:59Z,
  total_charges: 25.5
)
```

