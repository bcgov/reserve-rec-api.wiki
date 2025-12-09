# Data Model
Written: 2024-11-15 
Updated: 2025-12-09
Author: Team Osprey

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


# API Endpoints
Subject to change while AWS CDK is implemented over the existing SAM template generated endpoints.
## Protected Areas
#### GET All Protected Areas
Gets all protected areas in the system. 
```
GET /protected-areas
```
**Returns:** all protected areas in the system.

#### GET Specific Protected Area
Gets a specific protected area in the system.
```
GET /protected-areas/<orcs>
GET /protected-areas?orcs=<orcs>
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the protected area.|

**Returns:** A single specific protected area with the ORCS `<orcs>`.

## Subareas ( to be changed to GeoZones)
#### GET Subareas by ORCS
Gets all subareas that are linked to a specific ORCS (all subareas within a specific park).
```
GET /subareas?orcs=<orcs>
GET /protected-areas/<orcs>/subareas
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|

**Returns:** All subareas linked to the protected area with the ORCS `<orcs>`.

#### GET Specific Subarea
Gets a specific subarea within a specific park.
```
GET /subareas?orcs=<orcs>&subareaId=<subareaId>
GET /protected-areas/<orcs>/subareas/<subareaId>
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|
|`subareaId`|The subarea ID of the subarea|

Optional query parameters:
|parameter|description|
|---|---|
|`fetchFacilities`|Fetches the list of facilities defined by the facility `sk`s in the `facilities` property of the subarea. The `facilites` property is overwritten with the list of facilities when returning the subarea. Gets the facilities of the subarea in the same call as the subarea GET, but is equally resource intensive as doing individual facility GETs by subarea.|
|`fetchActivities`|Fetches the list of activities defined by the activity `sk`s in the `activities` property of the subarea. The `activities` property is overwritten with the list of activities when returning the subarea. Gets the activities of the subarea in the same call as the subarea GET, but is equally resource intensive as doing individual activity GETs by subarea.|

**Returns:** A single subarea identified by its subarea ID and the ORCS of its parent protected area.

#### POST Subarea
Creates a brand new subarea within the provided protected area. Creating a brand new subarea will automatically assign the next logical `subareaId` to the newly created subarea. 
```
POST /subareas?orcs=<orcs>
POST /protected-areas/<orcs>/subareas
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|

Optional POST body parameters (see [subarea](#subarea)):
```
displayName
description
isVisible
searchTerms
envelope
location
```
**Returns:** The details of the newly created subarea.  

#### PUT Subarea
Updates an existing subarea.
```
PUT /subareas?orcs=<orcs>&subareaId=<subareaId>
PUT /protected-areas/<orcs>/subareas/<subareaId>
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|
|`subareaId`|The subarea ID of the subarea|

Optional PUT body parameters (see [subarea](#subarea)):
```
displayName
description
isVisible
searchTerms
envelope
location
version (if serial updating is enforced)
```
Adding facilities and activities to subareas will be handled by a separate endpoint to ensure proper linkage between data types. 
**Returns:** Success/Failure message.

## Facilities
#### GET Facilities by ORCS
Gets all facilities that are linked to a specific ORCS (all facilities within a specific park).
```
GET /facilities?orcs=<orcs>
GET /protected-areas/<orcs>/facilities
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|

**Returns:** All facilities linked to the protected area with the ORCS `<orcs>`.

#### GET Facility by ORCS and Facility Type/ID
Gets a specific facility by ORCS, facility type, and facility ID.
```
GET /facilities?orcs=<orcs>&facilityType=<facilityType>&facilityId=<facilityId>
GET /protected-areas/<orcs>/facilities/<facilityType>/<facilityId>
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|
|`facilityType`|The type of facility (trail, parking, campground, etc)|
|`facilityId`| Facility identifier|

Optional query parameters:
|parameter|description|
|---|---|
|`fetchActivities`|Fetches the list of activities defined by the activity `sk`s in the `activities` property of the facility. The `activities` property is overwritten with the list of activities when returning the facility. Gets the activities of the facility in the same call as the facility GET, but is equally resource intensive as doing individual activity GETs by facility.|

**Returns:** A single facility with `orcs`, `facilityType` and `facilityId`

## Activities
#### GET Activities by ORCS
Gets all activities that are linked to a specific ORCS (all activities within a specific park).
```
GET /activities?orcs=<orcs>
GET /protected-areas/<orcs>/activities
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|

**Returns:** All facilities linked to the protected area with the ORCS `<orcs>`.

#### GET Activity by ORCS and Activity Type/ID
Gets a specific activity by ORCS, activity type, and activity ID.
```
GET /activities?orcs=<orcs>&activityType=<activityType>&activityId=<activityId>
GET /protected-areas/<orcs>/activities/<activityType>/<activityId>
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|
|`activityType`|The type of activity(camping, dayuse, etc)|
|`activityId`| Activity identifier|

Optional query parameters:
|parameter|description|
|---|---|
|`fetchFacilities`|Fetches the list of facilities defined by the facility `sk`s in the `facilities` property of the activity. The `facilities` property is overwritten with the list of facilities when returning the activity. Gets the facilities of the activity in the same call as the activity GET, but is equally resource intensive as doing individual facility GETs by activity.|

**Returns:** A single activity with `orcs`, `activityType` and `activityId`.

#### GET Products by Activity
Gets a list of products associated with an activity.
```
GET /products?orcs=<orcs>&activityType=<activityType>&activityId=<activityId>
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|
|`activityType`|The type of activity(camping, dayuse, etc)|
|`activityId`| Activity identifier|

**Returns:** A list of products belonging to the activity with `orcs`, `activityType` and `activityId`.

#### GET Product by ORCS, Activity and ProductId.
Gets a specific product by ORCS, activity type, activity ID and product ID.

```
GET /products?orcs=<orcs>&activityType=<activityType>&activityId=<activityId>&productId=<productId>
```
|parameter|description|
|---|---|
|`orcs`|The orcs number of the parent protected area.|
|`activityType`|The type of activity(camping, dayuse, etc)|
|`activityId`| Activity identifier|
|`productId`| Product identifier|

Optional query parameters:

|parameter|description|
|---|---|
|`fetchPolicies`|Fetches the list of policies (`booking`, `fee`, `change` and `party`) defined by the policy `sk`s in the `bookingPolicy`, `feePolicy`, `changePolicy` and `partyPolicy` properties of the product. The `bookingPolicy`, `feePolicy`, `changePolicy` and `partyPolicy` properties are overwritten with the full policies when returning the product. Gets the policies of the product in the same call as the product GET, but is equally resource intensive as doing individual policy GETs by product.|
|`fetchSchedule`|Fetches a portion of the product schedule between a range of dates. If `startDate` is also provided with the call, the schedule date for just that single date is returned. If `startDate` and `endDate` are provided with the call, all the schedule dates between `startDate` and `endDate` inclusive are also provided with the call. If neither `startDate` nor `endDate` are provided, the current date is determined and a window of predetermined length (default is 2 weeks) is returned with the call. Gets the schedule of the product in the same call as the product GET, but is equally resource intensive as doing individual product schedule date GETs.|
|`startDate`|The specific date of the product schedule to return or the start of a range of dates to return. In `ISODate` format (YYYY-MM-DD). Timezone is determined by the facility where the product is offered.|
|`endDate`|The end of a range of dates to return. Argument `startDate` must also be provided. In `ISODate` format (YYYY-MM-DD). Timezone is determined by the facility where the product is offered.|



