
# Result 1

## Structure

`Result1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `index` | `int` | Optional | - |
| `ip` | `str` | Required | - |
| `mtype` | `str` | Required | - |
| `continent_code` | `str` | Required | - |
| `continent_name` | `str` | Required | - |
| `country_code` | `str` | Required | - |
| `country_name` | `str` | Required | - |
| `region_code` | `str` | Required | - |
| `region_name` | `str` | Required | - |
| `city` | `str` | Required | - |
| `zip` | `int` | Required | - |
| `latitude` | `str` | Required | - |
| `longitude` | `str` | Required | - |
| `location` | [`Location3`](../../doc/models/location-3.md) | Required | - |
| `time_zone` | [`TimeZone7`](../../doc/models/time-zone-7.md) | Required | - |
| `currency` | [`Currency3`](../../doc/models/currency-3.md) | Required | - |
| `connection` | [`Connection3`](../../doc/models/connection-3.md) | Required | - |

## Example (as XML)

```xml
<result index="252">
  <ip>ip0</ip>
  <type>type4</type>
  <continent_code>continent_code6</continent_code>
  <continent_name>continent_name6</continent_name>
  <country_code>country_code4</country_code>
  <country_name>country_name2</country_name>
  <region_code>region_code4</region_code>
  <region_name>region_name4</region_name>
  <city>city4</city>
  <zip>118</zip>
  <latitude>latitude0</latitude>
  <longitude>longitude0</longitude>
  <location>
    <geoname_id>94</geoname_id>
    <capital>capital0</capital>
    <languages>
      <code>code0</code>
      <name>name2</name>
      <native>native6</native>
    </languages>
    <country_flag>country_flag2</country_flag>
    <country_flag_emoji>country_flag_emoji2</country_flag_emoji>
    <country_flag_emoji_unicode>country_flag_emoji_unicode2</country_flag_emoji_unicode>
    <calling_code>152</calling_code>
    <is_eu>is_eu2</is_eu>
  </location>
  <time_zone>
    <id>id2</id>
    <current_time>current_time0</current_time>
    <gmt_offset>gmt_offset0</gmt_offset>
    <code>code0</code>
    <is_daylight_saving>is_daylight_saving0</is_daylight_saving>
  </time_zone>
  <currency>
    <code>code8</code>
    <name>name0</name>
    <plural>plural4</plural>
    <symbol>symbol8</symbol>
    <symbol_native>symbol_native4</symbol_native>
  </currency>
  <connection>
    <asn>242</asn>
    <isp>isp8</isp>
  </connection>
</result>
```

