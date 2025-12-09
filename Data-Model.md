# Data Model
Written: 2024-11-15 
Updated: 2025-12-09
Author: Team Osprey

#### Changelog
2025-12-09: Split Data model into sections: [Introduction](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model), [Schemas](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas), [ENUMs](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-ENUMs). 

**Note** this data model is a work-in-progress  and is subject to change at any time.

[MURAL WIP](https://app.mural.co/t/bcparks2575/m/dds5274/1731535677616/06b2ecf8407b6736c15629da1a05a057b5f49f86)

### Goal
The goal of this document is to outline the datatypes and schemas that will most likely be necessary to move forward with PRDT reservation system as a whole.

## Property Types
Below is a table of the data types used in the MVD to enforce uniform data representation across all datapoints. 

|**Property Type**|**Description**|
|---|---|
|`String`|Primitive type|
|`Number`|Primitive type|
|`Boolean`|Primitive Type|
|`DateTime`*|Full ISO timestamp, eg: `2025-01-01T00:00:00.0000Z`|
|`Date`*|Calendar date presented as an object, eg: `{year: 2024, month: 7, day: 18}`|
|`ISODate`*|Calendar date presented as `YYYY-MM-DD`|
|`Time`*|Time of day in 24h time, presented as an object, eg: `{hour: 12, minute: 30, second: 0}`|
|`Duration`*|A non-specific, continuous span of time, presented as an object, eg: `{days: 14}`|
|`Interval`*|A specific, continuous span of time with a start and end bound by `DateTimes`|
|[`propertyType`]|An array of `propertyType`|
|`Enum`|[Enumerator](#enums) - Special type that denotes a single value in a group of predefined/unchanging values|
|`GeoJSON`|[Valid geoJSON](https://geojson.org/). |
|`OSGeo`|[OpenSearch-coded](https://opensearch.org/docs/latest/field-types/supported-field-types/geographic/) geospatial data.
|`Primary Key`|DynamoDB primary key; either single key or combination partition and sort keys|
|`URL`|A `String` URL|

* Review [luxon](https://moment.github.io/luxon/api-docs/index.html#duration) documentation regarding time-related property types.

## DynamoDB Partitioning
DynamoDB will serve as the primary database framework for most authoritative data in the project. The data model for this project uses a compound `pk`/`sk` primary key structure in DynamoDB. To maintain consistency and readability in the database, the `pk`/`sk` naming for data items should endeavour to follow this convention:
#### Partition Key (pk)
Should start with the name of the datatype schema, and be followed by a collection identifier. Properties should be connected by a double colon `::`. There are cases where the collection identifier may be followed again by other properties. See [schemas](#schemas) for more information.
```
<schema>::<collectionId>
```
```json
// Simple pk example: Protected Area:
// schema: 'protectedArea'
// collection identifier: not necessary as protected areas are a reasonably small dataset
"pk": "protectedArea"
```
```json
// Standard pk example: Facility:
// schema: 'facility'
// collection identifier: the ORCS of the parent protected area that contains the facility
"pk": "facility::7"
```
```json
// Complex pk example: Product:
// schema: 'product'
// collection identifier: the ORCS of the parent protected area that contains the facility where the product is offered, the type of activity the product pertains to, and the identifier of the activity
"pk": "product::7::dayuse::1"
```
#### Sort Key (sk)
Should uniquely identify the data item within the partition as concisely as possible while utilizing data properties that may assist in search filtering. 
* If the number of items within a partition can grow indefinitely, an `identifier` should be used. An `identifier` will logically increment every time a new item is added to the partition. 
* If the number of items within a partition is finite (such as items correlating to dates), then the `sk` should be comprised of data properties that are inherently unique to that item.

In some cases a combination of the above two methods may be necessary.

```json
// Simple sk example: Protected Area:
// Unique identification method: ORCS - all protected areas have unique ORCS.
"pk": "protectedArea"
"sk": "7"
```
```json
// Scalable sk with identifier example: Facility:
// Unique identification method: Type of facility ('parking') and identifier (1 - the first parking
// lot in ORCS 7)
"pk": "facility::7"
"sk": "parking::1"
```
```json
// Finite sk example: Product Schedule:
// Unique identification method: Product identifier and the specific date of interest
// Information on ORCS 7 dayuse activity 1 product 1 specifically on 2025-01-15 
"pk": "product::7::dayuse::1"
"sk": "1::2025-01-15"
```

## Global Identifiers and GSIs
A single global identifier (`globalId`) lends itself to better identify items of certain schemas instead of a compound `pk`/`sk`. In these cases, using a standard UUID to uniquely identify single items is recommended. In these cases, a compound `pk`/`sk` should still be defined and utilized for the item as it will likely be stored in a DynamoDB table enforcing compound primary keys, but a GSI can be created that partitions data based on its `globalId`.

## OpenSearch Partitioning
OpenSearch will serve as a supplementary data tool alongside DynamoDB that will facilitate more complicated search patterns than can be supported by DynamoDB. In particular, OpenSearch excels at unstructured text and geospatial searches in large data pools. In cases where users will be 'browsing' or otherwise searching for non-specific items, OpenSearch will be used first to parse the database efficiently. Narrower searches will default to DynamoDB.

Since DynamoDB is the authoritative source of truth for data in the project, OpenSearch indexes will be populated by DynamoStreams that replicate any change made in DynamoDB to the appropriate OpenSearch index.

* In the case of some geospatial data, the related geojson is too large to fit within the DynamoDB item size limits. In this case, AWS S3 will be used to store the source of truth, and will be linked to the DynamoDB item, possibly by an S3 URL. The geospatial data in S3 will also be replicated into OpenSearch.

OpenSearch uses single `id`s to uniquely identify items in an index. The naming convention for `id` should be a combination of the `pk`/`sk` from the parent item in DynamoDB, separated by `#`.

```json
// Example: Facility
"id": "facility::7#parking::1"
```
# Schemas

Moved to [schemas](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas).

# ENUMs

Moved to [ENUMs](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-ENUMs)

# API Endpoints
Subject to change while AWS CDK is implemented over the existing SAM template generated endpoints.

*Removed* 2025-12-09 for being out of date. Look at document revision history to view.


