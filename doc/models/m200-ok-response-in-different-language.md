
# M200 OK Response in Different Language

## Structure

`M200OKResponseInDifferentLanguage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ip` | `str` | Required | - |
| `mtype` | `str` | Required | - |
| `continent_code` | `str` | Required | - |
| `continent_name` | `str` | Required | - |
| `country_code` | `str` | Required | - |
| `country_name` | `str` | Required | - |
| `region_code` | `str` | Required | - |
| `region_name` | `str` | Required | - |
| `city` | `str` | Required | - |
| `zip` | `str` | Required | - |
| `latitude` | `float` | Required | - |
| `longitude` | `float` | Required | - |
| `location` | [`Location`](../../doc/models/location.md) | Required | - |
| `time_zone` | [`TimeZone`](../../doc/models/time-zone.md) | Required | - |
| `currency` | [`Currency`](../../doc/models/currency.md) | Required | - |
| `connection` | [`Connection`](../../doc/models/connection.md) | Required | - |

## Example (as JSON)

```json
{
  "ip": "134.201.250.155",
  "type": "ipv4",
  "continent_code": "NA",
  "continent_name": "Северная Америка",
  "country_code": "US",
  "country_name": "Соединенные Штаты",
  "region_code": "CA",
  "region_name": "Калифорния",
  "city": "Лос-Анджелес",
  "zip": "90012",
  "latitude": 34.0655517578125,
  "longitude": -118.24053955078125,
  "location": {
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
  },
  "time_zone": {
    "id": "America/Los_Angeles",
    "current_time": "2024-02-15T05:17:02-08:00",
    "gmt_offset": -28800,
    "code": "PST",
    "is_daylight_saving": false
  },
  "currency": {
    "code": "USD",
    "name": "US Dollar",
    "plural": "US dollars",
    "symbol": "$",
    "symbol_native": "$"
  },
  "connection": {
    "asn": 25876,
    "isp": "Los Angeles Department of Water & Power"
  }
}
```

