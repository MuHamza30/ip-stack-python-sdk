
# Time Zone

## Structure

`TimeZone`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | - |
| `current_time` | `str` | Required | - |
| `gmt_offset` | `int` | Required | - |
| `code` | `str` | Required | - |
| `is_daylight_saving` | `bool` | Required | - |

## Example (as JSON)

```json
{
  "id": "America/Los_Angeles",
  "current_time": "2024-02-15T05:07:34-08:00",
  "gmt_offset": -28800,
  "code": "PST",
  "is_daylight_saving": false
}
```

