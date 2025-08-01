
# Location

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `geoname_id` | `int` | Required | - |
| `capital` | `str` | Required | - |
| `languages` | [`List[Language]`](../../doc/models/language.md) | Required | - |
| `country_flag` | `str` | Required | - |
| `country_flag_emoji` | `str` | Required | - |
| `country_flag_emoji_unicode` | `str` | Required | - |
| `calling_code` | `str` | Required | - |
| `is_eu` | `bool` | Required | - |

## Example (as JSON)

```json
{
  "geoname_id": 5368361,
  "capital": "Washington D.C.",
  "languages": [
    {
      "code": "en",
      "name": "English",
      "native": "English"
    }
  ],
  "country_flag": "https://assets.ipstack.com/flags/us.svg",
  "country_flag_emoji": "🇺🇸",
  "country_flag_emoji_unicode": "U+1F1FA U+1F1F8",
  "calling_code": "1",
  "is_eu": false
}
```

