
# M200 OK Hostname

## Structure

`M200OKHostname`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ip` | `str` | Required | - |
| `hostname` | `str` | Required | - |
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
  "ip": "160.39.144.19",
  "hostname": "160.39.144.19",
  "type": "ipv4",
  "continent_code": "NA",
  "continent_name": "North America",
  "country_code": "US",
  "country_name": "United States",
  "region_code": "NY",
  "region_name": "New York",
  "city": "Manhattan",
  "zip": "10025",
  "latitude": 40.7983512878418,
  "longitude": -73.9631576538086,
  "location": {
    "geoname_id": 5125771,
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
    "id": "America/New_York",
    "current_time": "2024-02-15T08:09:19-05:00",
    "gmt_offset": -18000,
    "code": "EST",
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
    "asn": 14,
    "isp": "Columbia University"
  }
}
```

