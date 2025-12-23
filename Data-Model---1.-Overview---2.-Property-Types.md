Below is a table of property data types to enforce uniform data representation across all datapoints. 

|**Property Type**|**Description**|
|---|---|
|`String`|Primitive type|
|`Number`|Primitive type|
|`Boolean`|Primitive Type|
|`DateTime`*|Full ISO timestamp, eg: `2025-01-01T00:00:00.0000Z`|
|`Date`*|Calendar date presented as an object, eg: `{year: 2024, month: 7, day: 18}`|
|`ISODate`*|Calendar date presented as `YYYY-MM-DD`|
|`Time`*|Time of day in 24h time, presented as an object, eg: `{hour: 12, minute: 30, second: 0}`|
|`Duration`*|A non-specific, continuous span of time, presented as an ISO-8601 Duration, eg: `P14D` (14 days)|
|`Interval`*|A specific, continuous span of time with a start and end, bound by ISO-8601 timestamps or a timestamp and a duration|
|`Array<propertyType>|An array of `propertyType`|
|`Enum`|[Enumerator](#enums) - Special type that denotes a single value in a group of predefined/unchanging values|
|`GeoJSON`|[Valid geoJSON](https://geojson.org/). |
|`OSGeo`|[OpenSearch-coded](https://opensearch.org/docs/latest/field-types/supported-field-types/geographic/) geospatial data. OSGeo is used for OpenSearch indexing and may differ from raw GeoJSON in structure or supported geometry types|
|`Primary Key`|DynamoDB primary key; composed of a partition key (pk) and sort key (sk)|
|`URL`|A `String` URL|

* Review [luxon](https://moment.github.io/luxon/api-docs/index.html#duration) documentation regarding time-related property types.

## Date vs ISODate

* `Date` is used when the date needs to be decomposed into components.
* `ISODate` is used when a compact, sortable string representation is preferred.

## Duration vs Interval

* `Duration` is a continuous length of time with no fixed start or end
* `Interval` is a continuous length of time *anchored* by specific start and end `DateTimes`

