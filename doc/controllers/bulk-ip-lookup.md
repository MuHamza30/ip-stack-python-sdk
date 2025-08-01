# Bulk IP Lookup

```python
bulk_ip_lookup_controller = client.bulk_ip_lookup
```

## Class Name

`BulkIPLookupController`

## Methods

* [Bulk IP Lookup](../../doc/controllers/bulk-ip-lookup.md#bulk-ip-lookup)
* [Hostnam](../../doc/controllers/bulk-ip-lookup.md#hostnam)
* [Response Wrapped Inside a Callback](../../doc/controllers/bulk-ip-lookup.md#response-wrapped-inside-a-callback)
* [Response in Different Language](../../doc/controllers/bulk-ip-lookup.md#response-in-different-language)
* [Specific Response With Fields Parameter](../../doc/controllers/bulk-ip-lookup.md#specific-response-with-fields-parameter)
* [XML Output](../../doc/controllers/bulk-ip-lookup.md#xml-output)


# Bulk IP Lookup

The ipstack API offers the ability to request data for multiple IPv4 or IPv6 addresses at the same time. In order to process IP addresses in bulk, simply append multiple comma-separated IP addresses to the API's base URL.

```python
def bulk_ip_lookup(self)
```

## Response Type

[`List[M200OKBulkIPLookup]`](../../doc/models/m200-ok-bulk-ip-lookup.md)

## Example Usage

```python
result = bulk_ip_lookup_controller.bulk_ip_lookup()
print(result)
```

## Example Response *(as JSON)*

```json
[
  {
    "ip": "72.229.28.185",
    "type": "ipv4",
    "continent_code": "NA",
    "continent_name": "North America",
    "country_code": "US",
    "country_name": "United States",
    "region_code": "NY",
    "region_name": "New York",
    "city": "Manhattan",
    "zip": "10020",
    "latitude": 40.7589111328125,
    "longitude": -73.97901916503906,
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
      "current_time": "2024-02-26T11:52:40-05:00",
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
      "asn": 12271,
      "isp": "Charter Communications Inc"
    }
  },
  {
    "ip": "110.174.165.78",
    "type": "ipv4",
    "continent_code": "OC",
    "continent_name": "Oceania",
    "country_code": "AU",
    "country_name": "Australia",
    "region_code": "NSW",
    "region_name": "New South Wales",
    "city": "Sydney",
    "zip": "1210",
    "latitude": -33.87070083618164,
    "longitude": 151.20680236816406,
    "location": {
      "geoname_id": 2147714,
      "capital": "Canberra",
      "languages": [
        {
          "code": "en",
          "name": "English",
          "native": "English"
        }
      ],
      "country_flag": "https://assets.ipstack.com/flags/au.svg",
      "country_flag_emoji": "🇦🇺",
      "country_flag_emoji_unicode": "U+1F1E6 U+1F1FA",
      "calling_code": "61",
      "is_eu": false
    },
    "time_zone": {
      "id": "Australia/Sydney",
      "current_time": "2024-02-27T03:52:40+11:00",
      "gmt_offset": 39600,
      "code": "AEDT",
      "is_daylight_saving": true
    },
    "currency": {
      "code": "AUD",
      "name": "Australian Dollar",
      "plural": "Australian dollars",
      "symbol": "AU$",
      "symbol_native": "$"
    },
    "connection": {
      "asn": 7545,
      "isp": "Tpg Telecom Limited"
    }
  }
]
```


# Hostnam

Add "Hostname" \[optional\] and set to `1` to enable Hostname Lookup.

```python
def hostnam(self,
           hostname)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hostname` | `int` | Query, Required | - |

## Response Type

[`List[M200OKHostname1]`](../../doc/models/m200-ok-hostname-1.md)

## Example Usage

```python
hostname = 1

result = bulk_ip_lookup_controller.hostnam(hostname)
print(result)
```

## Example Response *(as JSON)*

```json
[
  {
    "ip": "72.229.28.185",
    "hostname": "072-229-028-185.res.spectrum.com",
    "type": "ipv4",
    "continent_code": "NA",
    "continent_name": "North America",
    "country_code": "US",
    "country_name": "United States",
    "region_code": "NY",
    "region_name": "New York",
    "city": "Manhattan",
    "zip": "10020",
    "latitude": 40.7589111328125,
    "longitude": -73.97901916503906,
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
      "current_time": "2024-02-26T12:38:37-05:00",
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
      "asn": 12271,
      "isp": "Charter Communications Inc"
    }
  },
  {
    "ip": "110.174.165.78",
    "hostname": "110-174-165-78.static.tpgi.com.au",
    "type": "ipv4",
    "continent_code": "OC",
    "continent_name": "Oceania",
    "country_code": "AU",
    "country_name": "Australia",
    "region_code": "NSW",
    "region_name": "New South Wales",
    "city": "Sydney",
    "zip": "1210",
    "latitude": -33.87070083618164,
    "longitude": 151.20680236816406,
    "location": {
      "geoname_id": 2147714,
      "capital": "Canberra",
      "languages": [
        {
          "code": "en",
          "name": "English",
          "native": "English"
        }
      ],
      "country_flag": "https://assets.ipstack.com/flags/au.svg",
      "country_flag_emoji": "🇦🇺",
      "country_flag_emoji_unicode": "U+1F1E6 U+1F1FA",
      "calling_code": "61",
      "is_eu": false
    },
    "time_zone": {
      "id": "Australia/Sydney",
      "current_time": "2024-02-27T04:38:37+11:00",
      "gmt_offset": 39600,
      "code": "AEDT",
      "is_daylight_saving": true
    },
    "currency": {
      "code": "AUD",
      "name": "Australian Dollar",
      "plural": "Australian dollars",
      "symbol": "AU$",
      "symbol_native": "$"
    },
    "connection": {
      "asn": 7545,
      "isp": "Tpg Telecom Limited"
    }
  }
]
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

result = bulk_ip_lookup_controller.response_wrapped_inside_a_callback(callback)
print(result)
```

## Example Response

```
"MY_FUNCTION([{\"ip\": \"134.201.250.155\", \"type\": \"ipv4\", \"continent_code\": \"NA\", \"continent_name\": \"North America\", \"country_code\": \"US\", \"country_name\": \"United States\", \"region_code\": \"CA\", \"region_name\": \"California\", \"city\": \"Los Angeles\", \"zip\": \"90012\", \"latitude\": 34.0655517578125, \"longitude\": -118.24053955078125, \"location\": {\"geoname_id\": 5368361, \"capital\": \"Washington D.C.\", \"languages\": [{\"code\": \"en\", \"name\": \"English\", \"native\": \"English\"}], \"country_flag\": \"https://assets.ipstack.com/flags/us.svg\", \"country_flag_emoji\": \"\\ud83c\\uddfa\\ud83c\\uddf8\", \"country_flag_emoji_unicode\": \"U+1F1FA U+1F1F8\", \"calling_code\": \"1\", \"is_eu\": false}, \"time_zone\": {\"id\": \"America/Los_Angeles\", \"current_time\": \"2024-02-26T10:03:58-08:00\", \"gmt_offset\": -28800, \"code\": \"PST\", \"is_daylight_saving\": false}, \"currency\": {\"code\": \"USD\", \"name\": \"US Dollar\", \"plural\": \"US dollars\", \"symbol\": \"$\", \"symbol_native\": \"$\"}, \"connection\": {\"asn\": 25876, \"isp\": \"Los Angeles Department of Water & Power\"}}, {\"ip\": \"72.229.28.185\", \"type\": \"ipv4\", \"continent_code\": \"NA\", \"continent_name\": \"North America\", \"country_code\": \"US\", \"country_name\": \"United States\", \"region_code\": \"NY\", \"region_name\": \"New York\", \"city\": \"Manhattan\", \"zip\": \"10020\", \"latitude\": 40.7589111328125, \"longitude\": -73.97901916503906, \"location\": {\"geoname_id\": 5125771, \"capital\": \"Washington D.C.\", \"languages\": [{\"code\": \"en\", \"name\": \"English\", \"native\": \"English\"}], \"country_flag\": \"https://assets.ipstack.com/flags/us.svg\", \"country_flag_emoji\": \"\\ud83c\\uddfa\\ud83c\\uddf8\", \"country_flag_emoji_unicode\": \"U+1F1FA U+1F1F8\", \"calling_code\": \"1\", \"is_eu\": false}, \"time_zone\": {\"id\": \"America/New_York\", \"current_time\": \"2024-02-26T13:03:58-05:00\", \"gmt_offset\": -18000, \"code\": \"EST\", \"is_daylight_saving\": false}, \"currency\": {\"code\": \"USD\", \"name\": \"US Dollar\", \"plural\": \"US dollars\", \"symbol\": \"$\", \"symbol_native\": \"$\"}, \"connection\": {\"asn\": 12271, \"isp\": \"Charter Communications Inc\"}}, {\"ip\": \"110.174.165.78\", \"type\": \"ipv4\", \"continent_code\": \"OC\", \"continent_name\": \"Oceania\", \"country_code\": \"AU\", \"country_name\": \"Australia\", \"region_code\": \"NSW\", \"region_name\": \"New South Wales\", \"city\": \"Sydney\", \"zip\": \"1210\", \"latitude\": -33.87070083618164, \"longitude\": 151.20680236816406, \"location\": {\"geoname_id\": 2147714, \"capital\": \"Canberra\", \"languages\": [{\"code\": \"en\", \"name\": \"English\", \"native\": \"English\"}], \"country_flag\": \"https://assets.ipstack.com/flags/au.svg\", \"country_flag_emoji\": \"\\ud83c\\udde6\\ud83c\\uddfa\", \"country_flag_emoji_unicode\": \"U+1F1E6 U+1F1FA\", \"calling_code\": \"61\", \"is_eu\": false}, \"time_zone\": {\"id\": \"Australia/Sydney\", \"current_time\": \"2024-02-27T05:03:58+11:00\", \"gmt_offset\": 39600, \"code\": \"AEDT\", \"is_daylight_saving\": true}, \"currency\": {\"code\": \"AUD\", \"name\": \"Australian Dollar\", \"plural\": \"Australian dollars\", \"symbol\": \"AU$\", \"symbol_native\": \"$\"}, \"connection\": {\"asn\": 7545, \"isp\": \"Tpg Telecom Limited\"}}]);"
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

[`List[M200OKResponseInDifferentLanguageCopy]`](../../doc/models/m200-ok-response-in-different-language-copy.md)

## Example Usage

```python
language = 'ru'

result = bulk_ip_lookup_controller.response_in_different_language(language)
print(result)
```

## Example Response *(as JSON)*

```json
[
  {
    "ip": "72.229.28.185",
    "type": "ipv4",
    "continent_code": "NA",
    "continent_name": "Северная Америка",
    "country_code": "US",
    "country_name": "Соединенные Штаты",
    "region_code": "NY",
    "region_name": "штат Нью-Йорк",
    "city": "Манхеттен",
    "zip": "10020",
    "latitude": 40.7589111328125,
    "longitude": -73.97901916503906,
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
      "current_time": "2024-02-26T13:14:49-05:00",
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
      "asn": 12271,
      "isp": "Charter Communications Inc"
    }
  },
  {
    "ip": "110.174.165.78",
    "type": "ipv4",
    "continent_code": "OC",
    "continent_name": "Океания",
    "country_code": "AU",
    "country_name": "Австралия",
    "region_code": "NSW",
    "region_name": "Новый Южный Уэльс",
    "city": "Сидней",
    "zip": "1210",
    "latitude": -33.87070083618164,
    "longitude": 151.20680236816406,
    "location": {
      "geoname_id": 2147714,
      "capital": "Canberra",
      "languages": [
        {
          "code": "en",
          "name": "English",
          "native": "English"
        }
      ],
      "country_flag": "https://assets.ipstack.com/flags/au.svg",
      "country_flag_emoji": "🇦🇺",
      "country_flag_emoji_unicode": "U+1F1E6 U+1F1FA",
      "calling_code": "61",
      "is_eu": false
    },
    "time_zone": {
      "id": "Australia/Sydney",
      "current_time": "2024-02-27T05:14:49+11:00",
      "gmt_offset": 39600,
      "code": "AEDT",
      "is_daylight_saving": true
    },
    "currency": {
      "code": "AUD",
      "name": "Australian Dollar",
      "plural": "Australian dollars",
      "symbol": "AU$",
      "symbol_native": "$"
    },
    "connection": {
      "asn": 7545,
      "isp": "Tpg Telecom Limited"
    }
  }
]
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

[`List[M200OKSpecificResponseWithFieldsParameter1]`](../../doc/models/m200-ok-specific-response-with-fields-parameter-1.md)

## Example Usage

```python
fields = 'zip'

result = bulk_ip_lookup_controller.specific_response_with_fields_parameter(fields)
print(result)
```

## Example Response *(as JSON)*

```json
[
  {
    "zip": "10020"
  },
  {
    "zip": "1210"
  }
]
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
| `output` | `str` | Query, Required | - |

## Response Type

[`Batch`](../../doc/models/batch.md)

## Example Usage

```python
output = 'xml'

result = bulk_ip_lookup_controller.xml_output(output)
print(result)
```

## Example Response *(as XML)*

```xml
<batch>
  <result index="0">
    <ip>72.229.28.185</ip>
    <type>ipv4</type>
    <continent_code>NA</continent_code>
    <continent_name>North America</continent_name>
    <country_code>US</country_code>
    <country_name>United States</country_name>
    <region_code>NY</region_code>
    <region_name>New York</region_name>
    <city>Manhattan</city>
    <zip>10020</zip>
    <latitude>40.7589111328125</latitude>
    <longitude>-73.9790191650391</longitude>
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
      <current_time>2024-02-26 13:23:16-05:00</current_time>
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
      <asn>12271</asn>
      <isp>Charter Communications Inc</isp>
    </connection>
  </result>
  <result index="1">
    <ip>110.174.165.78</ip>
    <type>ipv4</type>
    <continent_code>OC</continent_code>
    <continent_name>Oceania</continent_name>
    <country_code>AU</country_code>
    <country_name>Australia</country_name>
    <region_code>NSW</region_code>
    <region_name>New South Wales</region_name>
    <city>Sydney</city>
    <zip>1210</zip>
    <latitude>-33.8707008361816</latitude>
    <longitude>151.206802368164</longitude>
    <location>
      <geoname_id>2147714</geoname_id>
      <capital>Canberra</capital>
      <languages>
        <code>en</code>
        <name>English</name>
        <native>English</native>
      </languages>
      <country_flag>https://assets.ipstack.com/flags/au.svg</country_flag>
      <country_flag_emoji>🇦🇺</country_flag_emoji>
      <country_flag_emoji_unicode>U+1F1E6 U+1F1FA</country_flag_emoji_unicode>
      <calling_code>61</calling_code>
      <is_eu></is_eu>
    </location>
    <time_zone>
      <id>Australia/Sydney</id>
      <current_time>2024-02-27 05:23:16+11:00</current_time>
      <gmt_offset>39600</gmt_offset>
      <code>AEDT</code>
      <is_daylight_saving>1</is_daylight_saving>
    </time_zone>
    <currency>
      <code>AUD</code>
      <name>Australian Dollar</name>
      <plural>Australian dollars</plural>
      <symbol>AU$</symbol>
      <symbol_native>$</symbol_native>
    </currency>
    <connection>
      <asn>7545</asn>
      <isp>Tpg Telecom Limited</isp>
    </connection>
  </result>
</batch>
```

