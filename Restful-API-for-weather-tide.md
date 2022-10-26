This is a draft specification for the protocol for posting and receiving weather and tide data.

* station
* sensor

line protocol
```
// v1
// https://docs.influxdata.com/influxdb/v1.8/write_protocols/line_protocol_reference/
weather,location=us-midwest temperature=82 1465839830100400200

// v2
// https://docs.influxdata.com/influxdb/v2.4/reference/syntax/line-protocol/
// Syntax
<measurement>[,<tag_key>=<tag_value>[,<tag_key>=<tag_value>]] <field_key>=<field_value>[,<field_key>=<field_value>] [<timestamp>]

// Example
myMeasurement,tag1=value1,tag2=value2 fieldKey="fieldValue" 1556813561098000000

```

```
POST
GET
```

```
/v1.0/
```
