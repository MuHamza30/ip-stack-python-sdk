# Standard IP Lookup

```python
standard_ip_lookup_controller = client.standard_ip_lookup
```

## Class Name

`StandardIPLookupController`

## Methods

* [Basic Standard IP Lookup](../../doc/controllers/standard-ip-lookup.md#basic-standard-ip-lookup)
* [Hostname](../../doc/controllers/standard-ip-lookup.md#hostname)
* [Response Wrapped Inside a Callback](../../doc/controllers/standard-ip-lookup.md#response-wrapped-inside-a-callback)
* [Response in Different Language](../../doc/controllers/standard-ip-lookup.md#response-in-different-language)
* [Specific Response With Fields Parameter](../../doc/controllers/standard-ip-lookup.md#specific-response-with-fields-parameter)
* [XML Output](../../doc/controllers/standard-ip-lookup.md#xml-output)


# Basic Standard IP Lookup

This is the prime endpoint of IPstack API and used to look up single IPv4 or IPv6 addresses. To call this endpoint, simply attach any IPv4 or IPv6 address to the API's base URL.

```python
def basic_standard_ip_lookup(self)
```

## Response Type

[`M200OKBasicStandardIPLookup`](../../doc/models/m200-ok-basic-standard-ip-lookup.md)

## Example Usage

```python
result = standard_ip_lookup_controller.basic_standard_ip_lookup()
print(result)
```

## Example Response *(as JSON)*

```json
{
  "ip": "134.201.250.155",
  "type": "ipv4",
  "continent_code": "NA",
  "continent_name": "North America",
  "country_code": "US",
  "country_name": "United States",
  "region_code": "CA",
  "region_name": "California",
  "city": "Los Angeles",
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
    "current_time": "2024-02-15T05:07:34-08:00",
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


# Hostname

Add "Hostname" \[optional\] and set to `1` to enable Hostname Lookup.

```python
def hostname(self,
            hostname)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hostname` | `int` | Query, Required | [optional] Set to 1 to see the Hostname. |

## Response Type

[`M200OKHostname`](../../doc/models/m200-ok-hostname.md)

## Example Usage

```python
hostname = 1

result = standard_ip_lookup_controller.hostname(hostname)
print(result)
```

## Example Response *(as JSON)*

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


# Response Wrapped Inside a Callback

Specify a JSONP callback \[Optional\] function name according to the JSONP Callbacks section.

```python
def response_wrapped_inside_a_callback(self,
                                      callback)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `callback` | `str` | Query, Required | Resposne will be wrapped inside this function name |

## Response Type

`str`

## Example Usage

```python
callback = 'MY_FUNCTION'

result = standard_ip_lookup_controller.response_wrapped_inside_a_callback(callback)
print(result)
```

## Example Response

```
"MY_FUNCTION({\"ip\": \"134.201.250.155\", \"type\": \"ipv4\", \"continent_code\": \"NA\", \"continent_name\": \"North America\", \"country_code\": \"US\", \"country_name\": \"United States\", \"region_code\": \"CA\", \"region_name\": \"California\", \"city\": \"Los Angeles\", \"zip\": \"90012\", \"latitude\": 34.0655517578125, \"longitude\": -118.24053955078125, \"location\": {\"geoname_id\": 5368361, \"capital\": \"Washington D.C.\", \"languages\": [{\"code\": \"en\", \"name\": \"English\", \"native\": \"English\"}], \"country_flag\": \"https://assets.ipstack.com/flags/us.svg\", \"country_flag_emoji\": \"\\ud83c\\uddfa\\ud83c\\uddf8\", \"country_flag_emoji_unicode\": \"U+1F1FA U+1F1F8\", \"calling_code\": \"1\", \"is_eu\": false}, \"time_zone\": {\"id\": \"America/Los_Angeles\", \"current_time\": \"2024-02-26T10:18:39-08:00\", \"gmt_offset\": -28800, \"code\": \"PST\", \"is_daylight_saving\": false}, \"currency\": {\"code\": \"USD\", \"name\": \"US Dollar\", \"plural\": \"US dollars\", \"symbol\": \"$\", \"symbol_native\": \"$\"}, \"connection\": {\"asn\": 25876, \"isp\": \"Los Angeles Department of Water & Power\"}});"
```


# Response in Different Language

\[optional\] Set to a 2-letter "language" code according to the Specify Output Language section to change output language.

**Supported languages:**

- `en` - English/US
- `de` - German
- `es` - Spanish
- `fr` - French
- `ja` - Japanese
- `pt-br` - Portugues (Brazil)
- `ru` - Russian
- `zh` - Chinese

```python
def response_in_different_language(self,
                                  language)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `language` | `str` | Query, Required | Supported languages:<br><br>en - English/US<br>de - German<br>es - Spanish<br>fr - French<br>ja - Japanese<br>pt-br - Portugues (Brazil)<br>ru - Russian<br>zh - Chinese |

## Response Type

[`M200OKResponseInDifferentLanguage`](../../doc/models/m200-ok-response-in-different-language.md)

## Example Usage

```python
language = 'ru'

result = standard_ip_lookup_controller.response_in_different_language(language)
print(result)
```

## Example Response *(as JSON)*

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


# Specific Response With Fields Parameter

\[optional\] Set to your preferred output "field(s)" according to the Specify Output Fields section.

```python
def specific_response_with_fields_parameter(self,
                                           fields)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `str` | Query, Required | [optional] Set to your preferred output field(s) according to the Specify Output Fields section. |

## Response Type

[`M200OKSpecificResponseWithFieldsParameter`](../../doc/models/m200-ok-specific-response-with-fields-parameter.md)

## Example Usage

```python
fields = 'zip'

result = standard_ip_lookup_controller.specific_response_with_fields_parameter(fields)
print(result)
```

## Example Response *(as JSON)*

```json
{
  "zip": "90012"
}
```


# XML Output

\[optional\] Set "output" to json or xml to choose between output formats.

```python
def xml_output(self,
              output)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `output` | `str` | Query, Required | [optional] Set to json or xml to choose between output formats. |

## Response Type

[`Result`](../../doc/models/result.md)

## Example Usage

```python
output = 'xml'

result = standard_ip_lookup_controller.xml_output(output)
print(result)
```

## Example Response *(as XML)*

```xml
<result>
  <ip>160.39.144.19</ip>
  <type>ipv4</type>
  <continent_code>NA</continent_code>
  <continent_name>North America</continent_name>
  <country_code>US</country_code>
  <country_name>United States</country_name>
  <region_code>NY</region_code>
  <region_name>New York</region_name>
  <city>Manhattan</city>
  <zip>10025</zip>
  <latitude>40.7983512878418</latitude>
  <longitude>-73.9631576538086</longitude>
  <location>
    <geoname_id>5125771</geoname_id>
    <capital>Washington D.C.</capital>
    <languages>
      <code>en</code>
      <name>English</name>
      <native>English</native>
    </languages>
    <country_flag>https://assets.ipstack.com/flags/us.svg</country_flag>
    <country_flag_emoji>🇺🇸</country_flag_emoji>
    <country_flag_emoji_unicode>U+1F1FA U+1F1F8</country_flag_emoji_unicode>
    <calling_code>1</calling_code>
    <is_eu></is_eu>
  </location>
  <time_zone>
    <id>America/New_York</id>
    <current_time>2024-02-15 08:38:46-05:00</current_time>
    <gmt_offset>-18000</gmt_offset>
    <code>EST</code>
    <is_daylight_saving></is_daylight_saving>
  </time_zone>
  <currency>
    <code>USD</code>
    <name>US Dollar</name>
    <plural>US dollars</plural>
    <symbol>$</symbol>
    <symbol_native>$</symbol_native>
  </currency>
  <connection>
    <asn>14</asn>
    <isp>Columbia University</isp>
  </connection>
</result>
```

