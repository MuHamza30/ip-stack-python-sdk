
# M200 OK Requester IP Lookup

## Structure

`M200OKRequesterIPLookup`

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
| `location` | [`Location4`](../../doc/models/location-4.md) | Required | - |
| `time_zone` | [`TimeZone`](../../doc/models/time-zone.md) | Required | - |
| `currency` | [`Currency`](../../doc/models/currency.md) | Required | - |
| `connection` | [`Connection`](../../doc/models/connection.md) | Required | - |

## Example (as JSON)

```json
{
  "ip": "137.59.240.169",
  "type": "ipv4",
  "continent_code": "AS",
  "continent_name": "Asia",
  "country_code": "IN",
  "country_name": "India",
  "region_code": "DL",
  "region_name": "Delhi",
  "city": "New Delhi",
  "zip": "110001",
  "latitude": 28.635299682617188,
  "longitude": 77.2249984741211,
  "location": {
    "geoname_id": 1261481,
    "capital": "New Delhi",
    "languages": [
      {
        "code": "hi",
        "name": "Hindi",
        "native": "हिन्दी"
      },
      {
        "code": "en",
        "name": "English",
        "native": "English"
      }
    ],
    "country_flag": "https://assets.ipstack.com/flags/in.svg",
    "country_flag_emoji": "🇮🇳",
    "country_flag_emoji_unicode": "U+1F1EE U+1F1F3",
    "calling_code": "91",
    "is_eu": false
  },
  "time_zone": {
    "id": "Asia/Kolkata",
    "current_time": "2024-02-26T23:36:15+05:30",
    "gmt_offset": 19800,
    "code": "IST",
    "is_daylight_saving": false
  },
  "currency": {
    "code": "INR",
    "name": "Indian Rupee",
    "plural": "Indian rupees",
    "symbol": "Rs",
    "symbol_native": "টকা"
  },
  "connection": {
    "asn": 133275,
    "isp": "Gigantic Infotel Pvt Ltd"
  }
}
```

