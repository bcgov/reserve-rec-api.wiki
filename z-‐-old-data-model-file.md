# Data Model
Written: 2024-11-15 
Updated: 2026-02-24
Author: Team Osprey

#### Changelog
2025-12-19: Added Summary
2025-12-09: Split Data model into sections: [Introduction](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model), [Schemas](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas), [ENUMs](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-ENUMs). 
2025-02-24: Moved to [https://bcgov.github.io/reserve-rec-api](https://bcgov.github.io/reserve-rec-api)

Written: 2024-11-15 Updated: 2025-12-30 Author: Team Osprey

# Reservations Data Model — Summary
The PRDT data model is the foundation that allows BC Parks to offer any kind of outdoor experience — from campsites to cabins, trail passes, backcountry permits, parking, and future offerings we haven’t imagined yet. It’s designed to be flexible, scalable, and easy to maintain as park operations evolve.

At its core, the model separates **where** an experience happens, **what** the experience is, **when** it’s available, **how** it’s governed, and **who** is interacting with it. By keeping these ideas separate, the system can adapt to new experience types, new rules, and new geographies without major redesign.

## Why This Model Exists
BC Parks manages a huge variety of experiences. Most are contained entirely within parks - but some span multiple parks, and some only cover part of a park. Experiences also change seasonally, depend on geospatial boundaries, and require different rules or capacities.

The data model provides a unified structure that can represent all of these cases consistently — even as offerings grow or change.

## [Collections — The Top‑Level Grouping](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---1.-Introduction#collections-and-collection-ids)
Instead of using legally defined park boundaries (ORCS numbers), the system uses collections — flexible groupings that reflect real‑world operational needs.
A collection may include:
- one park
- multiple parks
- part of a park
- areas that aren’t parks at all

Collections are not a schema or entity (yet) — they’re labels used to group related reference data so the system can reason about an experience domain consistently.

<img width="829" height="813" alt="image" src="https://github.com/user-attachments/assets/0a15575f-6dde-41f7-8195-acf0097b1c82" />

## [Important Datatypes](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---1.-Introduction)
- [Geozones](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---3.-Geozones) - defined spatial boundaries that group assets or regions together so products, rules, and availability can be applied consistently across a specific geographic area.
- [Facilities](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---4.-Facilities) - specific, physical elements that describe real-world infrastructure or natural features that visitors interact with directly. 
- [Activities](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---5.-Activities) - generalized recreational opportunities - such as camping or trail use - that describe what experiences are potentially available to visitors at specific locations without factoring in when they are actually available or which reservation policies apply.
- [Products](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---6.-Products-and-ProductDates)  (WIP) - reservable offerings that define what is being booked along with the general policies and other operational parameters that govern how it can be reserved
- [ProductDates](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---6.-Products-and-ProductDates) (WIP) - fully resolved, day-specific configurations of a product that combine the governing policies into a single authoritative snapshot for that date.
- [Assets](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---7.-Inventory-and-Assets) (WIP) - persistent logical units - usually physical but sometimes conceptual - that represent something whose ownership or allocation can change day-to-day. The non-temporal part of **inventory**.
- [Inventory](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---7.-Inventory-and-Assets) (WIP) - date-specific availability records for an asset, representing the smallest unit of reservable capacity and serving as the concurrency boundary for bookings. 
- [Policies](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---8.-Policies) (WIP) - define the rules and conditions that govern how a product can be reserved or modified. 
- Users (WIP) - Individuals who interact with the system, carrying identity, roles, and permissions that shape what they can see or do.
- [Bookings](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---9.-Bookings-and-Transactions) (WIP) - Records that formalize a user’s commitment to a specific offering by allocating inventory under the governing policies.
- [Transactions](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---9.-Bookings-and-Transactions) (WIP) - Financial records that capture the payment events associated with creating, modifying, or canceling a booking or multiple bookings.
- [(Protected areas)](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---3.-Geozones#protected-areas) - a legacy datatype representing a legally-defined park unit, represented in this model as a specialized geozone rather than its own datatype. 

<img width="928" height="1387" alt="reservations_data_model-Base Model drawio" src="https://github.com/user-attachments/assets/83661e00-64c9-47fc-a361-a7aba48eb3de" />


## [The Five Contexts of Every Experience](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---2.-Contexts)
Every experience in the system is described through five independent “contexts.” Each context answers a different question:

#### Spatial Context — “Where does it happen?”
Defines the physical place or region. Definitions include geospatial datapoints.

#### Intent Context — “What is the user doing?” or "What does the user want to do?"
Defines the nature of the experience. This layer is experience‑agnostic, so new experience types can be added without restructuring the rest of the model.

#### Temporal Context — “When is it available?”
Defines schedules and availability. Temporal data changes frequently (seasonally, daily, even hourly), so isolating it keeps the system fast and maintainable.

#### Governance Context — “How is it managed?”
Defines rules, constraints, and operational behaviour. Governance can change independently of location, experience type, or schedule.

#### Identity Context — “Who is interacting with it?”
Defines users, roles, and permissions. Identity influences what people can see or do across all other contexts.

<img width="864" height="1289" alt="reservations_data_model-Contexts drawio" src="https://github.com/user-attachments/assets/14e4dd89-14f9-4df0-a0b6-c2f0b3033e02" />

## [How Data Is Stored](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---1.-Introduction#schema-categorization)
The model separates data into two major categories:

**Reference Data**
- Long‑lived, mostly static information (e.g., geozones, facilities, activities).
- Stored in a read‑optimized DynamoDB table.

**Transactional Data**
- Short‑lived, frequently updated information (e.g., bookings, user interactions).
- Stored in a write‑optimized DynamoDB table.

**DynamoDB** is the authoritative source of truth, using predictable partition keys for consistent access patterns. DynamoDB excels at structured queries - in other words, if you know what you're looking for, DynamoDB can get it for you cheaply and quickly. 

**OpenSearch** is used for:
- full‑text search
- geospatial search
- browsing and discovery

It stays synchronized with DynamoDB through DynamoDB streams. OpenSearch excels where DynamoDB is weak - unstructured, fuzzy searching - and therefore serves as a supplementary data management tool. 

In both public and administrative user stories, the system will drive users towards DynamoDB queries as their journey gets more and more specific, but OpenSearch remains to serve broader browsing and discovery use cases.  

## In Plain Terms

1. **This system sells experiences. Every experience is made of 5 ingredients: where, what, when, how, and who.**


2. **This model keeps these ingredients independent enough that they can be mixed and matched in any combination, without rewriting the system when something changes.**


3. **This strategic separation is what gives the system its flexibility.
If we start blending these ingredients together in the wrong places, we lose extensibility and recreate the old system’s problems.** 

The documented KPIs reflect the initial delivery slice (backcountry registrations), but the strategic intent expressed by leadership is to build a unified, extensible reservation platform. This data model was intentionally designed to satisfy both: it supports whichever reservations experience 'slice' must be addressed first, while providing a scalable foundation for all future offerings.

Read about the data model in more detail [on the wiki.](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model)


# DynamoDB Partitioning

DynamoDB is the authoritative data store for most reference data in the PRDT system. All schemas use a **compound primary key** consisting of:

* **pk** - the partition key
* **sk** - the sort key

This structure groups related items together and ensures predictable, efficient queries. Combined, the `pk` and `sk` must be unique system-wide. 

To maintain consistency across all schemas, `pk`/`sk` values should aim to follow a shared naming convention.

## Partition Key (pk)

The partition key identifies a **logical grouping** of related items.

It should always begin with the **schema name** of the datatype the `pk` identifies.

Additional scoping properties should be appended when needed. For example, the `collectionId` is the backbone that groups experiences together logically. Appending `collectionId` will scope the partition to focus on items related by `collectionId`. 

```js
// Example pk for geozone for collection with collectionId bcparks_1
pk: geozone::bcparks_1                           
```

## Sort Key (sk)
The sort key uniquely identifies an item **within** a partition.

It should be concise, predictable, and structured to support efficient queries.

General sk rules:
* If the number of items in a partition is **unbounded**
   * If the **order** items are created in matters, or the `sk` is to remain **human-readable**, use an atomically incrementing **identifier**.
   * If the **order** does not matter and the `sk` does not need to remain **human-readable**, a UUID may suffice (less overhead on POST).
* If the number of items in a partition is projected to remain theoretically **finite**, use naturally unique properties to distinguish the item within a partition (e.g., productDates will have at most 1 item per day in each productDate partition, so use the short date to distinguish partition items),
* Some schemas may use a combination of approaches

```js
// Example pk/sk: productDate for 2025-12-31 for product #1 of dayuse activity #1 in collection bcparks_1 
pk: productDate::bcparks_1::dayuse::1
sk: 1::2025-12-31
```

## Global Identifiers and GSIs

Some schemas benefit from a **globalId** (UUID) that uniquely identifies an item across the entire system. 

This is useful when items must be referenced individually of a collection or other parent structure (e.g., bookings, user-generated content).

Leveraging a GSI on the `globalId` property can provide quick lookups for single items without having to know the item's data hierarchy or parent structure to craft its logical compound primary key. 

## OpenSearch Partitioning

OpenSearch is a distributed search and analytics engine that complements DynamoDB by supporting:

* full-text searching
* geospatial queries
* browsing and discovery search flows

It supplements DynamoDB where DynamoDB is weakest, namely in broad, unstructured search querying. DynamoDB remains the authoritative source, but it remains synchronized with OpenSearch indexes via **DynamoDB Streams**. 

### Large Geospatial Data

Some geospatial boundaries (e.g, polygons), exceed DynamoDB's item size limits. In these cases:

* The authoritative source becomes **AWS S3**
* The DynamoDB item stores a reference to the S3 source (URL)
* OpenSearch indexes the full geometry for spatial querying

### OpenSearch document IDs

Unlike DynamoDB, OpenSearch requires a single unique ID per document. To ensure reversibility and consistency, these IDs are constructed from the corresponding DynamoDB pk/sk:

```
<pk>#<sk>
```

This guarantees a one-to-one mapping between DynamoDB and OpenSearch. Since OpenSearch may index streamed data from multiple tables, the previous assertion of 
 
> Combined, the `pk` and `sk` must be unique system-wide. 

is a measure to prevent unintentional collisions across the various database services used in this project.

Below is a table of property data types to enforce uniform data representation across all datapoints. 

|**Property Type**|**Description**|
|---|---|
|`String`|Primitive type|
|`Number`|Primitive type|
|`Boolean`|Primitive Type|
|`DateTime`|Full ISO timestamp, eg: `2025-01-01T00:00:00.000Z`|
|`Date`|Calendar date presented as an ISO-8601 Date (YYYY-MM-DD), eg: `2024-07-18`|
|`Time`|Time of day in 24h time, as ISO-8601 time (hh:mm:ss(:fff)), eg `15:30:00`|
|`Duration`|A non-specific, continuous span of time, presented as an ISO-8601 Duration, eg: `P14D` (14 days)|
|`DurationObj`|A non-specific, continuous span of time, presented as an object, eg: `{days: 14}` (14 days)|
|`Interval`|A specific, continuous span of time with a start and end, bound by ISO-8601 timestamps or a timestamp and a duration|
|`Array[propertyType]`|An array of `propertyType`|
|`Enum`|[Enumerator](#enums) - Special type that denotes a single value in a group of predefined/unchanging values|
|`GeoJSON`|[Valid geoJSON](https://geojson.org/). |
|`OSGeo`|[OpenSearch-coded](https://opensearch.org/docs/latest/field-types/supported-field-types/geographic/) geospatial data. OSGeo is used for OpenSearch indexing and may differ from raw GeoJSON in structure or supported geometry types|
|`Primary Key`|DynamoDB primary key represented as an object; composed of a partition key (pk) and sort key (sk), eg: `{pk: 'PK', sk: 'SK'}`|

* Review [luxon](https://moment.github.io/luxon/api-docs/index.html#duration) documentation regarding time-related property types.

## Date vs ISODate

* `Date` is used when the date needs to be decomposed into components.
* `ISODate` is used when a compact, sortable string representation is preferred.

## Duration vs Interval

* `Duration` is a continuous length of time with no fixed start or end
* `Interval` is a continuous length of time *anchored* by specific start and end `DateTimes`

# Schema Categorization

The PRDT data model organizes all data into the following categories based on expected read/write intensity. This separation allows DynamoDB tables to be tuned for their specific workload patterns.

## Reference Data
Reference data consists of **long‑lived, persistent, and mostly static** information. It is read frequently and updated infrequently. Reference data is **read‑optimized** and stored in a DynamoDB table configured for high‑read throughput and predictable access patterns.

## Transactional Data
Transactional data consists of **short‑lived, dynamic, and frequently updated** information. It represents user actions or system events that change often. Transactional data is **write‑optimized** and stored in a DynamoDB table configured for high‑write throughput and rapid mutation.

## Relational Data (Future State)
[Relational Data](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---2.-Contexts#relationship-schemas) represents the connections between reference data items rather than the items themselves. These schemas capture two‑way, many‑to‑many relationships as bidirectional adjacency lists. Relational Data is intentionally lightweight and connection‑oriented. Each item expresses a single relationship and contains only the minimal information required to support efficient lookup in both directions. Its access patterns should be balanced: optimized enough to support fast traversal of the graph, but simple enough to remain flexible as the domain evolves. Relationship data does not necessarily need its own DyanmoDB table, but rather intelligently-designed GSIs.

# Collections and Collection IDs

Historically, the reservation system used parks (protected areas) as the highest level of data categorization. Parks are uniquely identified by their ORCS number — a legally defined identifier managed by an external authority.

This approach has proven too restrictive for a modern reservation system:
- ORCS values cannot be created, modified, or merged by the system.
- ORCS boundaries do not always align with real‑world experiences.
- Some offerings span multiple parks or only portions of parks

### Example - Desolation Sound
Desolation sound contains in part a single backcountry registration offering that spans multiple protected areas:
* Desolation Sound Park (ORCS 252)
* Malaspina Park (ORCS 6268)
* Cope Islands Park (ORCS ???)
* Roscoe Bay Park (ORCS 373)

Under an ORCS-centric model, this experience cannot be represented cleanly. 

## Collections

To regain control of the data hierarchy, this data model introduces **collections**.

A **collection** is the highest-level grouping of interrelated experiences in this data model. They are defined by **operational reality**, not legal boundaries. 

A collection may include:
* one park
* multiple parks
* partial areas of parks
* areas that are not parks at all

This gives the system full flexibility to represent real‑world experiences without being constrained by external legal definitions.

It is still possible to group experiences analogously to preexisting understandings where the protected area is the backbone of the grouping, like this example of Strathcona Park's BC Parks Collection:

<img width="810" height="796" alt="image" src="https://github.com/user-attachments/assets/1505bf78-8008-4933-94f2-b47d91451dd2" />

With collections, we can also represent the aforementioned [Desolation Sound](#example---desolation-sound) scenario as shown in the following image.

<img width="900" height="602" alt="image" src="https://github.com/user-attachments/assets/a5f6f82c-711b-48d5-a4be-0d9113adcd1b" />

## Collection IDs
A **collectionId** uniquely identifies a collection.

It does not need to follow any external standard - it only needs to be stable and unique, and be free of URL-reserved characters as they often appear in API paths.

For collections that relate to BC Parks and the experiences offered by BC Parks, the convention is

```
bcparks_<ORCS>
```

### Examples:
* Strathcona Park (ORCS 1) => `bcparks_1`
* A multi-park collection could be => `bcparks_252` or `bcparks_252_6268_373`

Collection IDs are used extensively in **reference data** to group related items across multiple schemas, ensuring that all data associated with a shared experience domain can be queried and reasoned about consistently.

It is important to note:

<h3>Collections are *not* a datatype (yet).</h3>

They do not represent a schema, entity, or object in the data model.

They are purely labels used to associate related reference‑data items.

(In the future, they may need to be converted to a datatype to include collection metadata, like a collection `displayName`).

# The Contexts of the Data Model
This data model is intentionally structured around several distinct contexts that describe every offering. Separating schemas based on these contexts ensure the system remains flexable, scalable, and capable of supporting any current or future experience type.

Each context encapsulates different aspects about any offering:
- [Spatial context](#spatial-context): **Where** does it occur?
- [Intent context](#intent-context): **What** is the experience?
- [Temporal context](#temporal-context): **When** is it available?
- [Governance context](#governance-context): **How** is it governed, restricted, or made available to users?
- [Identity context](#identity-context): **Who** is interacting with it?

<img width="864" height="1289" alt="reservations_data_model-Contexts drawio" src="https://github.com/user-attachments/assets/a0d6dcad-5325-46f0-ab62-a8da7767a310" />

In the detailed descriptions below, note that some schemas fall in to more than one category. This is intentional as these types often provide logical bridges between contexts.

## Spatial Context

"Where does the experience occur?"

Spatial context describes the physical location or region associated with an experience.

Schemas that focus on spatial context include:
* Geozones
* Facilities
* Protected Areas (as a supplementary datatype)

Spatial data answers *where* an experience takes place, independent of what the experience is or when it occurs. Spatial boundaries change slowly, but experiences and schedules change frequently.

By isolating spatial data, the system avoids unnecessary duplication and can support:
- multi‑park experiences
- partial‑park experiences
- user‑defined regions
- future non‑park experiences

## Intent Context

"What is the user doing?/What is the user wanting to do?"

Intent context defines the nature of the offering itself.

Schemas that focus on experience context include:
* Activities
* Products
* ProductDates
* Inventory

The intent layer answers *what* the experience is, independent of when it is offered. In some cases, the spatial context overlaps, as *where* an experience occurs quite often goes hand in hand with exactly *what* the experience is. Intent definitions evolve over time. New activities or product types can be introduced without restructuring spatial or temporal data. This keeps the model experience‑agnostic and future‑proof.

## Temporal Context

"When is the experience offered?"

Temporal context describes the time‑based availability of an experience.

Schemas that focus on temporal context include:
* Products
* ProductDates
* Inventory

The temporal layer answers *when* an experience is available. Temporal data changes frequently - yearly, seasonally, daily, sometimes faster. By isolating temporal context, the system can:
- regenerate schedules without touching spatial or experience data
- support rolling availability
- handle seasonal changes cleanly
- scale to millions of date‑specific items

## Governance Context

"How is the experience made available?"

Governance context defines the rules, constraints, and behaviours that control how an experience is offered.

Schemas that focus on governance context include:
* Products
* ProductDates
* Inventory
* Policies

This layer answers *how* the system regulates access to the experience. Governance rules change independently of location, experience type, or schedule.
By isolating governance:
- capacity, pricing, and other operational rules can change on a daily cadence without changing other aspects of the experience
- multiple experiences can share the same operational rules

## Identity Context

"Who is interacting with the experience"

The identity context describes the users, administrators, and system actors who interact with PRDT. It includes authentication state, roles, and permissions that determine what data is visible, what actions are allowed, and how governance rules are applied. Closely linked to governance context, identity is a cross‑cutting context that influences behaviour across spatial, experience, and temporal layers.

Schemas that focus on identity context include:
* Bookings
* Users
* Transactions

# User Journey Phases

Public visitors and administrative users alike must be able to navigate the reservation system intuitively, without needing deep knowledge of the underlying data model. Across both groups, most user journeys follow three distinct phases of interaction.

- [Discovery](#discovery-phase)
- [Alignment](#alignment-phase)
- [Commitment](#commitment-phase)

Public visitors move through these phases as personal user journeys, while administrative users interact with these phases as functional domains.

<img alt="reservations_data_model-User Journey Phases drawio" src="https://github.com/user-attachments/assets/19a0c7c0-386a-4d2d-b3cb-78a526b7b08e" />

## Discovery Phase

The Discovery Phase is where users begin their journey, typically by arriving on a public‑facing or admin‑facing landing page. At this point, the system cannot assume any level of familiarity.

Users may have
- **Extensive system knowledge** "I know what I am looking for and I know how to find it."
- **No system knowledge** "I am not sure what I am looking for or how to start looking for it."
- **Anything in between** A partial understanding of the system and its capabilities.

Because of this wide range of familiarity, the system must introduce itself clearly to newcomers while still allowing experienced users to move quickly. The Discovery Phase is designed to support both: it exposes the breadth of what the system can do while enabling direct navigation for those who already know their path.

Schemas that support the Discovery Phase are 

- Geozones
- Facilities
- Activities

These schemas form a loosely hierarchical, many‑to‑many network that supports non‑linear exploration. They allow users to browse the system at a high level—by place or by activityType—before narrowing down to specific offerings. Together, they cover the **spatial** and **intent** context of the model.

### Ideal Discovery Flow

The data model is optimized to resolve user intent in the following order:

**where** -> **what** -> **when**

This order was chosen because:
- Users often begin with a place in mind, even if vague.
- Activities (intent) become meaningful only once anchored to a location.
- Temporal context (availability, pricing, policies) can only be resolved once the offering is known

### How the Data Model Currently Supports Discovery

With the help of [OpenSearch](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---1.-Overview---1.-Data-Storage,-Access,-and-Authority#opensearch-partitioning), the system currently supports full text searching. By using the `searchTerms` property on geozones, facilities, and activities, searching for a shared term among several datatypes will return them in a query. 

Example: If a user enters 'Bedwell', they should be returned a list of geozones, facilities and activities that relate to the Bedwell Lake Area in Strathcona Park

### How a Future Data Model State Might Bolster Discovery

#### Relationship Schemas

Geozones, facilities, and activities form a graph‑shaped network of two-way-linked, many‑to‑many relationships. Because DynamoDB does not support joins, and foreign keys become complicated to manage as the system scales, these relationships should be represented explicitly as relationship items.

A relationship item stores a single edge in the graph.
The `pk`/`sk` pair provides the forward lookup, and a GSI provides the reverse lookup, enabling efficient two‑way navigation between domain objects.
This pattern is the standard NoSQL approach for modeling many‑to‑many relationships.


Example: The Bedwell Lakes Backcountry Camping Activity is two-way-linked to the Bedwell Lakes Trail Area Geozone. A potential relationship data item that conveys this link might look like the following JSON example:
```json
{
  "pk": "rel::activity::bcparks_1::backcountryCamp::1"           // Forward query pk = the compound primary key of the first item, separated by '::'
  "sk": "geozone::bcparks_1::2"                                  // Forward query sk = the compound primary key of the second item, separated by '::'
  "schema": "relationship",                                      
  "schema1": "activity",                                         // The schema of the first item
  "schema2": "geozone",                                          // The schema of the second item
  "pk1": "activity::bcparks_1",                                  // The pk of the first item (optional)
  "pk2": "geozone::bcparks_1",                                   // The pk of the second item (optional)
  "sk1": "backcountryCamp::1",                                   // The sk of the first item (optional)
  "sk2": "2",                                                    // The sk of the second item (optional)
  "gsipk": "rel::geozone::bcparks_1::2",                         // Reverse query pk = the compound primary key of the second item, separated by '::' (GSI partition key)
  "gsisk": "activity::bcparks_1::backcountryCamp::1"             // Reverse query sk = the compound primary key of the first item, separated by '::' (GSI sort key)
}
```

This relationship schema provides a separation of duties, and keeps geozones, facilities, and activities truly within their respective spatial and intent contexts. A separate DynamoDB would be necessary to hold these relationship items. 

Questions that this future state can help answer:

- **"I know where I want to go**, but I dont know what's available or when" 
   - Navigate to a geozone or facility and see the activities associated with the location.
- **"I know what I want to do, and I have a vague idea of where I want to go**, but I don't know exactly where it's available or when"
   - Search by activity -> shows activityType and the geozones and facilities where it is offered.

#### Search by ActivityType

Activities include both an activityType (the generalized experience) and a location‑scoped identity that distinguishes where that experience occurs. For example, Backcountry Camping in Strathcona Park and Backcountry Camping in E.C. Manning Park share the same activityType but occur in vastly different locations, and are therefore represented by different activities.

Some visitors may begin their journey with a clear sense of what they want to do, but little or no preference for where it happens. Searching by activityType supports this intent, but because there are only a small number of activityTypes, a query at this level can return a very large set of results.

Questions this future state can help answer:

- **"I know what I want to do**, but I don't know when it's available, and I don't care where"
   - Without any spatial narrowing, a broad activityType (e.g., “backcountry camping”) may return hundreds of results across the province. Many of these results will not be meaningful to the user, who likely has implicit geographic constraints (travel distance, region, familiarity).

This query is still technically supportable, but the system should encourage users to provide at least a general sense of place to avoid overwhelming or irrelevant results.

#### Date-First Querying

None of the Discovery Phase schemas include **temporal** context. This makes the question:

- **"I know when I want to go**, but I don't know where or what I want to do"

...difficult to answer at this stage. Supporting this journey would require live availability indexing across the entire system - something only possible once the operational data model is fully stable. This makes it a strong candidate for future enhancement rather than a core Discovery Phase feature.

### Administration in the Discovery Phase

Administrative users may be responsible for crafting entities that support the Discovery Phase, such as managing activities, facilities, and geozones to support current BC Parks experiences and offerings.

## Alignment Phase

Once users understand *what* exists - the places, facilities and activities available in the system - they move into the **Alignment Phase**, where the system begins translating their interests into concrete, reservable offerings. This is the moment where intent meets operational reality.

In this phase, users shift from broad exploration to evaluating specific options. They are no longer asking "What can I do?" but rather:

- **"What does BC Parks offer that matches what I want?"**
- **"When is it available?"**
- **"What rules or constraints apply?"**

The Alignment Phase is where the system resolves these questions by mapping user intent to actual, date-specific offerings.

Schemas that support the Alignment Phase are:

- Products
- ProductDates
- Inventory

These schemas introduce the **temporal** and **governance** contexts absent in the Discovery Phase. Together, they form the bridge between high-level exploration and concrete booking options. Regardless of how users arrived from the Discovery Phase, the Alignment Phase answers:

- **"I see what they've got in relation to what I want"**

... and ensures the user is looking at **valid, operationally grounded choices**. 

Administrative users operate heavily in the Alignment Phase, acting as system stewards. They ensure that the offerings presented to the public are correct, operational, and aligned with policy and capacity business rules. 

## Commitment Phase

Once public users have identified a specific offering that aligns with their intent, they enter the **Commitment Phase**. This is where the system formalizes the user's choice by allocating inventory, applying policies, and completing financial transactions. It is the moment where a user's interest becomes an operational obligation.

In this phase, the system must ensure that
- The inventory being claimed is valid and unambiguously owned
- The governing rules are correctly applied
- The user's identity and party details are captured
- Financial transactions, if any, are processed
- The booking is recorded in a durable, auditable form

Schemas that support the Commitment Phase are

- Bookings
- Users
- Transactions
- Policies

Regardless of path, the Commitment Phase answers:

- **"I've got what I want - or the closest available option - and I am ready to commit".**

This phase transforms the user's journey from exploration and evaluation into a legally and operationally binding commitment.

Administrative users participate in the Commitment Phase in two distinct ways:

- As actors who can create, modify, and cancel commitments on behalf of others
   - Administrators interact with the Commitment Phase schemas with elevated authority and visibility, but the Commitment Phase ensures that administrative actions remain auditable, policy-compliant, and consistent with public actions so as to preserve the operational integrity of the system. 
- As stewards of the operational rules that govern commitments
   - Administrators don't just make commitments, they design the conditions under which commitments can occur. 

The Commitment Phase is the most operationally sensitive part of the user journey, where concurrency, policy enforcement, and financial correctness must all converge. Administrators must be able to intervene, correct, and support public users without bypassing the safeguards that prevent double-allocation, financial inconsistencies, or policy violations. 

# Geozones

A geozone is a system‑defined spatial region used to group interrelated facilities, activities, and other geolocated data. Its defining feature is a geospatial polygon or bounding box that describes the physical boundary of the geozone. Geozones represent operational or experiential areas of interest — not legal boundaries — and provide a flexible way to describe geospatial regions meaningfully without the context of preexisting datatypes, such as parks/protected areas/subareas.

Protected areas can be extremely large and often contain vast regions with no visitor‑facing features. Geozones allow the system to focus on the specific areas that matter to users and administrators.

Geozones vary in size, but each one is designed to:
- group features that are meaningfully related
- be viewable on a single map without losing spatial clarity
- accurately convey proximity, distance, and relationships
- support rich search, discovery, and navigation experiences

## Public Use Cases
Geozones can represent visitor‑facing experiences such as:
- “Bedwell Lakes” within Strathcona Park
- “Cheakamus Lake Area” within Garibaldi

A geozone can serve as a landing zone for search queries (e.g., a user searching “bedwell” can be routed directly to the Bedwell Lakes geozone, even though it is only a subregion of Strathcona Park).

## Administrative Use Cases
Geozones can also group features that share:
- operational responsibilities
- maintenance bundles
- management workflow

This allows staff to work with meaningful operational regions (bundles) rather than legal park boundaries.

## Custom User-Defined Geozones
Authenticated users may define their own geozones for personal use — for example, marking a favourite backcountry loop or a region they frequently monitor. These user‑defined geozones live in their own collections and do not affect public or administrative geozones.

## DynamoDB Partitioning
Geozones use a compound primary key:

```
pk: geozone::<collectionId>
sk: <geozoneId>
```


Example — BC Parks geozone relating to Garibaldi Provincial Park (ORCS 7)
```
pk: geozone::bcparks_7
sk: 1
```

Querying this partition returns all geozones associated with the Garibaldi collection, enabling front‑end applications to build spatially meaningful home pages and navigation flows.

Example — User‑Defined Geozone
pk: geozone::user_12345
sk: 1


High cardinality of `collectionId` ensures DynamoDB performance remains stable regardless of the number of geozones in the system.

# Properties

Note: The geozone configuration file is the authoritative source for the current schema.

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the geozone. Always begins with `geozone::<collectionId>`. Groups all geozones within a collection. |
| `sk`                | String              | Sort key uniquely identifying the geozone within the partition. Typically `geozoneId` |
|`schema`|String|The datatype/schema. Will always be 'geozone' for geozones|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the geozone to its operational collection (e.g., `bcparks_1`). |
| `geozoneId`|Number| Identifier uniquely distinguishing this particular geozone from other geozones within the same collection|
| `identifier`|Number| See `geozoneId`|
| `displayName`              | String              | Human‑readable name of the geozone. |
| `description`       | String              | Optional descriptive text explaining the purpose or operational meaning of the geozone. |
| `envelope`          | OSGeo   | Bounding box containing authoritative spatial geometry.  |
| `boundary`|OSGeo|Authoritative spatial geometry, if it fits in DynamoDB.|
| `boundaryUrl`       | String  | Authoritative spatial geometry. Stored in S3 with a reference URL. |
|`location`|OSGeo|Geospatial point serving as a simplified point used for search relevance, sorting, clustering, and map pin placement|
|`minMapZoom`|Number|The smallest zoom level (furthest zoomed out) at which the object will render on a map if it is not in focus|
|`maxMapZoom`|Number|The largest zoom level (furthest zoomed in) at which the object will render on a map if it is not in focus|
|`imageUrls`|[String]|Array of urls of images of this data item|
|`timezone`|String|The IANA string timezone of the spatial data item|
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
| `creationDate`|DateTime|Timestamp of when the item was first created|
| `lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|
|`searchTerms`|String|Comma-separated list of terms OpenSearch can use to link text searches to this data item|
|`adminNotes`|String|Administrative notes to describe the data, will never be surfaced to the public|

# Examples

## Bedwell Trail Area

This geozone might be used to encompass the limits of the Bedwell Trail Area, showing the boundary of the backcountry area and the backcountry camping sites contained within.

```json
{
  "pk": "geozone::bcparks_1",
  "sk": "2",
  "schema": "geozone",
  "globalId": "345fg5e-4b7a-4c9f-9f22-1a4e8c9d77aa",
  "collectionId": "bcparks_1",
  "geozoneId": 2,
  "identifier": 2,
  "displayName": "Bedwell Trail Area",
  "description": "The Bedwell Lake Trail area in Strathcona Provincial Park is a steep but well‑built route leading to spectacular subalpine lakes surrounded by rugged mountain peaks, offering some of the park’s best day‑hiking and backcountry camping.",
  "envelope": {
    "type": "envelope",
    "coordinates": [
      [-125.610, 49.522],
      [-125.522, 49.482]
    ]
  },
  "boundary": {
    "type": "polygon",
    "coordinates": [
      [...],
    ]
  },
  "boundaryUrl": "",
  "location": {
    "type": "point",
    "coordinates": [-125.589, 49.498]
  },

  "minMapZoom": 8,
  "maxMapZoom": 18,
  "imageUrls": [
    "https://...",
    "https://..."
  ],
  "timezone": "America/Vancouver",
  "isVisible": true,
  "creationDate": "2026-01-05T22:30:00.000Z",
  "lastUpdated": "2026-01-05T22:30:00.000Z",
  "version": 1,
  "searchTerms": "bedwell lake, baby bedwell lake, cream lake...",
  "adminNotes": "..."
}
```

<img alt="image" src="https://github.com/user-attachments/assets/3b20f5ee-337c-4581-be8d-22785df35b90" />
The envelope represented in this geozone.


## Strathcona Provincial Park

This example geozone shows how a park may be represented as a special kind of geozone. An additional field `orcs` pertaining to the ORCS ID, or some other field signifying this special geozone case, could be added if absolutely necessary. 

```json
{
  "pk": "geozone::bcparks_1",
  "sk": "1",
  "schema": "geozone",
  "globalId": "8f3c2d1e-4b7a-4c9f-9f22-1a4e8c9d77aa",
  "collectionId": "bcparks_1",
  "geozoneId": 1,
  "identifier": 1,
  "displayName": "Strathcona Provincial Park",
  "description": " BC's oldest park on Vancouver Island, offering camping, hiking, and other wilderness experiences.",
  "envelope": {
    "type": "envelope",
    "coordinates": [
      [-125.000, 49.000],
      [-125.000, 49.000]
    ]
  },
  "boundary": {},
  "boundaryUrl": "s3://...",
  "location": {
    "type": "point",
    "coordinates": [-125.000, 49.000]
  },
  "minMapZoom": 6,
  "maxMapZoom": 16,
  "imageUrls": [
    "https://...",
    "https://..."
  ],
  "timezone": "America/Vancouver",
  "isVisible": true,
  "creationDate": "2026-01-05T22:30:00.000Z",
  "lastUpdated": "2026-01-05T22:30:00.000Z",
  "version": 1,
  "searchTerms": "buttle lake, strathcona, forbidden plateau, bedwell lake, elk river...",
  "adminNotes": "..."
}
```

# Protected Areas

Also known as 'parks', these datatypes were the backbone of older systems and are uniquely defined by the legally designated ORCS number assigned to each protected area. The concept of a 'park' or 'protected area' is shared by several areas of BC Parks so the definition used in this model is analogous to those pre-understood concepts. 

However, because the preexisting concept of a protected area is rooted in its legal definition, it is unable to change to accommodate the wide range of use cases this data model demands. This makes the protected area datatype a poor candidate for the backbone of this model.

[Collections](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---1.-Introduction#collections) remain the backbone of the data model, and [geozones](#geozones) remain the datatype at the very top of the data hierarchy. Protected areas can be represented as a subset of geozones and linked to collections as necessary to maintain continuity with historical systems or regulator requirements. See the [Strathcona Provincial Park](#strathcona-provincial-park) example of how this might be achieved. 

# Facilities

A facility is a specific, physical feature represented by a geographic point, polyline, or polygon. Facilities describe real‑world infrastructure or natural features that visitors interact with directly. They typically include man-made structures such as: parking lots, campgrounds, trailheads, buildings, and viewpoints, but they may also represent natural features such as lakes, beaches or mountains when those features are meaningful to the user experience. 

A single facility may support zero, one, or many activities, and users may require permission to visit, stay at, or otherwise use certain facilities.

Facilities provide parental groupings for [assets](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---7.-Inventory-and-Assets#assets), which are the smallest spatial elements in the system. 

Although facilities may resemble legacy BC Parks concepts, they are a distinct datatype within this data model and are not derived from any preexisting structure.

## Relationship to Geozones
Facilities and geozones are both spatial concepts, but they serve different purposes:
- Facilities represent physical objects or specific locations.
- Geozones represent conceptual regions that group multiple facilities, activities, or features.

Even when a facility uses a polygon to describe its footprint, it remains a physical feature, not a regional grouping.
This distinction keeps the spatial model clear, scalable, and easy to reason about.

Like geozones, facilities can be:
- system‑defined (BC Parks infrastructure)
- user‑defined (personal points or areas of interest)

Because facilities may belong to different audiences, they are grouped using `collectionIds`.
- A facility in Strathcona Park (ORCS 1) → facility::bcparks_1

# Properties
Note: The facility configuration file is the authoritative source for the current schema.

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the item. Always begins with `facility::<collectionId>`. Groups all facilities within a collection. |
| `sk`                | String              | Sort key uniquely identifying the item within the partition. Typically a combination of `facilityType` and `identifier` |
|`schema`|String|Item datatype/schema. Will always be 'facility' for facilities|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the facility to its operational collection (e.g., `bcparks_1`). |
| `facility`|Number| Identifier uniquely distinguishing this particular facility from other facilities of the same type within the same collection|
| `identifier`|Number| See `facilityId`|
| `facilityType`|String|The type of facility the item represents. Some examples include "campground", "accessPoint", and "naturalFeature"|
| `facilitySubType`|String|If needed, a further categorization of the `facilityType`. Some examples of a "naturalFeature" might include a "lake", "summit" or "waterfall"| 
| `displayName`              | String              | Human‑readable name of the item. |
| `description`       | String              | Optional descriptive text explaining the purpose or operational meaning of the item. |
| `envelope`          | OSGeo   | Bounding box containing 2D spatial geometry, if it exists.  |
| `boundary`|OSGeo|Spatial footprint geometry, if it exists and small enough to be stored in DynamoDB.|
| `boundaryUrl`       | String  | Spatial footprint geometry, if it exists. Stored in S3 with a reference URL. |
|`location`|OSGeo|Geospatial point serving as the location of the facility, used for search relevance, sorting, clustering, and map pin placement|
|`path`|OSGeo| Spatial polyline geometry, if it exists and small enough to be stored in DynamoDB. Usually will refer to a trail or road. |
|`pathUrl`|String| Spatial polyline geometry, if it exists. Stored in S3 with a reference URL.|
|`minMapZoom`|Number|The smallest zoom level (furthest zoomed out) at which the object will render on a map if it is not in focus|
|`maxMapZoom`|Number|The largest zoom level (furthest zoomed in) at which the object will render on a map if it is not in focus|
|`imageUrls`|[String]|Array of urls of images of this data item|
|`timezone`|String|The IANA string timezone of the spatial data item|
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
| `creationDate`|DateTime|Timestamp of when the item was first created|
| `lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|
|`searchTerms`|String|Comma-separated list of terms OpenSearch can use to link text searches to this data item|
|`adminNotes`|String|Administrative notes to describe the data, will never be surfaced to the public|

# Examples

## Bedwell Lake Campground

```json
{
  "pk": "facility::bcparks_1",
  "sk": "campground::1",
  "schema": "facility",
  "globalId": "23ertrg4-t54e-tyhr-ghnj-rer4323e543t",
  "collectionId": "bcparks_1",
  "facilityType": "campground",
  "facilitySubType": "",
  "facilityId": 1,
  "identifier": 1, 
  "displayName": "Bedwell Lake Campground",
  "description": "Main Bedwell Lake campground on the edge of pristine Bedwell Lake. There are ### tentpads at this campground".
  "envelope": {
    "type": "envelope",
    "coordinates": [
      [-125.61, 49.51],
      [-125.60, 49.50]
    ] 
  },
  "boundaryUrl": "s3://...",
  "location": {
    "type": "point",
    "coordinates": [
      -125.592,
      49.490
    ]
  },
  "path": {}, 
  "minMapZoom": 9,
  "maxMapZoom": 19,
  "imageUrls": [
    "https://...",
    "https://..."
  ],
  "timezone": "America/Vancouver",
  "isVisible": true,
  "creationDate": "2026-01-06T15:30:00.000Z",
  "lastUpdated": "2026-01-06T15:30:00.000Z",
  "version": 1,
  "searchTerms": "bedwell lake, baby bedwell lake, strathcona park...",
  "adminNotes": ""
}
```
Location of above data item:

<img width="598" height="408" alt="image" src="https://github.com/user-attachments/assets/bee8f7c7-a2a0-4a41-a016-d256b3cf4ebc" />

## Juan de Fuca Trail
```json
{
  "pk": "facility::bcparks_9398",
  "sk": "trailSegment::1",
  "schema": "facility",
  "globalId": "2342fg4-r4rr-asf4-ytrt-rt345ertae543t",
  "collectionId": "bcparks_1",
  "facilityType": "trailSegment",
  "facilitySubType": "",
  "facilityId": 1,
  "identifier": 1, 
  "displayName": "Juan de Fuca Trail",
  "description": "Coastal Trail on southwest Vancouver Island spanning from China Beach to Botanical Beach".
  "envelope": {
    "type": "envelope",
    "coordinates": [
      [-125.61, 49.51],
      [-125.60, 49.50]
    ] 
  },
  "boundaryUrl": "s3://...",
  "location": {
    "type": "point",
    "coordinates": [
      -124.093,
      48.438
    ]
  },
  "path": {
    "type": "polyline",
    "coordinates": [
      [-124.093, 48.438],
      [-124.092, 48.437],
      [],
    ]
  }, 
  "minMapZoom": 5,
  "maxMapZoom": 20,
  "imageUrls": [
    "https://...",
    "https://..."
  ],
  "timezone": "America/Vancouver",
  "isVisible": true,
  "creationDate": "2026-01-06T15:30:00.000Z",
  "lastUpdated": "2026-01-06T15:30:00.000Z",
  "version": 1,
  "searchTerms": "juan de fuca, china beach, chin beach, bear beach, sombrio beach, botanical beach, payzant...",
  "adminNotes": ""
}
```

# Activities

An activity represents a specific type of experience offered by BC Parks. Activities describe what a visitor can do and are anchored to specific places. They form the core of the intent context in this data model. They have semantic meaning in the generalized experience type they define, and spatial meaning without embedding themselves with spatial data and context.

Activities are defined by
- the type of experience (e.g., day‑use, camping, backcountry, boating), and
- a relationship to a region or location where that experience is offered. 

If more than one activity of the same type is offered within the same collection, they are disambiguated using an atomically incrementing identifier (e.g., 1, 2, 3).

Examples of activity types include:
- Camping (frontcountry, backcountry, group)
- Cabin use (frontcountry, backcountry)
- Day‑use (parking, trail access, picnic shelters)
- Boat launching
- Canoe circuits

Activities are not tied to any legacy BC Parks concept; they are a distinct datatype within this model.

## Relationship to Facilities and Geozones

Activities, facilities and geozones form many‑to‑many relationship. A single facility or geozone may support several activities, and an activity may span multiple facilities and/or geozones. However, every activity must be associated with at least one facility or geozone, since an activity represents an experience that must occur at a physical location.

Activities, facilities and geozones exist at roughly the same level of the data hierarchy, but they represent different user search path
- Geozones answer: "Where do you want to go (roughly)?"
- Facilities answer: “Where do you want to go? (exactly)”
- Activities answer: “What do you want to do? (by looking at ActivityType)”

Users may approach their searches by using either structure:
### Location‑first example
“I want to go to Alouette Lake South Beach.”
→ The facility shows the user which activities are available there (day‑use parking, boat launching).
### Experience‑first example
“I want to go backcountry camping (in Cape Scott or some other refined geospatial region such as the extents of a map on screen)”
→ The activity shows the user which Cape Scott facilities/geozones support backcountry camping.

ActivityTypes (activity property) assist in an even broader search type - they group together similar experiences that transcend locations. A user could ask a broader experience-first question:

### Broad experience-first example
"I want to go backcountry camping (anywhere)"
→ The system could pull a list of activities filtered by activityType = backcountry camping, but this list could be large so query limits should be in effect.

## Role in the Booking Flow
Activities are the primary entry point into the booking system. Once a user selects an activity, the system can guide them to:
- the relevant facilities
- the available products
- the specific dates that activity/product is available (ProductDates)
- the inventory and booking rules

Activities are therefore the bridge between what the user wants to do and the specific reservable offerings (products).

## Example: What an Activity Represents

**Bedwell Lakes Backcountry Camping** is an activity. It carries semantic meaning because it belongs to the broader category of *backcountry camping opportunities*, a type of experience that comes with well-understood assumptions, expectations, and governance rules. However, the activity is not just an instance of that category. It is also **anchored to the Bedwell Lakes Area**, and therefore represents the specific backcountry experience associated with that place. 

This means the activity inherits the overarching themes of *backcountry camping opportunities* but remains its own distinct experience within the BC Parks system. It describes *what the experience is*, not *whether it is currently offered*.

Looking up this activity at different times of year does not affect what a visitor would see. The activity is stable and conceptual. If the visitor wants to know **when** they can take advantage of this experience, they must look deeper into the operational layer (products and productDates). The activity simply answers the question:

**"Are there ever backcountry camping opportunities at Bedwell Lakes?"**

## Spatial Relationships

Activities are partially defined by a relationship to spatial entities (geozones and/or facilities), but do not contain spatial data themselves. This relationship forms part of the bidirectional many-to-many graph outlined in the user's [Discovery Phase](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---2.-Contexts#discovery-phase).

# Properties
Note: The activity configuration file is the authoritative source for the current schema.

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the item. Always begins with `activity::<collectionId>`. Groups all activities within a collection. |
| `sk`                | String              | Sort key uniquely identifying the item within the partition. Typically a combination of `activityType` and `identifier` |
|`schema`|String|Item datatype/schema. Will always be 'activity' for activities|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the activity to its operational collection (e.g., `bcparks_1`). |
| `activityId`|Number| Identifier uniquely distinguishing this particular activity from other activities of the same type within the same collection|
| `identifier`|Number| See `activityId`|
| `activityType`|String|The type of activity the item represents. Some examples include "frontcountryCamp", "backcountryCamp", and "groupCamp"|
| `activitySubType`|String|If needed, a further categorization of the `activityType`. Some examples of a "dayuse" `activitySubType` include "trailUse" or "shelterUse"| 
| `displayName`              | String              | Human‑readable name of the item. |
| `description`       | String              | Optional descriptive text explaining the purpose or operational meaning of the item. |
|`imageUrls`|[String]|Array of urls of images of this data item|
|`timezone`|String|The IANA string timezone of the spatial data item|
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
| `creationDate`|DateTime|Timestamp of when the item was first created|
| `lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|
|`searchTerms`|String|Comma-separated list of terms OpenSearch can use to link text searches to this data item|
|`adminNotes`|String|Administrative notes to describe the data, will never be surfaced to the public|

# Examples

## Bedwell Lake Backcountry Camping
```json
{
  "pk": "activity::bcparks_1",
  "sk": "backcountryCamp::1",
  "schema": "activity",
  "globalId": "a9fds8hya-234d-t543-qw4r-gsodgnsdo",
  "collectionId": "bcparks_1",
  "activityId": 1,
  "identifier": 1,
  "activityType": "backcountryCamp",
  "activitySubType": "",
  "displayName": "Bedwell Lakes Trail",
  "description": "The Bedwell Lake Trail in Strathcona Park offers a stunning, challenging hike through forest to a subalpine plateau with multiple lakes, featuring bridges, stairs, and rooty sections with incredible views of Mount Tom Taylor, making it great for day hikes or backpacking, with an optional, harder extension to Cream Lake. The trail is well-maintained but demanding, requiring good fitness, sturdy footwear, and potentially a high-clearance vehicle for the rough access road. Designated backcountry sites with outhouses and bear caches at Baby Bedwell Lake and Bedwell Lake; wilderness camping near Cream Lake.",
  "imageUrls": [
    "https://...",
    "https://..."
  ],
  "isVisible": true,
  "creationDate": "2026-01-07T15:30:00.000Z",
  "lastUpdated": "2026-01-07T15:30:00.000Z",
  "version": 1,
  "searchTerms": "bedwell lake, baby bedwell lake, strathcona park...",
  "adminNotes": ""
}
```

This activity would relate to a Bedwell Lakes Area geozone, the Bedwell and Baby Bedwell Lakes Campgrounds, and other spatial entities that support the Bedwell Lakes Backcountry Camping experience. 

# Products and ProductDates

A product is a specific, governed instance of an activity. Products are coupled closely with productDates, which resolve how an experience is offered on a specific calendar day. Products act as the *definition* of the offering. ProductDates act as the *execution* of that offering. Although productDates carry the fully resolved governance rules (booking windows, fees, restrictions, reservable times, etc.), Products remain a critical layer of the model. They provide the structure, identity, and administrative control needed to generate and manage productDates at scale.

For each product, at most one productDate can exist for every date that the system must manage. On dates where no productDate exists, the system is unable to allocate products to users. 

In a potential case where the rules of a product must change on a more frequent cadence than daily, consider using multiple products for each change in rules. 

## Products vs. Activities

Activities and Products may appear similar at first glance - they both describe something a visitor can do, but they serve fundamentally different roles in the system. Keeping them separate preserves clarity in the [discovery experience](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---2.-Contexts#discovery-phase), stability in the data model, and flexibility in how offerings evolve over time.

**Activities** describe the place-anchored idea of an experience. They are discoverable at all times, so that site visitors can see the potential experiences that are associated with a specific place, essentially showing 'what the place is known for', even if it is not currently reservable.

**Products** turn the idea of an activity into one or more reservable offerings. They are not always discoverable - typically only when they are being offered - and come complete with the governing rules that enable the site visitor to actually obtain the experience described by the activity. 

If an activity is the 'experience', the product is the 'offering'.

## ProductDates as System Governance Modules

ProductDates are where the system performs the real work of governance. For each date that a product is to be managed in the system, a productDate captures specifically how that management will occur.

Each ProductDate contains:
- one calendar date (and applicable timezone!)
- a fully resolved reservation window
- the resolved change/party rules
- the resolved fee schedule
- the capacity used to generate Inventory
- any other governing rules denormalized to apply to the specific date in question

Because ProductDates are immutable, read‑optimized, and self‑contained, the system can answer operational questions like:
- “Is this reservable on this date?”
- “What rules apply on this date?”
- “How many units remain?”

ProductDates are the authoritative, day‑specific representation of the offering.

## Products as Administrative Management Modules

Even though productDates carry the operational logic, products remain essential for both administrative and public‑facing contexts.

### Public Context

Products define the identity of the offering (public context) and give users meaningful choices such as:
- “Cheakamus - Trail Day Use – Morning Pass”
- “Cheakamus - Trail Day Use – Afternoon Pass”

Products also provide stable groupings following search and discovery. Users search for experiences, which are reconciled into offerings by products.
Products allow the system to answer questions like:
- “What day‑use options currently exist at Cheakamus and are available to reserve?”
- “What backcountry camping experiences are currently available in Cape Scott?”

Products group productDates into meaningful offerings that users can understand. Without products, the system would have to expose hundreds of individual productDates with no grouping or identity. Products allow the public interface to show offerings, not raw dates.

### Administrative Context

Products also define the template used to generate productDates (administrative context). Administrators can use products to
- set default policies
- define the date range for the season
- define the time windows (AM/PM, nightly, hourly)
- define the metadata and naming
- regenerate productDates for new seasons
- apply rule changes to future dates

## Why the System Needs Both
- ProductDates are the operational backbone of the system. They contain the fully resolved rules, policies, and temporal logic that govern each day.
- Products are the structural and semantic backbone of the system. They define the offering, group ProductDates, support search, and enable administrators to manage rules and seasons efficiently.

Together, they form a clean separation between:
- what the offering is (Product)
- when it exists and how it behaves on a granular time scale (ProductDate)

This separation keeps the model scalable, maintainable, and intuitive for both users and administrators.

# Properties

See config.

## Products

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the item. Always begins with `product::<collectionId>::<activityType>::<activityId>`. Groups all products within activity. |
| `sk`                | String              | Sort key uniquely identifying the item within the partition. Typically just '<productId>::base' |
|`schema`|String|Item datatype/schema. Will always be 'product' for products|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the facility to its operational collection (e.g., `bcparks_1`). |
| `productId`|Number| Identifier uniquely distinguishing this particular product from other products associated with the parent activity|
| `identifier`|Number| See `productId`|
| `activityId`|Number| Identifier uniquely distinguishing this particular product from other products associated with the parent activity|
| `activityType`|String|The type of activity the item represents. See Activity -> Properties -> `activityType`|
| `activitySubType`|String|If needed, a further categorization of the `activityType`. Activity -> Properties -> `activitySubType`| 
| `displayName`              | String              | Human‑readable name of the item. |
| `description`       | String              | Optional descriptive text explaining the purpose or operational meaning of the item. |
| `rangeStart`|Date|First date in the range of dates this product enables. Can be useful in queries: 'Show me only products that have context after this date'.|
|`rangeEnd`|Date|Last date in the range of dates this product enables. Can be useful in queries: 'Show me only products that have context before this date'.|
|`timezone`|String|IANA timezone string that the product follows (may not be the same as the spatial data to which it applies!)|
|`minStay`|TemporalDuration|The minimum length of time the user must reserve|
|`maxStay`|TemporalDuration|The maximum length of time the user can reserve|
|`assets`|[AssetList](#assetlist)|List linking the assets governed by this product date and the base capacity per day|
|`isReservable`|Boolean|Indicates whether the product is currently reservable. If false, the product is visible but not reservable|
|`isChangeable`|Boolean|Indicates generally whether reservations are changeable|
|`isCancellable`|Boolean|Indicates generally whether reservations are cancellable| 
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
| `creationDate`|DateTime|Timestamp of when the item was first created|
| `lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|

## ProductDates

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the item. Always begins with `product::<collectionId>::<activityType>::<activityId>`. Groups all products within activity. Note that this is the same `pk` as products.|
| `sk`                | String              | Sort key uniquely identifying the item within the partition. Typically just '<productId>::<date>' |
|`schema`|String|Item datatype/schema. Will always be 'productDate' for productDates|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the facility to its operational collection (e.g., `bcparks_1`). |
| `productId`|Number| Identifier uniquely distinguishing this particular product from other products associated with the parent activity|
| `activityId`|Number| Identifier uniquely distinguishing this particular product from other products associated with the parent activity|
| `activityType`|String|The type of activity the item represents. See Activity -> Properties -> `activityType`|
| `activitySubType`|String|If needed, a further categorization of the `activityType`. Activity -> Properties -> `activitySubType`| 
|`date`|Date|The calendar date to which this productDate applies|
|`capacity`|Number|Number of total inventory items for this productDate|
|`availability`|Number|Number of related inventory items still available for this productDate (not held/cla|
|`minStay`|TemporalDuration|The minimum length of time the user must reserve if the reservation includes this productDate|
|`maxStay`|TemporalDuration|The maximum length of time the user can reserve if the reservation includes this productDate|
|`temporalRules`| [TemporalRules](#temporalrules) |A list of resolved timestamps capturing when certain behaviours take effect|
|`financialRules`| [FinancialRules](#financialrules) |A list of financial behaviours that apply to the productDate|
|`partyRules`| [PartyRules](#partyrules) |A list of party behaviours that apply to the productDate|
|`isReservable`|Boolean|Indicates whether the productDate is currently reservable. If false, the productDate is visible but not reservable| 
|`isChangeable`|Boolean|Indicates whether reservations for inventory related to the productDate are changeable|
|`isCancellable`|Boolean|Indicates whether reservations for inventory related to the productDate are cancellable|
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
|`timezone`|String|IANA timezone string that the productDate follows (may not be the same as the spatial data to which it applies!)|
| `creationDate`|DateTime|Timestamp of when the item was first created|
| `lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|

## AssetList

An array of assets and their default quantity per day.

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`asset`|PrimaryKey|A link to the asset in question|
|`defaultCapacity`|Number|The number of this kind of asset to make available per day by default|

Example 1: Trail Passes - 200 trail passes are offered per day for the same trail

```json
"assetList": [
  {
    "asset": {
      "pk": "asset::bcparks_1",
      "sk": "trailPass::1",
    },
    "defaultCapacity": 200
  }
]
```

Example 2: A campground with 3 individual campsites
```json
"assetList": [
  {
    "asset": {
      "pk": "asset::bcparks_1",
      "sk": "campsite::1",
    },
    "defaultCapacity": 1
  },
  {
    "asset": {
      "pk": "asset::bcparks_1",
      "sk": "campsite::2",
    },
    "defaultCapacity": 1
  },
  {
    "asset": {
      "pk": "asset::bcparks_1",
      "sk": "campsite::3",
    },
    "defaultCapacity": 1
  },
]
```


## TemporalRules

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`visibleAfter`|DateTime|The earliest possible datetime after which the item is queryable|
|`visibleUntil`|DateTime|The latest possible datetime before which the item is queryable|
|`reservableAfter`|DateTime|The earliest possible datetime after which the item is reservable|
|`reservableUntil`|DateTime|The latest possible datetime before which the item is reservable|
|`changeableUntil`|DateTime|The latest possible datetime before which the item is changeable|
|`cancellableUntil`|DateTime|The latest possible datetime before which the item is cancellable|
|`checkInAfter`|DateTime|The earliest possible datetime the user can arrive for the experience|
|`checkOutBefore`|DateTime|The latest possible datetime before which the user must depart from the experience|
|`noShowAfter`|DateTime|The earliest possible datetime that a user will be considered a 'no-show' if they have not checked in for their experience|

## PartyRules
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`categories`|[PartyCategory]|List of party categories|
|`validCompositions`|[PartyComposition]|Some offerings allow for specific combinations of categories. These combinations can be listed here.|
|`globalRules`|CategoryRules|Rules that apply to all categories|

## PartyCategory
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`categoryId`|String|Category identification, scoped to the product. eg: `adults`|
|`label`|String|Human readible category label - will be used to label fields in front ends. eg 'Number of Adults'|
|`rules`|[CategoryRules]|Rules that apply specifically to this category.|

## CategoryRules
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`maxAge`|Number|Maximum age of party members in this category|
|`minAge`|Number|Minimum age of party members in this category|
|`maxNumber`|Number|Maximum allowable number of party members of this category|
|`minNumber`|Number|Minimum allowable number of party members of this category|

## PartyComposition
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`<categoryId>`|Number|Number of items belonging to categoryId.|

Example of PartyComposition
```json
"allValidCompositions": [
  {
    "adult": 4,
    "child": 0,
  },
  {
    "adult": 3,
    "child": 2,
  },
  {
    "adult": 2,
    "child": 3,
  },
]
```
# Inventory

Inventory represents the most granular, indivisible unit of an offering.

It is the smallest piece of availability that can be claimed by exactly one user at a time. Once an inventory unit is claimed, it cannot be claimed by anyone else for the same date.

Inventory always corresponds to:
- a specific offering (what the user gets), and
- a specific date (when the user gets it).

This makes inventory the foundation of the reservation system’s concurrency model.

### Basic Example of Inventory
A single tentpad for a single night is one inventory item:
- Tentpad #43 at Rathtrevor Beach on 2024‑08‑15

If a user claims this inventory item:
- no other user can claim Tentpad #43 on that date
- Tentpad #43 may still be available on other dates
- other tentpads may still be available on the same date

Each date and each asset represents a distinct inventory unit.

### Multiple Asset Example of Inventory
If a user books Tentpad #43 for three nights:
- 2024‑08‑15
- 2024‑08‑16
- 2024‑08‑17
They have claimed 3 inventory items (one per night), even though it is a single booking.

If a user books three different tentpads on the same night:
- Tentpad #43
- Tentpad #44
- Tentpad #45
They have also claimed 3 inventory items, but these represent different assets on the same date.

## Types of Inventory

Inventory comes in two forms: *fixed* and *flex*.

The distinction determines how the system allocates inventory across multi-day stays.

### Fixed Inventory

Fixed inventory refers to inventory tied to a specific [physical asset](#assets) that must remain consistent across all dates of a user's stay.

Examples:
- a specific campsite
- a specific cabin
- a specific parking stall (if assigned parking)

For fixed inventory:
- the system must allocate the *same asset* for the entire duration of the booking.
- availability must be checked across all dates for that specific asset
- even if a campground has availability on all dates, the booking fails if *no single asset* is available for the entire stay

This matches user expectations: campers do not want to switch campsites mid-stay.

<img width="821" height="1019" alt="fixed_inventory" src="https://github.com/user-attachments/assets/c014ec03-f8ff-44f2-abf5-088a0dcf4d66" />

### Flex inventory

Flex inventory refers to inventory that is not tied to a specific asset. The system only needs to ensure that *any asset* (capacity) exists on each date of the user's stay.

#### Trail Day Use Example
* a trail has a capacity limit (e.g., 200 people per day).
* users claim capacity units, not specific assets.
* if a user wants to visit for three days, the system only needs to check that capacity exists on each day.

A unit of capacity still counts as an [asset](#asset), but a flexible, non-physical asset that is governed by less-stringent allocation rules than fixed assets. A single asset item capturing a unit of capacity may be stored in the database and used as a template from which to generate inventory. 

<img width="721" height="791" alt="flex_inventory" src="https://github.com/user-attachments/assets/92b953ea-4697-48e0-bec3-0c5918a14436" />

#### Backcountry Reservations Example
A counterintuitive, but important case:
* Backcountry reservations allocate tentpads for campers, but importantly, do NOT assign specific tentpads to specific campers.
* Users are guaranteed *a* tentpad, but not a specific one.
* The daily capacity of a backcountry reservation offering equals the number of reservable tentpad assets at that location.
* Users can stay multiple nights without being assigned to the same tentpad each night YET will not have to switch tentpads mid stay. 

If the system manages capacity the same way trail capacity is managed, then the system only needs to check that capacity exists on each date of stay. If a camper makes a reservation for three nights and the system determines there is capacity on all dates, the camper can pick ANY empty tentpad on their date of arrival and will not have to move for the duration of their stay. 

<img width="821" height="754" alt="backcountry_reservation_case" src="https://github.com/user-attachments/assets/3a44edd2-709a-4bc6-b740-504983d9d2f5" />

## Inventory Lifecycle

Inventory is the most granular unit of an offering, and therefore provides the clearest, most accurate representation of its *availability*. Any availability check, whether for a single date or an entire season, ultimately depends on the state of the underlying inventory. But before the system can report availability, the inventory must already exist. This raises an important question: when and how does inventory come into existence?

Products and ProductDates, configured by system administrators, define the operational scaffolding from which inventory is generated. Administrators determine how far into the future they want the system to support bookings, configure the product accordingly, and then run a generation script that seeds inventory for that window.

Ideally, this generation occurs well before the public begins browsing or reserving. Without pre‑seeded inventory, the system has nothing to allocate, and users may encounter gaps or degraded functionality.

However, generating too far into the future introduces its own risks. The farther ahead inventory is created, the more likely it is that operational details will change, requiring reconfiguration and reseeding. This can be complex and costly, especially if the product is already active and has existing bookings.

Products should also define sensible default behaviours for cases where the system cannot locate related inventory, ensuring predictable and user‑friendly outcomes.

Inventory acts as the allocation state machine for the system. The states that inventory can occupy are:

- [Seeding](#seeding)
- [Discovery & Alignment](#discovery-and-alignment)
- [Commitment](#commitment)
- [Retirement](#retirement)

Inventory cannot occupy more than one of these states at once, and has very strict transition options between states. 

<img width="952" height="355" alt="inventory-life-cycle" src="https://github.com/user-attachments/assets/804fc08c-1e47-4b87-b7b4-31524440913d" />

### Seeding

Inventory is generated from Product & ProductDate rules. This is where the system answers:

- Does inventory exist on this date?
- How many units of inventory exist?
- What type of inventory is it (fixed/flex)?
- What are its governing rules?
- What its its availability window? Reservability window? Other temporal windows?

Key characteristics of the **seeding** stage are:

- Inventory is *not yet discoverable*
- Inventory is *not yet claimable*
- Inventory is *purely structural*

Seeding adds Inventory to the database.

### Discovery and Alignment

Inventory exists as an *availability state machine*. This is where:

- Users can search for Inventory
- Users can see Inventory in search results (if discovery rules allow)
- Users can attempt to claim it
- Users can hold/softlock the inventory

Key characteristics of the **discovery and alignment** stage are:

- Inventory is *discoverable*
- Inventory is *claimable*
- Holds can be placed on *inventory*
- Claims are not *finalized*

### Commitment

Inventory has been claimed and transactions have been completed. The inventory is now part of a complete booking. This is where:

- Inventory is no longer available
- The booking owns the inventory, and the user owns the booking
- Inventory will remain part of the booking forever unless it is returned.

Key characteristics of the **commitment** stage are:

- Inventory *cannot* be reallocated from this stage
- The user is the only entity that can remove inventory from this stage
- Inventory is not discoverable or claimable
- Inventory is not subject to any reseeding logic if the underlying policies change.

Inventory has now become a binding element of the transaction, and cannot be changed by the system.

### Retirement

Inventory is no longer useable, allocatable, or discoverable. This is the terminal stage of the lifecycle, and it is where:

- The inventory service date has passed
- The governing rules no longer allow this inventory to exist
- A reseed invalidated the inventory
- Inventory was returned after a reseed and cannot return to the discovery and alignment stage.
- Inventory can never be removed from this stage.

Key characteristics of the **Retirement** stage are:

- Inventory cannot be discovered, reallocated, or claimed
- Inventory is immutable in this stage
- Inventory is retained for audit/history

### Reseeding

Sometimes the governing structure of a Product changes after Inventory has been initially seeded. When this happens, existing product inventory in the **Discovery and Alignment** stage moves directly to **Retirement**, and reseed should occur to replenish the database with the correct inventory. This keeps inventory immutable and is a safe and predictable mechanism to enable governance changes.

Held inventory that has not been finalized in a transaction is still part of the discovery and alignment stage and therefore subject to being invalidated while in someone's cart if the underlying policies change during the users checkout.

### Returns/Cancellations

In the event a user wants to return inventory they have committed to, the system will have to validate whether or not a return is allowed. If it is allowed, inventory should move from the **Commitment** stage back to the **Discovery and Alignment** stage. However, the inventory being returned must have been created as part of the same seeding process that created all the inventory currently in the Discovery and Alignment stage. If a reseed occurred while the inventory was in the Commitment stage, it cannot be guaranteed that the inventory is still valid, and it must go straight to **Retirement**. Only if no reseeding occurred may inventory return to the Discovery and Alignment stage. 

## Present vs Available

Inventory has two distinct qualities: **presence** and **availability**.
- **Presence** means the inventory exists in the system. Pre‑seeding brings inventory into existence and makes it “present.”
- **Availability** means the inventory can be claimed by a user.

These concepts are related but not interchangeable:
- Inventory can only be available if it is also present.
- Inventory can be present but unavailable, such as when:
   - The parent park or product is closed
   - All capacity is already claimed
   - The reservation window is not open (too early or too late)
   - A temporary hold prevents immediate allocation
- When inventory is both present and available, a user may claim it.

This distinction allows the system to differentiate between “this inventory exists but cannot be booked” and “this inventory does not exist at all.”

## Infinite Inventory
Some operational scenarios involve effectively infinite capacity. For example, certain backcountry registration products, such as Cape Scott, do not enforce a hard capacity limit.

To support these cases without breaking the standard presence/availability model, the system seeds a **single inventory item per ProductDate**. When users make bookings, their records reference this inventory item, but the item itself never transitions to an unavailable state. No write operation consumes or locks the inventory.

This approach ensures that infinite‑capacity products behave consistently with finite ones, while maintaining fast reads and avoiding unnecessary concurrency logic.

## Summary
Inventory is the atomic unit of availability in the system.
It ensures that:
- fixed assets remain consistent across multi‑day stays
- flex assets can be allocated dynamically
- concurrency is handled safely and efficiently
- ProductDates can be fulfilled without hot‑item contention

Inventory is where the system enforces the rule:

> “Only one user can claim this unit of availability on this date.”

# Assets

Assets represent persistent, non-temporal physical or conceptual objects that can eventually become [inventory](#inventory) when paired with a product/productDate. They are the "things" BC Parks manages that exist independently of time. They have spatial context as they are operationally tied to one place - a facility. 

An asset
* always exists
* does not change based on time (daily, seasonally, annually, etc)
* is NOT reservable on its own
* belongs to a parent facility
* becomes reservable only when paired with a product that makes it available on specific dates.

Assets are the foundation for *fixed inventory* (physical assets like specific tentpads) and the conceptual anchor for *flex inventory* (conceptual assets like trail capacity).

## Assets vs Inventory
*Asset* = the persistent object
*Inventory* = the asset *on a specific date*

Example:
- *Asset*: Tentpad #43 at Rathtrevor Beach
- *Inventory*: Tentpad #43 on 2024‑08‑15

The tentpad exists all year, but it only becomes reservable as inventory when a product defines
- when it is available
- how it is governed
- how many exist (in flex asset cases)

The separation keeps the system clean: assets define *what exists*, while products/productDates and inventory define *when it is reservable* and *how it behaves*.

Assets allow the system to:
- represent physical infrastructure (campsites, cabins, parking stalls)
- represent conceptual capacity (trail day‑use slots, backcountry tentpad counts)
- attach metadata (location, images, amenities)
- supplement map rendering
- supplement search and discovery
- support future features like asset‑level analytics or maintenance tracking

Assets are not created or destroyed seasonally — they persist even when the experience is closed or otherwise unavailable.

## Example: Turning an asset into inventory
A tentpad exists year‑round, but the campground is only open May–September.
- Asset: Tentpad #43
- Product: “Rathtrevor Beach Camping – Regular Site”
- ProductDate: All dates from May 1 to September 30
- Inventory: Tentpad #43 on each of those dates

The Product is what “activates” the asset for a specific season.

# Properties

## Assets

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the item. Always begins with `asset::<collectionId>::<facilityType>::<facilityId>`. Groups all assets that belong to a facility. |
| `sk`                | String              | Sort key uniquely identifying the item within the partition. Typically just `<assetType>::<assetId>` |
|`schema`|String|Item datatype/schema. Will always be 'product' for products|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the asset to its operational collection (e.g., `bcparks_1`). |
| `facilityType`|String| Parent `facilityType`|
|`facilitySubType`|String| Parent `facilitySubType`, if available|
|`facilityId`|String| Parent `facilityId`|
|`assetType`|String| Type of asset|
|`assetId`|String|Identifier uniquely distinguishing this particular asset from other assets of the same type within the same partition|
| `identifier`|Number| See `assetId`|
| `displayName`              | String              | Human‑readable name of the item. |
| `description`       | String              | Optional descriptive text explaining the purpose or operational meaning of the item. |
|`location`|OSGeo| Asset geospatial centroid|
|`minMapZoom`|Number|The smallest zoom level (furthest zoomed out) at which the object will render on a map if it is not in focus|
|`maxMapZoom`|Number|The largest zoom level (furthest zoomed in) at which the object will render on a map if it is not in focus|
|`imageUrls`|[String]|Array of urls of images of this data item|
|`gsipk`|String|GSIPK - for assets, this is the `pk` of the parent facility|
|`gsisk`|String|GSISK - for assets, this is the `sk` of the parent facility|
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
|`creationDate`|DateTime|Timestamp of when the item was first created|
|`lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|
|`searchTerms|String|Comma-separated list of terms OpenSearch can use to link text searches to this data item|
|`adminNotes`|String|Administrative notes to describe the data, will never be surfaced to the public|

Assets may have many properties unique to their `assetType`. Some examples follow for a campsite `assetType`:

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`assetGroupIds`|[String]|Future consideration, if assets need further grouping mechanisms beyond what their parent facility and collection allow for|
|`siteNumber`|Number|The number of the campsite in the campground|
|`siteType`|String|Type of campsite, if differentiation is useful. Examples: "regular", "walk-in", "rv"...|
|`hasSani`|Boolean|Whether or not the site has a sanitary hookup|
|`hasElec`|Boolean|Whether or not the site has an electrical hookup|
|`onCampgroundPerimeter`|Boolean|Whether or not the campsite is on the edge of the campground (typically more popular)|
|`onShoreline`|Boolean|Whether or not the campsite is on the edge of a lake, river, the ocean, etc.|
|`metersToPotWater`|Number|Distance in meters to nearest source of potable water|
|`metersToToilet`|Number|Distance in meters to the nearest toilet|
|`metersToShower`|Number|Distance in meters to the nearest shower|
|`area`|Number|Square meterage of the site|

... and many more properties. These can be useful to help users narrow down exactly what they are looking for once they select a campground.

# Policies

Policies define the rules that govern how reservations behave across the entire system.

They describe:
- when users can make reservations
- how users can modify or cancel existing reservations
- who can participate in the experience they are reserving
- what they will be charged for the experience

Policies are reusable, versioned rulesets that allow BC Parks to manage complex governance without duplicating logic across thousands of products and productDates.

Although each policy type focuses on a different aspect of reservation behaviour, they all share a common structure and lifecycle:
- They are reusable - a single policy can apply to many products.
- They are versioned - once they are referenced to make bookings, they are immutable to that booking
- They are resolved into productDates - all policy logic is denormalized into each productDate for fast, predictable evaluation.
- They support granular behaviour - products can specify alternate policies for specific dates or seasons.

Policies allow the system to express governance rules in a consistent, maintainable way. Without policies, each product would need to embed its own governance rules, leading to duplication, drift, and inconsistent behaviour. By centralizing policy rules into policy objects:
- BC Parks can update rules in one place.
- Products remain lightweight and focused on describing the offering.
- ProductDates can be generated with fully resolved, immutable governance rules, and regenerated easily if necessary.
- Bookings retain the exact rules that applied at the time of purchase. 

Policies are the backbone of the system's governance model.

## Policy Design Philosophy

The policy language is intentionally small, compositional, and domain‑aligned. Its purpose is not to become a general‑purpose programming language, but to provide a precise, deterministic vocabulary for expressing reservation rules, fee logic, and operational constraints. Every primitive exists to make real policies easier to express, easier to audit, and harder to misinterpret.

The following principles guide the design of the DSL:

### Minimalism over expressiveness

The language includes only the primitives required to model real reservation policies. Features that add conceptual weight without solving a domain problem are excluded. 

### Compositional building blocks

Policies are comprised of primitives. Each primitive is small and focused. More complex rules emerge by composing primitives rather than introducing special‑case operators or nested logic structures.

### Determinism and auditability

Every expression must evaluate deterministically. There are no side effects, no hidden state, and no ambiguous operators.

###  Future‑proof, but not speculative

New primitives are added only when a real policy requires them. The language evolves in response to operational needs, not hypothetical scenarios.

## Shared Policy Concepts
Every policy has:
- a policy type (booking, change, party, fee)
- a policyId (the logical identifier)
- a policyIdVersion (the version number)
- a displayName and description
- metadata such as creation and update timestamps

This ensures policies are easy to reference, audit, and evolve.

Policies are never edited in place. Instead:
- A new version is created when rules change.
- Products can preconfigured to always use the latest policy version, or lock in a specific version.
- Existing bookings retain the old version.

This protects users from retroactive rule changes and provides a clear audit trail.

All policy types share a common evaluation pattern:
- Time based rules can be anchored to fixed times or can be dependent on anchors defined at reservation time, like user-selected arrival and depature dates
- Time‑based rules anchor to local park time, not UTC.
- All calculations - time-based, money-based, or otherwise, must be deterministic.
- Overrides are applied before denormalization, ensuring ProductDates are immutable.

This makes runtime evaluation simple and predictable.

## Policy Primitives
Policies are comprised of primitives to break down complex rulesets into more simple, deterministic building blocks. View primitives [here](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---8.-Policies---1.-Primitives).

# Policy Types
The system defines these core policy types:
- [Booking Policy](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---8.-Policies---2.-Booking-Policies) — when users can book,  and how stays are structured
- [Party Policy](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---8.-Policies---3.-Party-Policies) — who can participate and how groups are structured
- [Fee Policy](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---8.-Policies---4.-Fee-Policies) — what users pay and how charges are calculated

# Policy Primitives
Policy primitives are the fundamental building blocks used to define all reservation governance in the system. While the system exposes high-level [policy types](#policy-types), each of these types is ultimately composed from a shared set of primitives. These primitives provide consistent vocabulary for expressing rules, ensure predictable, deterministic behaviour across products, and make the policy layer extensible as new reservation models are introduced.

Understanding these primitives is essential for understanding how policies work, how overrides behave, and how ProductDates are generated.

All policies are composed from these primitives:
- [Temporal Window Primitive](#temporal-window-primitive) — define when an action is allowed
- [Temporal Anchor Primitive](#temporal-anchor-primitive) — define what point in time rules are relative to
- [Temporal Duration Primitive](#temporal-duration-primitive) — define how long something must or may last
- [Interval Primitive](#interval-primitive) — define groups of dates that behave as a unit
- [Arithmetic Primitive](#arithmetic-primitive) — A linear arithmetic expression that determines numerical results, evaluated left-to-right
- [Comparison Primitive)(#comparison-primitive) - Compares two arithmetic primitives using a comparison operator
- [Eligibility Primitive](#eligibility-primitive) — Uses comparison primitives to chain boolean results and drive if/then logic
- [Reference Primitive](#reference-primitive) - a named, pre-computed or derived value that is evaluated once and stored in booking context so other primitives can reference it 

Each primitive is small and self‑contained, but together they can express the full complexity of reservation governance.

## Temporal Anchor Primitive

The date or timestamp that temporal calculations can use as reference points.

Examples:
- Arrival Date
- Departure Date
- Reservation Date
- Fixed calendar datetimes (e.g., “Jan 17 at 08:00”)

Anchors should resolve to either a calendar date (YYYY-MM-DD) or a single ISO 8601 timestamp (when supplied a time-of-day offset and  combined with the appropriate timezone). They ensure that booking windows, change windows, and fee calculations behave consistently—even across daylight savings transitions.

### Evaluation procedure
1. Resolve the initial calendar date

The anchor begins by looking at the `anchorRef` property. This must reference a temporal anchor from the `refStore`. The `anchorRef` resolves to a calendar date. If the reference is a timestamp, the calendar date is chopped from the timestamp:

> `2026-01-27T14:58:03-08:00` becomes 2026-01-27

If `anchorRef` cannot be resolved because the value in `refStore` does not exist, the resolution is skipped (see [reference primitive dependency loops](#reference-primitive).

If there are no other fields in the anchor, the anchor is resolved as a calendar date and stored.

2. Apply the duration in the temporal direction

If the anchor contains a `duration` and a `direction`, apply the duration to the `initialDate` in the temporal direction of `direction`. The result is a calendar date.

If there is no `timeOfDay` field in the anchor, the anchor is resolved as calendar date and stored.

3. Apply time of day offset

If the anchor contains a `timeOfDay` field, apply the time of day offset to the running calculated date (this may be from step 1, or step 2 if there was a duration applied).The result is an ISO 8601 timestamp, with the timezone set to whatever the policy's `timezone` is.

The anchor is resolved as an ISO 8601 timestamp and stored.

The order of operations is important when calculating temporal windows, so as to make the result deterministic.

This order is crucial to avoid temporal nondeterminism:
- Applying time-of-day calculation before duration math can cause the result to shift by 1 hour over daylight savings transitions.
- Performing duration math in UTC may not respect daylight savings transitions in certain timezones. 
- All calculations must occur in the same timezone.

### Temporal Anchor
Property|Type|Description  
-- | -- |  --
`anchorRef`| String| The id of the reference point used for time calculations. Determines how windows and durations are interpreted.| 
`useAnchorTime`|Boolean|If true, chop `anchorRef` time of day before evaluation, and reapply after. Defaults to '00:00:00'|
`duration`|TemporalDuration|The duration to apply to the `initialDate` to get `initialDateTime`|
`timeOfDay`|Time| Time-of-day offset applied to the calendar date to get a  timestamp. Overrides `useAnchorTime`|

### Time
```js
TimeOfDay = {
  "hour": number,      // hour of day (0-23)
  "minute?:" number,   // minute of hour (0-59)
  "second?:" number    // second of minute (0-59)
}
```


```js
// Below are some possible ReferencePrimitive points for `anchorRrf`.
TemporalAnchorEnum: {
   "anchors.arrivalDate",         // The date of visitor arrival
   "anchors.departureDate",       // The date of visitor departure
   "anchors.reservationDate",     // The date the reservation is made
   "anchors.rangeStart",          // Product's `rangeStart` value
   "anchors.rangeEnd",            // Product's `rangeEnd` value
}
```

Example: 
```json
"temporalAnchor": {
   "anchorRef": 'arrivalDate',
   "timeOfDay": {
      "hour": 7
   }
}
```

## Temporal Duration Primitive

The length of time of an event.

Examples:
- Minimum/maximum stay length
- Length of a rolling reservation window (4 months in advance, two days in advance)
- Minimum notice before arrival
- Penalty windows (“changes within 48 hours incur a fee”)

Duration rules allow the system to express constraints that depend on how long something lasts, not just when it occurs.

Schema
```js
TemporalDuration {
  direction: string  // "before | after"
  // At least one field must be present.
  years?: number;    // integer ≥ 0
  months?: number;   // integer ≥ 0
  weeks?: number;    // integer ≥ 0
  days?: number;     // integer ≥ 0
  hours?: number;    // integer ≥ 0
  minutes?: number;  // integer ≥ 0
  seconds?: number;  // integer ≥ 0
}
```
- All fields are optional, but at least one must be provided (`direction` exempt).
- All values must be non‑negative integers.
- Durations are not normalized (e.g., { months: 4 } stays as 4 months, not 120 days).

Example:
```json
"temporalDuration": {
  "months": 4
}
```
## Temporal Window Primitive

When an action is allowed or disallowed. They are typically comprised of a pair of temporal anchor primitives, one for 'open', the other for 'close'.

Examples:
- When reservations open and close
- When changes/cancellations are permitted
- When peak pricing or discounts apply

Window rules give the system deterministic control over time‑bounded actions.

```js
TemporalWindow {
  id: String                 // Identifier
  label: String              // Human-readable label
  open: TemporalAnchor;      // opening time boundary
  close: TemporalAnchor;     // closing time boundary
}
```

Example: This TemporalWindow describes a time block from 7am on the day four months before the arrival date, to 11:59pm on the arrival date itself.
```json
"temporalWindow": [
  "id": "discoverabilityWindow",
  "label": "Discoverability Window",
  "open": {
    "anchorRef": "arrivalDate",
    "duration": { "months": 4, "direction": "before" },
    "timeOfDay": { "hour": 7 }
  },
  "close": {
    "anchorRef": "arrivalDate",
    "timeOfDay": { "hour": 23, "minute": 59 }
  }
}
```


## Interval Primitive

Groups of dates that behave as a unit.

Examples:
- Holiday weekend minimum‑stay requirements

Intervals allow the system to express rules like “if you book any date in this block, you must book all days in the block.”

Note that similar rules like "minimum 3 nights stay" can be stored as `minStay` in a booking policy, and do not necessarily enforce the same intent. A `minStay` of 3 on long weekend nights does not force visitors to book specific days, only that their stay must be at least 3 days long. 

Schema:
```js
Interval {
  label: string                // Label of the interval (identifying what it applies to)
  description: string          // Description of the interval (describing what it applies to)
  dates: LocalDate[];          // required — list of ISO dates (YYYY-MM-DD)
}
```
Example: Special event pricing applies only if the entire stay covers July 1–3.
```json
"interval": {
  "dates": [
    "2025-07-01",
    "2025-07-02",
    "2025-07-03"
  ],
  "requireAllDates": true,
  "blockActions": false
}
```

## Arithmetic Primitive

A linear sequence of numerical operands and operators evaluated left-to-right. They are structured as array with an odd number of indices. Each odd numbered index is an [operand](#operands) and each even-numbered index is an [operator](#operators). Starting from the first operand, each pair of following `[operator, operand]` is applied in order until the array has been traversed, resolving in a final number. 

### Operand

An operand may be a constant numerical value, or a value taken from `evaluationContext` that resolves to a number, or a nested ArithmeticPrimitive expression that resolves to number.

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`type`|String|`constant`, `field`, `expression`|
|`value`|Any|A constant numerical value, or the name of the field to resolve, or another ArithmeticPrimitive|

### Arithmetic Operator
```js
ArithmeticOperators = [
  add,                     // add
  sub,                     // subtract
  mul,                     // multiply
  div,                     // divide
]
```

```js
number = [ operand, operator, operand, operator, operand, ...]
```

## Comparison Primitive

A comparator that compares two arithmetic primitives. It is comprised of a left-hand-side operand, a comparison operator, and a right-hand-side operand. Evalutates to a boolean.

### Comparison
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`lhs`|ArithmeticPrimitive|An arithmetic primitive|
|`op`|ComparisonOperator|A comparison operator|
|`rhs`|ArithmeticPrimitive|An arithmetic primitive|

### Comparison Operator
```js
comparisonOperators = [
 "eq",             // equal
 "neq",            // not equal
 "lt",             // less than
 "lte",            // less than or equal
 "gt",             // greater than
 "gte",            // greater than or equal
]
```

## Eligibility Primitive

A simple conditional structure comprised of comparison primitives. It contains an `if` statement and a `then` statement. Evaluates to a boolean. 

Eligibility primitives support the following logical evaluation:

> if X is TRUE, then Y MUST also be TRUE, else the evaluation fails and the expression is FALSE.
> if X is FALSE, then the expression is never evaluated.

### Eligibility
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Expression identifier|
|`label`|String|Human readable label of the expression|
|`failMsg`|String|A helpful message to display in the event the expression fails|
|`if`|[ComparisonPrimitive]|An array of comparison primitives|
|`then`|[ComparisonPrimitive]|An array of comparison primitives|

### If Statement

A logical statement comprised of an array of comparison primitives and chained by a logical AND. Every comparison primitive must evaluate to TRUE for the if statement to pass and the `then` statement to be evaluated. An empty array automatically evaluates to TRUE.

### Then Statement

A logical statement comprised of an array of comparison primitives and chained by a logical AND. Every comparison primitive must evaluate to TRUE for the then statement to pass and for the eligibility primitive to resolve to TRUE.

## Reference Primitive

A reference primitive is a lightweight lookup that retrieves the value of a previously defined fact from the evaluation context so other primitives can use it without recomputing anything.

### Reference
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Reference identifier|
|`label`|String|Human readable label of the reference|
|`type`|String|Reference data type|
|`value`|Any|The value of the reference|

During booking evaluation, reference primitives are recorded in a lookup store called `refStore`. This way, they can be made available for other primitives, even across policies, so the whole booking maintains the same context.

The `refStore` is populated in the order that references are made available. Some are directly available at the beginning of a booking evaluation stage, others are derived/evaluated and available at the end of that stage. Each stage should have access to the references resolved in the preceding stages. The approximate ordering of stages follows:

1. User refs: information related to the user making the booking 
2. Inventory: information related to the inventory the user has selected for the booking
3. Anchors: temporal anchors that are inherently defined by the inventory selected (`arrivalDate`, `departureDate`, etc)
4. Windows: temporal windows that are derived from the previously calculated anchors.
5. Dependency Loop: Some temporal anchors & windows are derived from others. This stage loops through unresolved windows and anchors and resolves dependent ones. The looping stops when all dependencies have been resolved, or nothing new is evaluated during the loop.
6. PartyCategories: Counts of people and equipment classes defined by the party policy and provided by the user when they declare their party breakdown
7. PartyGroups: Aggregates of party counts defined by the party policy
8. Fees: Fee schedule defined in the fee policy

### RefStore
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`user`|[ReferencePrimitive]|Reference primitives related to the user making the booking|
|`inventory`|[ReferencePrimitive]|Reference primitives related to the booking inventory|
|`anchors`|[ReferencePrimitive]|Reference primitives that are temporal anchors (ISO 8601 timestamps)|
|`windows`|[ReferencePrimitive]|Reference primitives that are temporal windows (contain open and close ISO 8601 timestamps)|
|`partyCategories`|[ReferencePrimitive]|Reference primitives that are first-order party breakdown classes (people AND equipment)|
|`partyGroups`|[ReferencePrimitive]|Reference primitives that are second-order party aggregations (groups of `partyCategories`)|
|`fees`|[ReferencePrimitive]|Reference primitives that are fees|

# How Primitives Compose into Policy Schemas

Policy primitives are the foundational building blocks of the reservation governance model. Each primitive represents a small, focused concept—such as a time window, a duration constraint, or an eligibility requirement. Policy types (Booking, Change, Party, Fee) are not independent inventions; they are compositions of these primitives arranged to express the rules relevant to each domain.

# Booking Policies
Booking policies simultaneously govern two major system behaviours:

- how inventory becomes available
- how users can claim inventory.

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`pk`|String|Partition key for the item. Always begins with `policy::<policyType>::<policyId>`. Groups all versions of the same policy.|
|`sk`|String|Sort key uniquely identifying the item within the partition. For policies it is the `v<policyIdVersion>` or `latest`|
|`schema`|String|Item datatype/schema. Will always be 'policy' for policies.|
|`globalId`|String|UUID used for GSIs and cross‑collection lookups.|
|`policyType`|String|[Type of policy](#policy-types)|
|`policyId`|Number|Identifier uniquely distinguishing this particular policy from other policies of the same type|
|`identifier`|Number|See `policyId`|
|`policyIdVersion`|Number|Version of the policy this specific data item refers to|
|`displayName`|String|Human‑readable name of the item.|
|`description`|String|Optional descriptive text explaining the purpose or operational meaning of the item.|
|`defaultTimezone`|String|IANA string of the default timezone that will be applied if not overridden at the product level|
|`isChangeable`|Boolean|Whether or not changes are allowed to bookings that inherit this policy|
|`isCancellable`|Boolean|Whether or not cancellations are allowed on bookings that inherit this policy|
|`anchorRefs`|[ReferencePrimitive]|A collection of temporal anchor Reference Primitives that will be used in the policy|
|`temporalAnchors`|[TemporalAnchors]|A collection of TemporalAnchors used in this policy|
|`temporalWindows`|[TemporalWindow]|A collection of TemporalWindows used in the policy|
|`minDays`|Number|Minimum number of days that a booking must span|
|`maxDays`|Number|Maximum number of days that a booking can span|
|`minDailyInventory`|Number|Minimum number of inventory items that a booking must have per day|
|`maxDailyInventory`|Number|Maximum number of inventory items that a booking can have per day|

When a user successfully requests and holds inventory, a booking is started and the following references can be resolved and added to the `refStore`:
- `user` - the requesting user and all relevant references
- `arrivalDate` and `departureDate` - the arrival and departure calendar dates the user is requesting. If the request is for one day, the arrival and departure dates are the same.
- `reservationDate` - the timestamp of the instant the reservation was made

As a booking policy is evaluated, the following properties will be added to the `refStore`:
- all reference primitives from `anchorRefs` can be added to `refStore.anchors`.
- all resolvable temporal anchors from `temporalAnchors` can be added to `refStore.anchors`.
- all resolvable temporal windows from `temporalWindows` can be added to `refStore.windows`. Each window generates two temporal anchor references: `refStore.windows.<windowId>.open` and `refStore.windows.<windowId>.close`.
- The process loops through `temporalAnchors` and `temporalWindows` until all are resolved and added to `refStore`.

### Example: Backcountry Registrations
```json
{
  "pk": "policy::booking::101",
  "sk": "v1",
  "schema": "policy",
  "globalId": "8f3c1c2b-4b8e-4a9f-9f0e-2c4c1f7e9d11",
  "policyType": "booking",
  "policyId": 101,
  "identifier": 101,
  "policyIdVersion": 1,
  "displayName": "Standard Backcountry Registration Policy",
  "description": "Defines booking, visibility, and stay requirements for standard backcountry registration experiences. Backcountry registration permits are available up to two weeks before your planned arrival date. You can register between 7am PT on the first day of this two week period up until 8pm on your arrival date.",
  "defaultTimezone": "America/Vancouver",
  "isChangeable": false,
  "isCancellable": false,
  "anchorRefs": [
    {
      "id": "startDate",
      "label": "Season Start Date",
      "type": "date",
      "value": "2026-01-01"
    },
    {
      "id": "endDate",
      "label": "Season End Date",
      "type": "date",
      "value": "2026-12-31"
    }
  ],
  "temporalAnchors": [],
  "temporalWindows": [
    {
      "id": "discoveryWindow",
      "label": "Discovery Window",
      "open": {
        "anchorRef": "anchors.startDate",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.endDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    },
    {
      "id": "reservationWindow",
      "label": "Reservation Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "duration": {
          "direction": "before",
          "weeks": 2
        },
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 20
        }
      }
    },
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 0
        }
      },
      "close": {
        "anchorRef": "anchors.departureDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    }
  ],
  "minDays": 1,
  "maxDays": 14,
  "minDailyInventory": 1,
  "maxDailyInventory": 10
}
```

### Example: Frontcountry Camping - Rolling Reservation Window
```json
{
  "pk": "policy::booking::101",
  "sk": "v1",
  "schema": "policy",
  "globalId": "8f3c1c2b-4b8e-4a9f-9f0e-2c4c1f7e9d11",
  "policyType": "booking",
  "policyId": 101,
  "identifier": 101,
  "policyIdVersion": 1,
  "displayName": "Standard Backcountry Registration Policy",
  "description": "Defines booking, visibility, and stay requirements for standard backcountry registration experiences. Backcountry registration permits are available up to two weeks before your planned arrival date. You can register between 7am PT on the first day of this two week period up until 8pm on your arrival date.",
  "defaultTimezone": "America/Vancouver",
  "isChangeable": false,
  "isCancellable": false,
  "anchorRefs": [
    {
      "id": "startDate",
      "label": "Season Start Date",
      "type": "date",
      "value": "2026-01-01"
    },
    {
      "id": "endDate",
      "label": "Season End Date",
      "type": "date",
      "value": "2026-12-31"
    }
  ],
  "temporalAnchors": [],
  "temporalWindows": [
    {
      "id": "discoveryWindow",
      "label": "Discovery Window",
      "open": {
        "anchorRef": "anchors.startDate",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.endDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    },
    {
      "id": "reservationWindow",
      "label": "Reservation Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "duration": {
          "direction": "before",
          "weeks": 2
        },
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 20
        }
      }
    },
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 0
        }
      },
      "close": {
        "anchorRef": "anchors.departureDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    }
  ],
  "minDays": 1,
  "maxDays": 14,
  "minDailyInventory": 1,
  "maxDailyInventory": 10
}
```

### Example: Day Use Offerings
```json
{
  "pk": "policy::booking::103",
  "sk": "v1",
  "schema": "policy",
  "globalId": "3a7f9e2d-8c1b-4f6a-9d3e-5b8c2a1f4e7d",
  "policyType": "booking",
  "policyId": 103,
  "identifier": 103,
  "policyIdVersion": 1,
  "displayName": "Standard Day Use Booking Policy",
  "description": "Defines booking, visibility, and stay requirements for standard day use (AM) trail offerings. Day use bookings allow for reservations same-day and up to two days in advance. The maximum stay is 1 day. This booking policy governs bookings for trails that subscribe to the AM/PM time slot model, in particluar those that offer day use (AM) reservations. The AM slot is from 7am to 12pm daily. Cancellations allowed only.",
  "defaultTimezone": "America/Vancouver",
  "isChangeable": false,
  "isCancellable": true,
  "anchorRefs": [
    {
      "id": "startDate",
      "label": "Season Start Date",
      "type": "date",
      "value": "2026-01-01"
    },
    {
      "id": "endDate",
      "label": "Season End Date",
      "type": "date",
      "value": "2026-12-31"
    }
  ],
  "temporalAnchors": [],
  "temporalWindows": [
    {
      "id": "discoveryWindow",
      "label": "Discovery Window",
      "open": {
        "anchorRef": "anchors.startDate",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.endDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    },
    {
      "id": "reservationWindow",
      "label": "Reservation Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "duration": {
          "direction": "before",
          "days": 2
        },
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 12
        }
      }
    },
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 12
        }
      }
    },
    {
      "id": "cancellationWindow",
      "label": "Cancellation Window",
      "open": {
        "anchorRef": "anchors.reservationDateTime",
        "useAnchorTime": true
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 12
        }
      }
    }
  ],
  "minDays": 1,
  "maxDays": 1,
  "minDailyInventory": 1,
  "maxDailyInventory": 4
}
```

# Party Policies

Party policies govern who can participate in a reservation, and what allowable compositions make up a party.

They are composed from:
- Eligibility Primitives — age, party size, vehicles, group composition

#### Party Policy
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`pk`|String|Partition key for the item. Always begins with `policy::<policyType>::<policyId>`. Groups all versions of the same policy.|
|`sk`|String|Sort key uniquely identifying the item within the partition. For policies it is the `v<policyIdVersion>` or `latest`|
|`schema`|String|Item datatype/schema. Will always be 'policy' for policies.|
|`globalId`|String|UUID used for GSIs and cross‑collection lookups.|
|`policyType`|String|[Type of policy](#policy-types)|
|`policyId`|Number|Identifier uniquely distinguishing this particular policy from other policies of the same type|
|`identifier`|Number|See `policyId`|
|`policyIdVersion`|Number|Version of the policy this specific data item refers to|
|`displayName`|String|Human‑readable name of the item.|
|`description`|String|Optional descriptive text explaining the purpose or operational meaning of the item.|
|`partyGroups`|[PartyGroup]|List semantic groups that can be used to gather similar PartyCategory items for `compositionRule` calculations|
|`partyCategories`|[PartyCategory]|A list of categories of countable party units and their limits|
|`compositionRules`|[EligibilityPrimitive]|(future state) Combinations of partyCompositions and partyGroups that are [allowed](https://nrs.objectstore.gov.bc.ca/kuwyyf/camping_fees_and_policies_supplement_113d76cb46.pdf)|

#### PartyCategory
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|A unique identifier for the category. Must be unique within the party policy|
|`label`|String|Label that will be used in form fields to identify this category field|
|`subLabel`|String|Sub-label that will be used in form fields to identify this category field|
|`description`|String|Public-facing descriptive text explaining the category|
|`min`|Number|Minimum number of units of this type|
|`max`|Number|Maximum number of units of this type|

### PartyGroup
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|A unique identifier for the category. Must be unique within the party policy|
|`label`|String|Label that will be used in form fields to identify this category field|
|`exp`|ArithmeticPrimitive|An expression that is used to calculate the numerical count of the group

Every entry in `partyGroups` is evaluated and resolves to a `refStore.partyGroups.<partyGroupId>`.
Every entry in `partyCategories is evaluated and resolves to a `refStore.partyCategories.<partyCategoryId>`.

CompositionRules: In a future state where the system handles frontcountry camping, there is a very specific allowable breakdown of party compositions involving the [number of adults to the number of youths](https://nrs.objectstore.gov.bc.ca/kuwyyf/camping_fees_and_policies_supplement_113d76cb46.pdf) in a single party.

### Example: Day use pass (trail) breakdown
This is a fictitious party policy for a trail. It enforces the following rules:
- You can have up to **4 counted people** (adults + seniors + youths), plus **up to 3 children under 5** who don't count towards the counted person limit.
- You must have at least one person considered an **adult** (adults + seniors)

```json
  {
    "pk": "policy::party::101",
    "sk": "v1",
    "schema": "policy",
    "globalId": "e123f456-7890-1a2b-3c4d-567890abcdef",
    "policyType": "party",
    "policyId": 101,
    "identifier": 101,
    "policyIdVersion": 1,
    "displayName": "Standard Day Use Trail Party Policy",
    "description": "Defines party limits for trail usage, people only. Children 5 and under are not counted towards party limits.",
    "partyGroups": [
      {
        "id": "totalPeople",
        "label": "Total people",
        "exp": [
          {
            "type": "field",
            "ref": "partyCategories.adult"
          },
          {
            "op": "add"
          },
          {
            "type": "field",
            "ref": "partyCategories.senior"
          },
          {
            "op": "add"
          },
          {
            "type": "field",
            "ref": "partyCategories.youth"
          }
        ]
      },
      {
        "id": "totalAdults",
        "label": "Total adults (16+)",
        "exp": [
          {
            "type": "field",
            "ref": "partyCategories.adult"
          },
          {
            "op": "add"
          },
          {
            "type": "field",
            "ref": "partyCategories.senior"
          }
        ]
      }
    ],
    "partyCategories": [
      {
        "id": "adult",
        "label": "Adult (16+ years)",
        "min": 0,
        "max": 4
      },
      {
        "id": "senior",
        "label": "Senior (65+ years)",
        "min": 0,
        "max": 4
      },
      {
        "id": "youth",
        "label": "Youth (6-15 years)",
        "min": 0,
        "max": 3
      },
      {
        "id": "child",
        "label": "Child (5 years and under)",
        "min": 0,
        "max": 3
      }
    ],
    "compositionRules": [
      {
        "label": "At most 4 people per party",
        "failMsg": "You may have at most four (4) people in your party. Children 5 and under are not counted towards this limit.",
        "if": [],
        "then": [
          {
            "lhs": [
              {
                "type": "field",
                "value": "partyGroups.totalPeople"
              }
            ],
            "op": "lte",
            "rhs": {
              "type": "constant",
              "value": 4
            }
          }
        ]
      },
      {
        "label": "At least 1 adult per party",
        "errorMsg": "You must have at least one (1) adult per party.",
        "if": [],
        "then": [
          {
            "lhs": {
              "type": "field",
              "value": "partyGroups.totalAdults"
            },
            "op": "gte",
            "rhs": {
              "type": "constant",
              "value": 1
            }
          }
        ]
      }
    ]
  }
```

### Example: Camping party size breakdown for frontcountry campgrounds.
The party size rules that apply to frontcountry are outlined in [this document](https://nrs.objectstore.gov.bc.ca/kuwyyf/camping_fees_and_policies_supplement_113d76cb46.pdf).

```json
{
  "pk": "policy::party::102",
  "sk": "v1",
  "schema": "policy",
  "globalId": "3c4d5e6f-7a8b-9c0d-1e2f-3a4b5c6d7e8f",
  "policyType": "party",
  "policyId": 102,
  "identifier": 102,
  "policyIdVersion": 1,
  "displayName": "Standard Frontcountry Camping Party Policy",
  "description": "Defines party and equipment limits for frontcountry camping reservations. Parties must have at least 1 person over 16 years of age, no more than four people over 16 years of age, and a maximum of 8 total people including youths. Equipment limits include a maximum of 2 vehicles and various camping gear restrictions.",
  "partyGroups": [
    "people",
    "adults",
    "vehicles"
  ],
  "partyComposition": [
    {
      "id": "adult",
      "label": "Adult (16+ years)",
      "groups": [
        "adults",
        "people"
      ],
      "min": 0,
      "max": 4
    },
    {
      "id": "senior",
      "label": "Senior (65+ years)",
      "groups": [
        "adults",
        "people"
      ],
      "min": 0,
      "max": 4
    },
    {
      "id": "youth",
      "label": "Youth (0-15 years)",
      "groups": [
        "people"
      ],
      "min": 0,
      "max": 7
    },
    {
      "id": "standardVehicle",
      "label": "Standard Vehicle",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 2
    },
    {
      "id": "camperVan",
      "label": "Camper Van",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 1
    },
    {
      "id": "vehicleWithTrailerSub18ft",
      "label": "Vehicle With Trailer (less than 18ft long)",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 1
    },
    {
      "id": "vehicleWithTrailerOrRVUpTo32ft",
      "label": "Vehicle With Trailer or RV (18ft to 32ft long)",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 1
    },
    {
      "id": "vehicleWithTrailerOrRVOver32ft",
      "label": "Vehicle With Trailer or RV (over 32ft long)",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 1
    },
    {
      "id": "motorcycle",
      "label": "Motorcycle",
      "min": 0,
      "max": 4
    }
  ],
  "compositionRules": [
    {
      "label": "At most 8 people per party",
      "errorMsg": "You may have at most eight (8) people in your party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "people"
          },
          "op": "lte",
          "rhs": {
            "type": "constant",
            "value": 8
          }
        }
      ]
    },
    {
      "label": "At least 1 adult per party",
      "errorMsg": "You must have at least one (1) adult per party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "adults"
          },
          "op": "gte",
          "rhs": {
            "type": "constant",
            "value": 1
          }
        }
      ]
    },
    {
      "label": "At most 4 adults per party",
      "errorMsg": "You may have a maximum of four (4) adults per party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "adults"
          },
          "op": "lte",
          "rhs": {
            "type": "constant",
            "value": 4
          }
        }
      ]
    },
    {
      "label": "At most two vehicles per party",
      "errorMsg": "You may only have a maximum of two vehicles in your party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "vehicles"
          },
          "op": "lte",
          "rhs": {
            "type": "constant",
            "value": 2
          }
        }
      ]
    },
    {
      "label": "At most one motorcycle per adult",
      "errorMsg": "You can only have one motorcycle per adult in your party.",
      "if": [
        {
          "lhs": {
            "type": "category",
            "value": "motorcycle"
          },
          "op": "gte",
          "rhs": {
            "type": "constant",
            "value": 1
          }
        }
      ],
      "then": [
        {
          "lhs": {
            "type": "category",
            "value": "motorcycle"
          },
          "op": "lte",
          "rhs": {
            "type": "group",
            "value": "adults"
          }
        }
      ]
    }
  ]
}
``` 

### Example: Party Policy for Group Camping - Driftwood Bay in Strathcona
```json
{
  "pk": "policy::party::104",
  "sk": "v1",
  "schema": "policy",
  "globalId": "e123f456-7890-1a2b-3c4d-567890abcdef",
  "policyType": "party",
  "policyId": 104,
  "identifier": 104,
  "policyIdVersion": 1,
  "displayName": "Driftwood Bay Regular Group Camping Party Policy",
  "description": "Defines party limits for regular group camping at Strathcona - Driftwood Bay. Youth group camping is handled under a separate policy.",
  "partyGroups": [
    {
      "id": "totalPeople",
      "label": "Total people",
      "exp": [
        {
          "type": "field",
          "ref": "partyCategories.adult"
        },
        {
          "op": "add"
        },
        {
          "type": "field",
          "ref": "partyCategories.youth"
        }
      ]
    },
    {
      "id": "youthsAndChildren",
      "label": "Youths and Children",
      "exp": [
        {
          "type": "field",
          "ref": "partyCategories.youth"
        },
        {
          "op": "add"
        },
        {
          "type": "field",
          "ref": "partyCategories.child"
        }
      ]
    }
  ],
  "partyCategories": [
    {
      "id": "adult",
      "label": "Adult (16+ years)",
      "min": 0,
      "max": 100
    },
    {
      "id": "youth",
      "label": "Youth (6-15 years)",
      "min": 0,
      "max": 87
    },
    {
      "id": "child",
      "label": "Child (6 years and under)",
      "min": 0,
      "max": 87
    }
  ],
  "compositionRules": [
    {
      "label": "At most 100 people per party",
      "errorMsg": "You may have at most one-hundred (100) people in your party. Children 6 and under are not counted towards this limit.",
      "if": [],
      "then": [
        {
          "lhs": [
            {
              "type": "field",
              "value": "partyGroups.totalPeople"
            }
          ],
          "op": "lte",
          "rhs": [
            {
              "type": "constant",
              "value": 100
            }
          ]
        }
      ]
    },
    {
      "label": "At least 1 adult per eight youths",
      "errorMsg": "You must have at least one (1) adult per eight (8) youths.",
      "if": [],
      "then": [
        {
          "lhs": [
            {
              "type": "field",
              "value": "partyCategories.youth"
            },
            {
              "op": "div"
            },
            {
              "type": "constant",
              "value": 8
            }
          ],
          "op": "lte",
          "rhs": [
            {
              "type": "field",
              "value": "partyCategories.adult"
            }
          ]
        }
      ]
    }
  ]
}
```

# Fee Policies

Fee policies govern what users pay based on what theyre doing, when theyre doing, what their party breakdown is, etc.

They are composed from:
- Financial Primitives — nightly fees, reservation fees, discounts
- Interval Primitives — peak season pricing, discount periods
- Anchor Primitives — typically arrival date for nightly fees

#### FeePolicy
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`pk`|String|Partition key for the item. Always begins with `policy::<policyType>::<policyId>`. Groups all versions of the same policy.|
|`sk`|String|Sort key uniquely identifying the item within the partition. For policies it is the `v<policyIdVersion>` or `latest`|
|`schema`|String|Item datatype/schema. Will always be 'policy' for policies.|
|`globalId`|String|UUID used for GSIs and cross‑collection lookups.|
|`policyType`|String|[Type of policy](#policy-types)|
|`policyId`|Number|Identifier uniquely distinguishing this particular policy from other policies of the same type|
|`identifier`|Number|See `policyId`|
|`policyIdVersion`|Number|Version of the policy this specific data item refers to|
|`displayName`|String|Human‑readable name of the item.|
|`description`|String|Optional descriptive text explaining the purpose or operational meaning of the item.|
|`feeLedger`|[FeeLedgerEntry]|A list of the types of fees, discounts, and tax rates applicable in this policy|
|`feeCalculationPlan`|[FeeStep]|A serialized array of steps, each of which incrementally changes the running fee calculation|

#### FeeLedgerEntry
A datatype describing a single fee structure. The fee structure can be a flat rate, a unitary amount, or a percentage.
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Identifier that uniquely identifies this entry in the fee ledger|
|`label`|A human-readable name for the entry|
|`type`|String|Entry type: 'flat', 'unit', 'percentage', 'tax'|
|`amount`|Number|The value of the entry|

#### LineItem
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Identifier that uniquely identifies this line item of the fee calculation plan|
|`label`|String|A human-readable name of the line item|
|`nonRefundable`|Boolean|Whether or not this line item is returnable|
|`applicableTaxes`|[String]|A list of applicable tax rates|
|`if`|[Expression]|Array of 'if' expressions, chained by AND|
|`calc`|Calculation|A calculation that calculates the delta of this line item|
|`negate`|Boolean|Whether or not to negate the calculation (multiply by -1), useful for discounts|
|`refundRules`|[RefundRule]|How this line item will be refunded|

#### Calculation
A calculation is a special datatype that is an array with an odd-number of indices. Each odd-numbered index is a [`Operand` (calculation operand)](#operand) and each even-numbered index is an `ArithmeticOperator`. Starting from the first `Operand`, each pair of following `[ArithmeticOperator, Operand]` is applied in index order until the array has been fully traversed.

#### ArithmeticOperator

#### RefundRule
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Identifier that uniquely identifies this refund rule|
|`label|String|Human-readable name for the rule|
|`if`

```js
ArithmeticOperators = [
  add,                     // add
  sub,                     // subtract
  mul,                     // multiply
  div                      // divide
]
```

```js
TermTypes = [
  constant,               // the term is a numerical constant
  inventory,              // the term is the number of inventory units included in the booking
  stepDelta,              // the term is the delta of the stepId provided
  currentTotal,           // the term is the current running total     
  subTotal,               // the term is what the subTotal was after the stepId provided was calculated
  partyCategory,          // the term is the sum of units of the provided party category
  partyGroup              // the term is the sum of units belonging to the provided party group
]
```

## Charge Engine (forward evaluation)
### 1. Resolve context

Build a context object:
- from booking, collect inventory and inventory attributes
  - including asset attributes and any other special considerations
- from booking and booking policy, collect temporal anchors and temporal windows
  - eg: reservation time, arrival and departure dates, change/cancellation windows
- from booking and party policy, collect party composition, including party categories and groups

### 2. Evaluate line items

For each `lineItem`:
  1. Check `if` conditions
    - if `false`, skip `lineItem
  2. Evaluate `calc`
    - Use `Calculation` operand/operator algorithm
      - resolve operands
      - apply operators left to right
  3. Store a `lineDelta` in a working ledger
    - record `amount`, `lineItemId`, `applicableTax` and other meta

### 3. Compute tax subtotals

For each `tax` `feeLedger` entry (eg `gst`, `pst`, `vat`...)
  1. Sum all `lineDelta`s where `applicableTax` includes the `feeLedger entry
  2. Store as `taxableSubtotal[<feeLedgerId>]`

### 4. Evaluate tax `lineItems`

For each `tax` `feeLedger` entry
  1. Build a tax `lineItem` definition
  2. Apply the tax with `lineItem` `calc`
    - `calc` = `taxableSubtotal[<feeLedgerId>] x ledgerRef[<feeLedgerId>]`
  3. Store a `lineDelta` for the tax item in the working ledger

### 5. Working ledger is the charge *for that day*.

The daily charge shows:
  - an ordered list of `lineDeltas`, each with
    - `lineItemId`
    - `amount`
    - `applicableTax`
    - `meta`
  - a total for the day (sum of all `lineDeltas`)

### 6. The sum of daily working ledgers is the total booking cost

- Fee breakdown is evaluated per-day
- Each day is comprised of `lineItems`
- Each day has a daily subtotal
- The booking total is the sum of the daily subtotals

### 7. The sum of booking costs is the total transaction cost

Transaction module will collect booking totals from multiple bookings in the same transaction and forward them.

```json
{
  "pk": "policy::fee::101",
  "sk": "v1",
  "schema": "policy",
  "globalId": "sadf432e-43we-a4df-234dfg2345df",
  "policyType": "fee",
  "policyId": 101,
  "identifier": 101,
  "policyIdVersion": 1,
  "displayName": "Standard Day Use Trail Fee Policy",
  "description": "Defines fees for standard trail use.",
  "feeLedger": [
    {
      "id": "adultFee",
      "label": "Adult Trail Fee",
      "type": "unit",
      "amount": 10.00
    },
    {
      "id": "youthFee",
      "label": "Youth Trail Fee",
      "type": "unit",
      "amount": 5.00
    },
    {
      "id": "seniorDiscount",
      "label": "Senior Discount",
      "type": "percentage",
      "amount": 0.5
    },
    {
      "id": "transactionFee",
      "label": "Transaction Fee",
      "type": "flat",
      "amount": 6.50
    }
  ],
  "lineItems": [
    {
      "id": "adultCostLine",
      "label": "Adult total cost",
      "if": [
        {
          "lhs": {
            "type": "partyGroup",
            "value": "adult"
          },
          "op": "gt",
          "rhs": {
            "type": "constant",
            "value": 0
          }
        }
      ],
      "calc": [
        {
          "type": "partyGroup",
          "value": "adult"
        },
        {
          "op": "mul"
        },
        {
          "type": "ledgerRef",
          "value": "adultFee"
        }
      ]
    },
    {
      "id": "seniorDiscountLine",
      "label": "Senior discount",
      "negate": true,
      "if": [
        {
          "lhs": {
            "type": "partyCategory",
            "value": "senior"
          },
          "op": "gt",
          "rhs": {
            "type": "constant",
            "value": 0
          }
        }
      ],
      "calc": [
        {
          "type": "partyGroup",
          "value": "senior"
        },
        {
          "op": "mul"
        },
        {
          "type": "ledgerRef",
          "value": "adultFee"
        },
        {
          "op": "mul"
        },
        {
          "type": "ledgerRef",
          "value": "seniorDiscount"
        }
      ]
    },
    {
      "id": "youthCostLine",
      "label": "Youth total cost",
      "if": [
        {
          "lhs": {
            "type": "partyCategory",
            "value": "youth"
          },
          "op": "gt",
          "rhs": {
            "type": "constant",
            "value": 0
          }
        }
      ],
      "calc": [
        {
          "type": "partyGroup",
          "value": "youth"
        },
        {
          "op": "mul"
        },
        {
          "type": "ledgerRef",
          "value": "youthFee"
        }
      ]
    },
    {
      "id": "transactionFeeLine",
      "label": "Transaction Fee",
      "if": [],
      "calc": [
        {
          "type": "ledgerRef",
          "value": "transactionFee"
        }
      ]
    }
  ]
}
```

# Bookings

A booking represents a user's claim on inventory. It describes the nature of the claim, links inventory with the user who claimed it, and additionally links the transaction that completed the booking with (if it exists).

## Bookings and Inventory states

Bookings ensure that both visitors and administrators have a clear, authoritative record of who holds a piece of inventory, when they hold it, and under which rules the transaction was completed. Because inventory represents finite, claimable capacity, each unit can be allocated to at most one user at any moment in time. Throughout its lifecycle—whether available, held in a cart, purchased, cancelled, returned, expired, or in any other state—an individual inventory unit can occupy only a single state at once, ensuring unambiguous ownership and preventing double‑allocation.

Inventory only cares about whether it is available or not, and behaves accordingly. Bookings add a descriptive layer for when inventory becomes unavailable through a claim made by a user. This layer controls the flow of inventory during these states of unavailability.

|Booking State of Inventory|Inventory Availability|Inventory Claimed|Description|
|---|---|---|---|
|*no state*|✅|❌|Inventory is available (no claim)|
|held|❌|✅|Inventory is temporarily claimed by user (in user's cart) but booking has not been completed|
|reserved|❌|✅|Inventory has been purchased by the user through a transaction|
|cancelled|✅|❌|Inventory was part of a completed booking, but the user made a change that released the inventory back into the availability pool|
|expired|❌|✅|The inventory is part of a completed booking for which the date has now passed|


# QR Codes
### QR Code Verification
QR codes are automatically generated for confirmed bookings to enable park staff verification at entry points.
#### Booking Response with QR Code
When retrieving a confirmed booking via `GET /bookings/{bookingId}`, the response includes:
```json
{
  "bookingId": "abc123-...",
  "bookingStatus": "confirmed",
  ...
  "qrCode": {
    "dataUrl": "data:image/png;base64,iVBORw0KG...",
    "verificationUrl": "https://reserve-rec.bcparks.ca/verify/{bookingId}/{hash}"
  }
}
```
**Fields:**
- `dataUrl`: Base64-encoded PNG image (300x300px) for display/printing
- `verificationUrl`: Admin-facing URL containing booking ID and HMAC signature
**Note:** QR codes are only generated for bookings with `bookingStatus: "confirmed"`. Cancelled, pending, or expired bookings return `qrCode: null`.
#### Verification URL Format
```
https://{domain}/verify/{bookingId}/{hash}
```
- **bookingId**: UUID of the booking
- **hash**: 16-character hexadecimal HMAC-SHA256 signature (prevents tampering)
#### Verification Response (Admin Only)
When an admin scans the QR code, the verification endpoint returns:
```json
{
  "valid": true,
  "bookingId": "abc123-...",
  "status": "confirmed",
  "statusDetails": {
    "isConfirmed": true,
    "isCancelled": false,
    "isExpired": false,
    "isPending": false
  },
  "booking": {
    "bookingId": "abc123-...",
    "displayName": "Golden Ears Park - Backcountry Trail",
    "startDate": "2025-06-15",
    "endDate": "2025-06-17",
    "guestName": "John Doe",
    "partySize": 4,
    "collectionId": "...",
    "activityType": "backcountry",
    "entryPoint": "...",
    "exitPoint": "...",
    "vehicleInformation": {...}
  },
  "verificationMetadata": {
    "verifiedAt": "2025-06-15T10:30:00Z",
    "verifiedBy": "admin-user-id"
  }
}
```
**Security:** Only minimal guest information (name, party size) is returned. Email, phone, address, and payment details are excluded to protect privacy.









 






**Note** this data model is a work-in-progress  and is subject to change at any time.

[MURAL WIP](https://app.mural.co/t/bcparks2575/m/dds5274/1731535677616/06b2ecf8407b6736c15629da1a05a057b5f49f86)

### Goal
The goal of this document is to outline the datatypes and schemas that will most likely be necessary to move forward with PRDT reservation system as a whole.

# One‑Page Summary
### Overview
The reservation platform is built on a flexible, experience‑agnostic data model designed to support any outdoor offering — campsites, cabins, trail passes, backcountry permits, parking, and future experience types. The architecture separates where an experience occurs, what the experience is, and when it is offered. This separation ensures scalability, consistency, and maintainability across the entire system.

### 1. Spatial Model (WHERE)
The spatial model represents the physical world. It is intentionally modeled as a graph, not a strict hierarchy, because real geography is messy and non‑uniform.

#### [Geozone](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas#geozones)
- A geospatial region (e.g., a park, sub‑area, or custom boundary).
- May contain zero or many facilities.
- Facilities may belong to multiple geozones.
- Used for grouping, search, and navigation.
#### [Facility](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas#facilities)
- A specific physical location with coordinates (e.g., trailhead, campground, parking lot).
- May belong to zero or many geozones.
- May have zero or many activities.
- Represents the “place” where experiences occur.
#### [Activity](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas#activities)
- Defines the type of experience (e.g., “Trail Day Use”, “Backcountry Camping”, “Cabin Stay”).
- Must be linked to at least one facility (an experience must occur somewhere).
- Acts as the bridge between spatial and temporal models.
#### Spatial Summary:
Geozone ↔ Facility ↔ Activity

A flexible, many‑to‑many graph that models real‑world geography.

### 2. Temporal Model (WHEN)
The temporal model defines when an activity is offered and how availability is managed. Unlike the spatial graph, this structure is a strict hierarchy.
#### [Product](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas#products)
- A template describing how an activity is offered (rules, pricing, booking windows, capacity model).
- Experience‑agnostic: no assumptions about AM/PM, parks, or specific resource types.
- Multiple products may exist for the same activity (e.g., AM vs PM trail passes).
#### [ProductDate](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas#productdates)
- A fully resolved, date‑specific instance of a product.
- Contains all rules and policies applicable on that date.
- Represents “this experience on this day.”
#### [Inventory](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas#inventory)
- The smallest unit of availability (e.g., “Pass #24/500”, “Campsite A on July 12”).
- Tracks capacity and allocation.
#### [Booking](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas#bookings)
- A user’s claim on one or more inventory items.
- Only valid if a complete chain exists:
Facility → Activity → Product → ProductDate → Inventory → Booking
#### Temporal Summary:
Activity → Product → ProductDate → Inventory → Booking

A clean, linear hierarchy that models availability and time.

### 3. THE BRIDGE — Activities (WHAT) Connect WHERE and WHEN
The schema explicitly states:
- Activities are defined by the type of experience and the list of facilities they occur at
- Activities are the entry point for users to reach products and bookings

### 4. Governance Model (HOW)
A rules engine for the system. [Policies](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model-%E2%80%90-Schemas#policies) define how an offering behaves — the rules, constraints, and fees that govern user interactions. Policies are not spatial or temporal; they are governance modules applied to products.

### 5. Key Architectural Principles
#### Experience‑Agnostic Design
No part of the model assumes:
- Parks
- AM/PM
- Campsites vs. trail passes
- Single‑facility experiences
- Fixed booking flows

All experience types use the same structures.
#### Single‑Source‑of‑Truth
- Spatial data defines *where*
- Activities define *what*
- Products and dates define *when*
- Bookings define *who*
- Policies define *how*

No duplication of business logic across layers.
#### Scalability
The model supports:
- New experience types without schema changes
- Multi‑facility activities
- Multi‑geozone facilities
- Complex availability rules

### 6. Why This Architecture Works
- Consistent: All experiences follow the same structural rules.
- Maintainable: No special‑case logic for specific parks or experience types.
- Extensible: New offerings can be added through configuration, not code.
- Predictable: UI and API flows can be built around stable relationships.
- Robust: Bookings cannot exist in invalid states.

End summary.

# Data Model - Introduction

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

# Schemas

The data model for PRDT contains the following categories of schemas, which have been identified by the expected read/write intensity of each schema

* **Reference Data**: Pertains to long-lived, persistent, static or semi-static data (read-optimized), such as facilities, activities, protected areas, and geozones. It is meant to be read frequently for reference.
* **Transactional Data** Pertains to short-lived, ephemeral, dynamic data that is frequently updated and changed (write-optimized), such as bookings and user interactions. It is meant to be written and overwritten frequently.

DynamoDB tables have been established for each of these data cases, and will be resource-tuned to best support each use case (read/write intensity). Schemas used in this data model should fall into one of either of these categories - in the event a new use case appears, DynamoDB provisions will be adjusted accordingly.

A visual representation of the data model can be found in this [**Mural**](https://app.mural.co/t/bcparks2575/m/dds5274/1731535677616/06b2ecf8407b6736c15629da1a05a057b5f49f86).

#### Collections and collection IDs

The highest level of data categorization has historically been the park/protected area - a datatype that has served as the backbone for reservation data hierarchy. Parks are uniquely identified by their ORCS, which is a legally designated number that comes from a source we are not in control of. This means if we need to create, remove, or change the definition of any park to conform to the way our system will operate, we are at the mercy of the legal entity who is in charge of parks/protected areas to first make the change for us.

It is unnecessarily limiting to tie the backbone of this entire data model to a datatype that we are not in control of, especially since this method has already been proven flawed:

* Using ORCS as the backbone implies that every reservable offering or experience is fully contained within that park. 
* At least one case where the reservable offering is not fully contained within the park will nullify this implication
* At least one example where this does not hold is a backcountry registration offering near Desolation Sound, where the backcountry registration offering covers the park land encompassed by Desolation Sound Park (252), Malaspina Park (6268), Cope Islands Park (?) and Roscoe Bay Park (373).

To accommodate this and regain control of our data backbone, the concept of a 'collection' has been introduced, where a 'collection' is the highest level of categorization where all experiences within a collection are interrelated. We can create, remove, or edit collections as we see fit. In a large majority of cases, a collection will simply contain one park and all the experience contained within it, but in a small handful of situations, such as Desolation Sound, a collection will contain more than one park, and all of the experiences contained within those parks combined.

This also leaves room for a future case where a collection does not contain a park, or contains a partial section of one or more parks.

Collection IDs (`collectionId`) can be anything, as they just identify the collection they refer to. For all BC Parks collections, a convention has been chosen where each collection ID is `bcparks_` followed by the ORCS. For example, the `collectionId` for Strathcona Park is:

```
collectionId: bcparks_1
```

As Strathcona has ORCS: 1.

Collection Ids are used heavily in reference data to group multiple items of multiple datatypes together, interrelated by the experience they capture.

## Protected Areas
Also known as 'parks' these data types were the backbone of older systems and are uniquely defined by the ORCS of the park. The concept of a protected area is shared by several areas of BC Parks so this definition is analogous to those pre-understood concepts. 

### Protected Area Properties

*NEW* Use the [protected area config](https://github.com/bcgov/reserve-rec-api/blob/main/src/handlers/protectedAreas/configs.js) for the most up-to-date composition of the schema. The table below is more descriptive but may be out of date. The `config` file actually governs how the schema is currently enforced.

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|'protectedArea'|'protectedArea'|
|sk|`String`|\<orcs>|'1'|
|orcs|`Number`|The ORCS number of the protected area|1|
|displayName|`String`|Display name synced from name data register|'Strathcona Provincial Park'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'protectedArea'|
|location|`OSGeo`|Protected area centroid, synced from CMS|`{type: "Point", coordinates: [lng, lat]}`|
|boundary|`OSGeo`|Protected area polygon or multipolygon boundary synced from Tantalis (only available in OpenSearch)|`{type: "Polygon", coordinates: [[[]]]}`|
|boundaryUrl|`String`|Url linking to an S3 storage bucket containing the geospatial information|''|
|timezone|[`Enum`](#timezone-enums)|The IANA string timezone identifier of the place|'America/Vancouver'|
|minMapZoom|`Number`|The smallest zoom level at which the object will appear|5|
|maxMapZoom|`Number`|The largest zoom level at which the object will appear|10|
|imageUrl|`String`|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|adminNotes|`String`|Administrator notes to describe the data, will not be surfaced to the public|'This is an admin note'|
|searchTerms|`String`|Comma-separated list of terms OpenSearch can use to link searches to this data item|'Term 1, Term 2'|

## Geozones
A geozone is a physical region within a park defined by a bounding box that groups [**facilities**](#facilities) and/or [**activities**](#activities) (and other future geolocated data concepts) that are interrelated. [**Protected areas**](#protectedareas) can be large and have vast areas with no features of interest. Geozones are spatial regions of the province that focus on areas of interest. They can be used for a variety of functions: for the public, geozones can group together facilities and activities that are all related to a common experience, like all the trails and campgrounds within Strathcona Park that relate to the Bedwell and Cream lakes experience. For administrative users, geozones can group together features that are all managed by the same bundle. Geozones vary in size, but efforts are made to group interrelated features such that they can all be viewed on the same map while retaining enough detail to accurately convey relationships in distance, size, and proximity. They can be used to create powerful and highly customized data searching and collecting experiences.

Geozones as defined by this project may share some similarities with other data concepts labelled 'subareas' from other data sources in BC Parks, but this geozone concept is not directly related to any preexisting data concept. 

Geozones use `collectionIds` to group themselves together. Unlike protected areas, we have control over geozone definitions, so there exists a need to differentiate groups of geozones from one another based on their intended audience. A particular group of geozones may be used by BC Parks to drive public searches to certain experiences that are made up of groups of features. Using the previous example of Bedwell Lakes, a geozone that encapsulates all the trails, parking lots, campgrounds and other data items that define the 'Bedwell Lakes' experience can be used as a landing zone for public users who start their query with 'bedwell', despite Bedwell being a subregion of Strathcona Park. Similar geozones can be used to drive users to the other 'experiences' offered at Strathcona, or even at other protected areas entirely. 

Geozones are partitioned based on their `collectionId` to maintain higher cardinality in DynamoDB. The `pk` structure of a BC Parks geozone may look something like:

```
pk: geozone::bcparks_7
```
Querying for the above will cheaply return all geozones relating to `orcs=7` (Garibaldi Park), allowing front ends to create home pages for protected areas that easily route into areas of the protected area that users actually care about. 

A user with an account may want to define custom geozones for geospatial areas that are interesting only to them. DynamoDB can partition these geozones into their own geozone collections that may look something like:
```
pk: geozone::user_<userId>
```
High cardinality enables DynamoDB to decouple the size of the database from its ability to quickly and efficiently return queries. In other words, it improves scalability. 

Note that the collection ID may not have characters typically reserved in URLs. as the `collectionId` will be used in API URLs.
### Geozone Properties

*NEW* Use the [geozone config](https://github.com/bcgov/reserve-rec-api/blob/main/src/handlers/geozones/configs.js) for the most up-to-date composition of the schema. The table below is more descriptive but may be out of date. The `config` file actually governs how the schema is currently enforced.

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|geozone::\<gzCollectionId>|'geozone::bcparks::7'|
|sk|`String`|\<geozoneId>|'1'|
|collectionId|`String`|See [geozone collections](#geozone-collections)|'bcparks_7`
|orcs|`Number`|The ORCS number of the parent protected area, if applicable|7|
|displayName|`String`|Display name for the geozone|'Cheakamus Lake Area'|
|description|`String`|Description of the geozone|'Describes the Cheakamus Lake area'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'geozone'|
|identifier|`Number`|Also `geozoneId`. Disambiguates the geozone if there are many geozones within a single geozone collection.|1|
|geozoneId|`Number`|See `identifier`|1|
|location|`OSGeo`|Geozone centroid, synced from CMS|`{type: "Point", coordinates: [lng, lat]}`|
|envelope|`OSGeo`|Geozone bounding box (only available in OpenSearch)|`{type: "Envelope", coordinates: [[[]]]}`|
|timezone|[`Enum`](#timezone-enums)|The IANA string timezone identifier of the geozone. A single timezone must be picked if the geozone crosses timezone boundaries.|'America/Vancouver'|
|boundaryUrl|`String`|The S3 location of the geojson definition of the park|`amazon.s3....`
|isVisible|`Boolean`|Is the geozone visible to the public?|`true`|
|minMapZoom|`Number`|The smallest zoom level at which the object will appear|5|
|maxMapZoom|`Number`|The largest zoom level at which the object will appear|10|
|imageUrl|`String`|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|adminNotes|`String`|Administrator notes to describe the data, will not be surfaced to the public|'This is an admin note'|
|searchTerms|`String`|Comma-separated list of terms OpenSearch can use to link searches to this data item|'Term 1, Term 2'|

## Facilities
A facility is a specific physical location defined by a geographical latitude and longitude. This makes a facility similar in definition to a  [**geozone**](#geozone), but on a more granular scale. They typically refer to a man-made feature like a trail, parking-lot, campground, or viewpoint, but they may be used in the future to also refer to a natural feature like a lake or mountain. They generally support  [**activities**](#activities) that park users may be interested in and usually refer to the location where the user can enjoy such activities. One facility may support none-to-many activities. Users may need permission to visit, stay at, or otherwise use certain facilities. 

Similar to geozones, facilities may have some similarities to preexisting data concepts within BC Parks, but they are entirely their own concept within this data model.

Like [geozones](#geozones), facilities can be user-defined, so there exists a need to differentiate groups of facilities from one another based on their intended audience. Facilities should follow the same `bcparks_<orcs>` `collectionId` naming convention that geozones do, if the facility belongs to the same grouping.

Note that `collectionId` & `faciltyType` must not include any URL reserved characters as they will be used in API URLs.

### Facility Properties

*NEW* Use the [facility config](https://github.com/bcgov/reserve-rec-api/blob/main/src/handlers/facilities/configs.js) for the most up-to-date composition of the schema. The table below is more descriptive but may be out of date. The `config` file actually governs how the schema is currently enforced.

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|facility::\<fcCollectionId>|'facility::7'|
|sk|`String`|\<facilityType>::\<facilityId>|'parking::1'|
|collectionId|`String`|See [facility collections](#facility-collections)|bcparks_7
|orcs|`Number`|The ORCS number of the parent protected area|7|
|displayName|`String`|Display name for the facility|'Cheakamus Lake Trailhead Parking Lot'|
|description|`String`|Description of the facility|'Describes the Cheakamus Lake Trailhead Parking Lot'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'facility'|
|facilityType|[`Enum`](#facilitytype-enums)|The facility type (meta)|'parking'|
|facilitySubType|[`Enum`](#facilitysubtype-enums)|The facility subtype (meta)|'overflowParking'|
|location|`OSGeo`|Facility centroid, synced from CMS|`{type: "Point", coordinates: [lng, lat]}`|
|address|`String`|Street address of the facility - used for map routing|'Cheakamus Lake Rd, Whistler, BC V0N 1B1'|
|identifier|`Number`|Also `facilityId`. Disambiguates the facility if there are many facilities of a certain type within a protected area|1|
|facilityId|`Number`|See `identifier`|1|
|geozone|`String`| pk/sk of parent geozone separated by `#`|'subarea::7#1'|
|activities|`[String]`|List of `sk`s for activities that are associated with the facility. Note that activity `pk` should be able to be inferred from the orcs of the parent park|['dayuse::1', 'dayuse::2'] 
|activities|`[Primary Key]`|An array of primary keys of activities that happen at this facility|`[]`|
|isVisible|`Boolean`|Is the facility visible to the public?|`true`|
|timezone|[`Enum`](#timezone-enums)|The IANA string timezone identifier of the facility|'America/Vancouver'|
|location|`OSGeo`|Facility geospatial centroid.|`{type: "Point", coordinates: [lng, lat]}`|
|minMapZoom|`Number`|The smallest zoom level at which the object will appear|5|
|maxMapZoom|`Number`|The largest zoom level at which the object will appear|10|
|showOnMap|`Boolean`|Whether or not to allow this facility to be rendered on a map|`true`|
|imageUrl|`String`|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|adminNotes|`String`|Administrator notes to describe the data, will not be surfaced to the public|'This is an admin note'|
|searchTerms|`String`|Comma-separated list of terms OpenSearch can use to link searches to this data item|'Term 1, Term 2'|

## Activities
An activity is a specific experience or offering provided by BC Parks at one or many facilities (physical locations). They are ultimately defined by the type of experience combined with the list of [**facilities**](#facilities) they are offered at. If more than 1 of the same type of experience is offered at the same list of facilities, the activities are disambiguated with an `identifier`, i.e. 1, 2, 3...

Types of activities include but are not limited to: camping (frontcountry/backcountry/group), cabin use (frontcountry/backcountry), day-use (parking, trail passes, picnic shelters), boat launching, and canoe circuits.

Activities are at roughly the same level of data hierarchy as facilities. The reason for this is to group together different search mechanisms that users may take to find what they are looking for. Within a user's destination of choice ([**geozone**](#geozone)), the user may choose where they want to visit (facility) or what they want to do (activity). In cases where a user knows where they want to visit, for example, 'I want to go to Alouette Lake South Beach', the Alouette Lake South Beach facility shows the user what activities they can do there (day use parking, boat launching). In cases where a user knows what they want to do, for example 'I want to go backcountry camping in Cape Scott Park', the Cape Scott Backcountry Camping activity shows the user where they can go backcountry camping within the park. 

Activities and facilities form many-to-many relationships, but every activity must belong to at least 1 facility. The searching mechanism of the system as a whole will funnel users to activities, as they are the datatype that will drive the user to the level of data hierarchy where they are able to book specific experiences - [**products**](#products).

### Activity Properties

*NEW* Use the [activity config](https://github.com/bcgov/reserve-rec-api/blob/main/src/handlers/activities/configs.js) for the most up-to-date composition of the schema. The table below is more descriptive but may be out of date. The `config` file actually governs how the schema is currently enforced.

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|activity::\<acCollectionId>|'activity::bcparks_7'|
|sk|`String`|\<activityType>::\<activityId>|'dayuse::1'|
|collectionId|`String`|Activity collection ID|'bcparks_7'|
|orcs|`Number`|The ORCS number of the parent protected area|7|
|displayName|`String`|Display name for the activity|'Cheakamus Lake Day Use'|
|description|`String`|Description of the facility|'Describes the Cheakamus Lake Day Use activity'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'activity'|
|activityType|[`Enum`](#activitytype-enums)|The activity type (meta)|'dayuse'|
|activitySubType|[`Enum`](#subactivitytype-enums)|The type of activity type (meta)|'vehicleParking'|
|identifier|`Number`|Also `activityId`. Disambiguates the activity if there are many activities of a certain type within a protected area|1|
|activityId|`Number`|See `identifier`.|1|
|geozone|`String`| pk/sk of parent geozone separated by `#`|'subarea::7#1'|
|facilities|`[String]`|List of `sk`s for facilities that are associated with the activity. Note that facility `pk` should be able to be inferred from the orcs of the parent park|['parking::1', 'parking::2'] 
|isVisible|`Boolean`|Is the activity visible to the public?|`true`|
|imageUrl|String|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|searchTerms|`String`|A list of terms that OpenSearch can index to guide users to the activity|'[Helm Creek, Singing Creek]'|
|asminNotes|`String`|Administrative notes for the data that will not be surfaced.|'Notes on the data'|

## Products
A product is an instance of an activity with specific rules that govern that activity for a set period of time. Products control how [**inventory**](#inventory) is managed within the system. They are defined by their parent activity, the group of [**policies**](#policies) they abide by, and the span of time they are available for users.

### Product Structure

Each product serves as a **base configuration** that defines:
- **Default policies** (Booking, Party, Change, Fee) stored as full objects
- **Date-specific policy overrides** stored as a map of dates to policy IDs
- **Product metadata** (name, description, activity reference, etc.)

The product acts as a template from which **ProductDate** instances are generated. For most dates, the product's default policies are used directly (requiring no additional queries). For special dates (holidays, peak seasons, etc.), the date override map specifies alternative policies to apply.

### ProductDate Generation

When ProductDates are created:
1. System reads the Product's configuration
2. For each date:
   - If date is **NOT** in the override map → Use default policies (already full objects in Product)
   - If date **IS** in the override map → Query the override policies by ID
3. Creates a ProductDate record with all policy data denormalized (full objects)

This approach optimizes performance: ~95% of dates require zero queries since default policies are already stored as complete objects in the Product.

### Product Granularity

Products are finer-grained offerings compared to activities. They add definition to an activity to control how a user can experience/obtain the offering.

**Example:**
- **Activity:** "Cheakamus Lake Day Use" implies there are day-use offerings at Cheakamus Lake, but does not define when they are available, how many people can take advantage of the offering, what it costs, etc.
- **Products:** The activity has two products:
  - "Cheakamus Lake Day Use: Morning Pass"
  - "Cheakamus Lake Day Use: Afternoon Pass"

Each product has specific opening and closing times, days of the week, capacity limits, and other specific rules (defined through their policies) that govern how users can have a "Day Use" experience at "Cheakamus Lake".

### Base Product Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|product::\<orcs>::\<activityType>::\<activityId>|'product::7::dayuse::1'|
|sk|`String`|\<productId>::properties |'1::properties'|
|orcs|`Number`|The ORCS number of the parent protected area|7|
|displayName|`String`|Display name for the product|'Cheakamus Lake Day Use Pass (AM)'|
|description|`String`|Description of the product|'Morning parking pass for Cheakamus lake'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'product'|
|activity|`String`|Parent activity `sk`|'dayuse::1`|
|activityType|[`Enum`](#activitytype-enums)|The activity type (meta)|'dayuse'|
|subActivityType|[`Enum`](#subactivitytype-enums)|The type of activity type (meta)|'vehicleParking'|
|isPermitRequired|`Boolean`|Is a permit required to experience this product?|`true`|
|identifier|`Number`|Also `productId`. Disambiguates the product if there are many products within an activity|1|
|productId|`Number`|See `identifier`.|1|
|season|[`Enum`](#season-enums)|To be used to differentiate products that vastly change between seasons|`winter`|
|allocationType|[`Enum`](#inventory-allocationtype-enums)|Inventory allocation type (fixed or flex)|'flex'|
|baseCapacity|`Number`|Number of permits that can be issued for this product (if flex type)|49|
|isInventoryFinite|`Boolean`|Is the inventory controlled by the product part of an infinite pool?|`false`|
|isVisible|`Boolean`|Is this product currently surfaceable on the website?|`true`|
|status|[`Enum`](#facility-status-enums)|Open/closed/other status of the facility (or other destination where the product is offered). Differs from whether or not the product is currently requiring permits. |'open'|
|defaultPolicies|`Object`|Default policy objects (full) used for most dates. Contains bookingPolicy, changePolicy, partyPolicy, and feePolicy as complete objects.|{ bookingPolicy: {...}, changePolicy: {...}, partyPolicy: {...}, feePolicy: {...} }|
|dateOverrides|`Object`|Map of dates to policy IDs for date-specific overrides. Only dates with different policies are listed. Keys are ISO date strings, values are objects with policy ID references.|{ "2025-07-01": { feePolicyId: "fee_holiday_v1", changePolicyId: "change_restricted_v1" } }|
|imageUrl|'String'|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|

Sometimes product properties change with time, which is handled by [calendars](#calendars) and schedule building. Building a schedule results in date-specific products. See [scheduling](#scheduling) for more details.

## ProductDate (Date-Specific Products)

A **ProductDate** represents a single day's instance of a Product with all policies and rules fully resolved and denormalized for that specific date. ProductDates are generated from the base Product configuration and serve as the primary data structure for user bookings.

### Purpose and Design

ProductDates exist to:
- **Optimize query performance** - All policy data denormalized into a single record (no joins needed)
- **Enable date-specific variations** - Different policies on holidays, peak seasons, etc.
- **Track daily inventory** - Available capacity for each date
- **Snapshot policy state** - Preserves policy values at time of ProductDate creation

### Generation Process

ProductDates are created by reading the base Product configuration:

1. **System reads Product** with `defaultPolicies` and `dateOverrides`
2. **For each date in range:**
   - Check if date exists in `dateOverrides` map
   - **If NO override:** Copy `defaultPolicies` directly (zero queries, ~95% of dates)
   - **If HAS override:** Query the override policy IDs and fetch full policy objects (~5% of dates)
3. **Create ProductDate record** with all four policies as complete denormalized objects
4. **Initialize inventory** based on Product's `baseCapacity`

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|product::\<orcs>::\<activityType>::\<activityId>|'product::7::dayuse::1'|
|sk|`String`|\<productId>::\<shortDate>|'1::2024-12-02'|
|productId|`String`|Reference to parent Product|'camping_001'|
|date|`String`|ISO date string for this specific date|'2025-06-30'|
|**bookingPolicy**|**`Object`**|**Full denormalized Booking Policy object**|**`{ minStay: { days: 1 }, maxStay: { days: 14 }, resWindowType: "rolling", ... }`**|
|**changePolicy**|**`Object`**|**Full denormalized Change Policy object**|**`{ changeWindowDuration: { weeks: 2 }, inWindowNightsForfeit: 1, ... }`**|
|**partyPolicy**|**`Object`**|**Full denormalized Party Policy object**|**`{ minSize: 1, maxSize: 8, minOccupantAge: 18, ... }`**|
|**feePolicy**|**`Object`**|**Full denormalized Fee Policy object**|**`{ adultNightlyCampingFee: 35.00, baseReservationFee: 10.00, ... }`**|
|availableInventory|`Number`|Current available capacity for this date|15|
|totalInventory|`Number`|Total capacity for this date (from Product baseCapacity)|20|
|isAvailable|`Boolean`|Is this date currently bookable? (considers inventory, status, etc.)|`true`|
|status|[`Enum`](#facility-status-enums)|Override status for this specific date (if different from Product)|'open'|
|creationDate|`DateTime`|Timestamp when ProductDate was generated (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update (meta)|`2024-11-15T00:00:000Z`|

## Inventory
Inventory refers to the most granular level of detail an offering from BC Parks can have, that is, it cannot be further divided to be offered to more than 1 user at a time. Inventory typically includes the specific offering (exactly what the user gets) and a specific time where the offering is valid (exactly when the user gets it). A basic example of inventory might be a single tentpad for a single night at a specific campground:
```
Tentpad #43 at Rathtrevor Beach campground on 2024-08-15
```
 If this tentpad is claimed by a user, then it cannot be claimed by another user on the same date. There may be another tentpad available on that date, or Tentpad #43 may be available on a different day, but both of those possibilities refer to different inventory. Once claimed by a single user, inventory is unavailable for others.

If the same user also claims Tentpad #43 at Rathtrevor for the following two nights (2024-08-16 and 2024-08-17), that user now has claimed 3 inventory items total, one for each night of their projected stay (1 [Booking](#bookings): 1 [asset](#assets) for 3 nights).

Alternatively, if the same user instead claims Tentpad #44 and Tentpad #45 on the same night as Tentpad #43, that user still has claimed 3 inventory items total, though the inventory itself is different (3 [Bookings](#bookings): 3 [assets](#assets) for 1 night each). 

When it comes to inventory allocation, and looking at inventory availability, there are two different types of inventory to consider: fixed and flex.

* **Fixed Inventory**  refers to inventory of specific [assets](#assets) that cannot be freely exchanged between users during a user's [booking](#booking) dates. The system must allocate the same specific asset to that user for the duration of that user's stay. Typically, fixed inventory refers to physical assets, like a campsite. If the user wants to camp for 3 nights, they don't want to switch campsites part way through their stay. Therefore, the system must ensure that the inventory that the user claims for their stay all refers to the same campsite asset. The campground may have availability on all 3 nights, but not have the same single asset available for every night in question.
* **Flex Inventory** refers to inventory of non-specific assets or assets that can be freely exchanged between users during a user's booking dates. The system can be asset-agnostic when allocating inventory or checking availability on any given day. Flex inventory is typically conceptual inventory that exists only as needed. One example of flex inventory is the day-use capacity for a trail. The maximum capacity of the trail can be easily adjusted on different dates to suit park operator needs. Users can claim inventory (capacity units on any given day) until the trail capacity limit is reached. If a user wants to visit the trail 3 days in a row, the system only needs to ensure there is capacity available on each day, not whether the user has the same inventory for all 3 days.  Another counterintuitive example of flex inventory is backcountry reservations. Backcountry reservations 'guarantee' the user a tentpad at their destination, but they do not assign the user a specific asset, ie specific tentpad. Like the day-use example, backcountry reservation offerings have a daily capacity limit equal to the number of tentpads the offering includes. If a user wants to make a backcountry reservation for 3 consecutive days, the system does not have to ensure they are assigned the same tentpad for the duration of the user's visit. So long as there is availability on all of the days in their visit, the user can show up on their arrival date, pick any unoccupied tentpad, and they will not have to move for the duration of their stay.

## Assets
Assets are the non-temporal part of inventory. They can be something physical, like a tentpad (but not on any specific date) or conceptual, like trail capacity (again, not on any specific date). An asset persists year-round, meaning it isn't created or destroyed based on what time of year it is. An asset can be made available to users through a product, which makes an asset availability time-dependent (basically turning it into inventory). 

For example, a tentpad in a campground is physically persistent year-round, but the campground might only be open from May to September. A product makes the tentpad (asset) available between May and September (inventory), so a user can access the tentpad only when the campground is open, despite the asset always existing.

Physically permanent assets should be accompanied by a latitude and longitude. Other properties may be important depending on the type of asset in question: for example, it might be important to show a picture of a campsite.

In the future, assets may also be used to track resources that have less importance to reservations, like outhouses, fire rings, etc. 

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|asset::\<assetCollectionId>|asset::bcparks::7::vehicleParking::1|
|sk|`String`|\<assetType>::\<assetId>|parkingStall::1|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'asset'|
|assetCollectionId|`String`|Similar to [`gzCollectionId`](#geozone-collections)|'bcparks::7::vehicleParking::1'|
|displayName|`String`|Human readable name for the asset|'Parking Stall 1'|
|description|`String`|Human readable description of the asset|'It's the first parking stall'|
|assetType|[`Enum`](#assettype-enums)|The asset type (meta)|`parkingStall|
|identifier|`Number`|Also `assetId`. Disambiguates the asset if there are many assets of the same type within an assetCollection. |1|
|assetId|`Number`|See `identifier`|`|
|location|`OSGeo`|Asset geospatial centroid.|`{type: "Point", coordinates: [lng, lat]}`|
|minMapZoom|`Number`|The smallest zoom level at which the asset will appear|5|
|maxMapZoom|`Number`|The largest zoom level at which the asset will appear|10|
|showOnMap|`Boolean`|Whether or not to allow this asset to be rendered on a map|`true`|
|imageUrl|`String`|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|searchTerms|`String`|A list of terms that OpenSearch can index to guide users to the asset|'[Helm Creek, Singing Creek]'|

### Additional Asset Properties
In the case where an asset is a campsite (likely a common use for an asset), additional properties may be of interest to include. Some examples follow:
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|campsiteNumber|`Number`|The number of the campsite in the campground|1|
|campsiteLoopNumber|`Number`|The number of the campsite loop the campsite is a part of|1|
|campsiteType|`Enum`|List of campsite types|'regular'|
|hasPicnicTable|`Boolean`|Whether or not there is a picnic table with the campsite |`true`|
|hasFireRing|`Boolean`|Whether or not there is a fire ring with the campsite |`true`|
|hasSani|`Boolean`|Whether or not the campsite has a sanitation hookup|`false`|
|hasElec|`Boolean`|Whether or not the campsite has an electrical hookup|`false`|
|isWalkIn|`Boolean`|Whether or not the campsite is walk-in only|`false`|
|onCampgroundPerimeter|`Boolean`|Whether or not the campsite is on the edge of the campground (typically more popular)|`false`|
|onShoreline|`Boolean`|Whether or not the campsite is on the edge of a lake, the ocean, etc.|`false`|
|metersToPotWater|`Number`|Distance in meters to nearest potable water|16|
|metersToToilet|`Number`|Distance in meters to nearest toilet|34|
|metersToShower|`Number`|Distance in meters to nearest shower|34|
|rating|`Number`|Crowdsourced rating of the site|4.5|
|doubleSiteAssetKey|`PrimaryKey`|If the site is part of a double site, the pk/sk of the other site is listed here.|`{pk: asset::bcparks::193::loop1, sk: campsite::45 }`|

Naturally there is opportunity to make any number of custom properties with campsites or any other asset type to suit the needs of the system.

## Policies

Policies are rulesets that control how inventory is made available to users, how users can claim and exchange inventory, and how much users will pay for their inventory.

Certain policies are the same for many products, hence policies being their own entity rather than baked into the properties of products. This reusability reduces policy duplication from thousands to hundreds across the system.

### Policy Types

The system uses **four core policy types** that work together to define product behavior:

1. **[Booking Policy](#booking-policies)** - Controls when and how users can make reservations
   - Booking windows (rolling vs fixed)
   - Stay duration limits (min/max nights)
   - Check-in/check-out times
   - Special date intervals (holiday weekends)

2. **[Change Policy](#change-policies)** - Defines rules for modifying or cancelling reservations
   - Change/cancellation windows
   - Forfeited nights penalties
   - Change prohibition periods
   - Inventory re-release timing

3. **[Party Policy](#party-policies)** - Dictates party composition and size restrictions
   - Party size limits (min/max)
   - Age requirements for primary booker
   - Multi-unit booking limits
   - Vehicle restrictions

4. **[Fee Policy](#fee-policies)** - Defines all monetary charges
   - Nightly camping fees (can vary by age)
   - Reservation/booking fees
   - Change and cancellation fees
   - Additional charges (vehicles, deposits)
   - Discounts (seniors, special programs)

### Policy Structure in Products

Products reference policies in two ways:

- **Default Policies** - Stored as complete objects in the Product, used for ~95% of dates (zero additional queries needed)
- **Date Overrides** - Stored as policy IDs in a date map for special dates (holidays, peak seasons, etc.) that require different rules

When ProductDates are generated, the system resolves which policies apply to each date and denormalizes all policy data into the ProductDate record for optimal query performance.

### Policy Immutability and Versioning

Policies follow a **versioning model** rather than direct editing:
- Existing policies are never modified after being referenced by bookings
- New policy versions are created when rules need to change (e.g., "Summer Fee Policy v2")
- Products are updated to reference new policy versions
- Future ProductDates use the new version
- Existing reservations retain snapshotted values from old versions

This approach protects users from retroactive policy changes and maintains a clear audit trail.

### Root Policy Properties

*NEW* Use the [policy configs](https://github.com/bcgov/reserve-rec-api/blob/main/src/handlers/policies/configs.js) for the most up-to-date composition of the schemas. The tables below are more descriptive but may be out of date. The `config` file actually governs how the schemas is currently enforced.

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|policy::\<policyType>::\policyId|'policy::booking::1'|
|sk|`String`|v\<policyIdVersion> or `latest` |'v1' or `latest|
|schema|[`Enum`](#schema-enums)|The schema/datatype (meta)|'policy'|
|identifier|`Number`|Also policyId. Disambiguates the policy if there are many policies of the same policyType.|1|
|policyId|`Number`|See identifier|1|
|displayName|`String`|Display name for the policy|'Standard Day Use Parking and Trail (ALL DAY) Booking Policy'|
|description|`String`|Description of the policy|'This booking policy is for Day Use - ALL DAY parking and trail passes.'|
|policyIdVersion|`Number`|The version number of the current version of the `policyId`|1|
|creationDate|`DateTime`|Timestamp when policy was created|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update|`2024-11-15T00:00:000Z`|

### Booking Policies
Booking policies define how inventory is made available to users and how users are able to claim inventory. They control booking windows, stay duration limits, physical arrival/departure times, no-show handling, and special date requirements like holiday weekend minimums.

Some definitions as used in the property table below:
* **desired arrival date** pertains to the date on which a user would like to arrive for their experience. If the user is planning on going for multiple days, the desired arrival date is the first day in the string of days.
* **desired departure date** pertains to the date on which a user would like to leave from their experience. If the user is planning on going for multiple days, the desired departure date is the last day in the string of days. The desired departure date can be the same as the desired arrival date if the experience does not extend overnight, but it cannot be less than the desired arrival date.
* **reservation date** pertains to the date on which the reservation is being made by the user, not the desired dates for which the reservation is for. 

**Some fields are optional** - products use only the fields relevant to their booking model (day use passes vs camping vs group sites).

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|policyType|[`Enum`](#policyType-enums)|Policy type.|'booking'|
|minStay|`Duration`|The minimum duration a user is permitted to reserve at once. Stored as duration object (not converted to days).|`{days: 1}`|
|maxStay|`Duration`|The maximum duration a user is permitted to reserve at once. Stored as duration object (not converted to days).|`{days: 14}`|
|reservationWindowType|[`Enum`](#reservation-window-type-enums)|The type of advanced booking window: 'rolling' or 'fixed'|'rolling'|
|rollingWindowOpenDuration|`Duration`|If rolling reservation window type, the duration of time before 00:00 on the desired arrival date that reservations are open to make.|`{months: 4}`|
|fixedWindowOpenDate|`DateTime`|If fixed reservation window type, the datetime after which users are permitted to book. Used when `resWindowType` is 'fixed'. Includes timezone offset.|`2025-01-17T08:00:00.000-08:00`|
|rollingWindowCloseDuration|`Duration`|The duration of time before 00:00 on the desired arrival date that reservations must be made by. If negative values, the duration is applied AFTER 00:00. Must be less than `reservationWindowOpens`. Note that this may apply even in fixed window cases.|`{months: 4}`|
|reservationOpeningTime|`Time`|If provided, used as the time of day (24H) reservations open, overriding time of day set by `rollingWindowOpenDuration`|`{hour: 7}`|
|reservationClosingTime|`Time`|If provided, used as the time of day (24H) reservations close, overriding time of day set by `rollingWindowCloseDuration`|`{hour: 18}`|
|checkInTime|`Time`|The time of day (24H) after which users are permitted to physically arrive at their reserved site/inventory|`{hour: 14, minute: 30}`|
|checkOutTime|`Time`|The time of day (24H) by which users must have physically vacated/given up their inventory|`{hour: 11}`|
|noShowTime|`Duration`|Duration after the reservation start day begins (at 00:00) after which the user is considered a no-show|`{hours: 37}`|
|allDatesBookedIntervals|`Array of Arrays`|Array of date intervals where users must book ALL dates in the interval if their booking includes ANY date in that interval. Used for holiday weekends and special events. Each inner array represents one interval.|`[["2025-06-28","2025-06-29","2025-06-30","2025-07-01"], ["2025-08-30","2025-08-31","2025-09-01"]]`|
|timezone|[`Enum`](#timezones)|The timezone which will be used for all temporal calcuations|America/Vancouver|

**Note on Duration Objects:**
- Store as `{days: X}`, `{weeks: X}`, or `{months: X}` - do NOT convert to days
- Preserves user intent and avoids February/leap year calculation issues
- API will need to convert to days for calculations when needed

### Change Policies
Change policies define how users are able to change existing claims they may have on inventory. Cancellations fall within change policies as the user is still changing an existing claim they have by returning all their claimed inventory to the system. Fee + Change policies can likely be rolled into 1 policy type.

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|policyType|[`Enum`](#policyType-enums)|Policy type.|'change'|
|areChangesAllowed|`Boolean`|Is the user permitted to change their inventory?|`true`|
|changeWindowDuration|`Duration`|The duration prior to the first date of a booking where a user is penalized in addition to change fees for making changes to their inventory. Before this window, changes and cancellations receive a full refund less change fees|`{weeks: 2}`|
|changeProhibitionDelayDuration|`Duration`|The duration after creating or changing a booking that a user is forbidden from making further changes (discourages speculative booking). |`{weeks: 1}`|
|isRestrictedBookingWindowApplied|`Boolean`|Applies the Restricted Booking Window policy. Certain reservations that were made on the first day of inventory release may not change their arrival date. |`false`|
|rereleaseDelay|`Duration`|The duration after inventory is rereleased after a change or cancellation when it again becomes available to reserve by someone else, eg "next day at 7am" would have a `rereleaseDelay` of `{days: 1}` but would rely on the `openBookingTime` in the `bookingPolicy` to determine what hour of the day it actually becomes available to book.|`{days: 1}`|
|inWindowNightsForfeit|`Number`|The number of nights worth of fees forfeit in addition to cancellation fees if the user makes changes within the change window|1|
|sameDayNightsForfeit|`Number`|The number of nights worth of fees forfeit in addition to cancellation fees if the user makes changes on the same day of their scheduled arrival|2|
|isFeeWaivedInWindow|`Boolean`|Is the change fee waived if the user makes a change within the change window (applicable to canoe circuits)|`false`|

### Fee Policies
Fee policies define all monetary charges associated with a product, including nightly fees, reservation fees, change/cancellation fees, additional charges, and discounts. 

**All fields are optional** - products use only the fields relevant to their pricing model (free permits, flat-rate parking, age-based camping fees, etc.).

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|policyType|[`Enum`](#policyType-enums)|Policy type.|'fee'|
|isAcceptingPayment|`Boolean`|Does this product require payment? When `false`, product is completely free.|`true`|
|currency|`String`|Currency code. Always "CAD" for now. Payment provider handles foreign currency conversion.|`"CAD"`|
|unitType|`String`|Type of unit being reserved (should match across all policies)|'campsite'|
|adultNightlyCampingFee|`Number`|Fee per adult per night, in dollars|35.00|
|youthNightlyCampingFee|`Number`|Fee per youth per night, in dollars|17.50|
|childNightlyCampingFee|`Number`|Fee per child per night, in dollars|0.00|
|flatUsageFee|`Number`|Single charge for product use (not per night). Used for day-use parking, permits, etc.|10.00|
|baseReservationFee|`Number`|Flat fee charged once per booking|10.00|
|unitReservationFee|`Number`|Fee per unit being reserved. Formula: `totalReservationFee = baseReservationFee + (units × unitReservationFee)`|5.00|
|baseChangeFee|`Number`|Flat fee charged per booking modification|20.00|
|unitChangeFee|`Number`|Fee per unit instance being changed. Unit instance = 1 unit on 1 night. Formula: `totalChangeFee = baseChangeFee + (unitInstances × unitChangeFee)`|5.00|
|baseCancellationFee|`Number`|Flat fee charged per booking cancellation|25.00|
|unitCancellationFee|`Number`|Fee per unit being cancelled.|0.00|
|additionalVehicleFee|`Number`|Fee per additional vehicle beyond the first. First vehicle included by default (number of included vehicles stored at product level).|10.00|
|damageDeposit|`Number`|Refundable deposit amount. Handling of refund/forfeiture managed by specific offering.|200.00|
|maxUnitCharge|`Number`|Optional cap on charges per individual unit. Prevents excessive charges on long stays.|500.00|
|seniorDiscountPercent|`Number`|Percentage discount for seniors.|50|
|hasSSCFEDiscount|`Boolean`|Social Service Fee Exemption program. Allows specific users to receive fee waivers validated at park entry. |`false`|
|SSCFEChangeCharge|`Number`|Change fee for SSCFE users. May be reduction or waived fee. |10.00|
|feeRegisterKey|`Primary Key`|The `pk` and `sk` from Fee Register that corresponds to this fee policy (legacy system reference)|`{'pk': 'FEES::7', 'sk': 'Cheakamus Lake Campground::Backcountry Camping::Child'}`|

### Party Policies
Party policies define rules and restrictions for party composition and size. They control who can make bookings (age requirements), party size limits, unit allocation, vehicle restrictions, and special requirements like access point declarations.

**All fields are optional** - products use only the fields relevant to their party restrictions (simple campsites vs complex multi-unit bookings).

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|policyType|[`Enum`](#policyType-enums)|Policy type.|'party'|
|minSize|`Number`|Minimum total party size required. Used primarily for group sites requiring minimum attendance.|1|
|maxSize|`Number`|Maximum total party size allowed across all units in booking.|8|
|minOccupantAge|`Number`|Minimum age for PRIMARY BOOKER only (person making reservation). Children can be part of party even if below this age.|18|
|maxAdults|`Number`|Maximum number of adults allowed in entire booking (total across all units). Optional - used when age-based limits are needed.|12|
|maxYouthTotal|`Number`|Maximum number of youth allowed in entire booking (total across all units). Optional - used when age-based limits are needed.|8|
|maxChildTotal|`Number`|Maximum number of children allowed in entire booking (total across all units). Optional - used when age-based limits are needed.|6|
|maxUnitsPerBooking|`Number`|Maximum number of units that can be booked together. Controls adjacent sites/tent pads in single booking. Enables group camping or family multi-site bookings.|3|
|unitType|`String`|Type of unit being reserved (should match across all policies). Examples: "campsite", "tent pad", "cabin", "parking spot", "backcountry permit", "group site"|'campsite'|
|maxSizePerUnit|`Number`|Maximum party size per individual unit. Used when multiple units can be booked together. Optional - only needed for complex multi-unit offerings.|6|
|maxAdultsPerUnit|`Number`|Maximum adults per individual unit. Optional - only needed for complex multi-unit offerings.|4|
|maxYouthPerUnit|`Number`|Maximum youth per individual unit. Optional - only needed for complex multi-unit offerings.|4|
|maxChildPerUnit|`Number`|Maximum children per individual unit. Optional - only needed for complex multi-unit offerings.|3|
|maxVehicles|`Number`|Maximum vehicles allowed PER UNIT (not total). If booking multiple units, total vehicles = maxVehicles × numberOfUnits.|2|
|mustProvideAccessPoints|`Boolean`|Requires users to declare entry/exit points during booking. Used for backcountry sites, remote locations, safety tracking.|`false`|


## Permits (not yet used)
A permit is a document that captures inventory and assigns it to a specific user. It can be thought of a receipt or other proof of purchase that grants a user permission to use a specific asset on a specific date. It also doubles as an administrative record of which inventory items were claimed on which dates and by whom. 

**Asset** -> available on a specific date -> **Inventory** -> claimed by a specific user -> **Permit**

## Booking
A booking is a group of permits held by the same user for the same asset/inventory that span either a single date or many continuous dates.

Examples:
* Tentpad #43 at Rathtrevor Beach campground from 2024-08-15 to 2024-08-17 (3 nights, 3 inventory/permits, 1 fixed asset)
* One day-use pass for Joffre Lakes on 2024-07-22 (1 day, 1 inventory/permit, 1 flex asset)
* One tentpad at Wedgemount Lake campground (backcountry reservation) from 2024-08-15 to 2024-08-17 (3 nights, 3 inventory/permits, 1 flex asset)

# Scheduling
All of the previous datatypes primarily handle cases where data is static - that is, it does not change with time. In reality in a reservation system, properties like availability, cost, capacity, and others are in constant fluctuation. The reservation needs a way to keep track of these temporal properties and their relationships to static properties and datatypes.

As defined by [inventory](#inventory), it is predicted that the shortest interval that temporal properties can change between is **1 day**. Therefore, this implies that the properties of a single asset/product cannot have more than 1 value for any given day, and our scheduling system must deal in **days**.

Note: an example of a case where properties appear to change more than once per day might be the AM/PM day use passes for a day use area like Cheakamus. For the same 'assets' (parking spaces), the policies change during the day (AM capacity is only available in the morning, PM only in the afternoon). In this case, AM and PM offerings should be broken into their own products, such that each day has 2 offerings (AM or PM) but the properties of either do not change throughout the day (AM window is from 7am-12pm/1pm, PM window is from 12pm/1pm-dusk). Importantly, the assets and the durations they are offered for (inventory) managed by each product **have no overlap**.

## Calendar
A calendar is a data concept that allows for more granular control over the properties of a [product](#product) over a fixed period of time. It allows for system administrator to change how a product is offered on a predefined schedule if a product's properties change depending on the date, day of week, season, etc. 

At its core, a calendar contains a start date, an end date, and a [schedule](#schedule-properties) that contains any deviations from the base product properties that occur on any day in between the start and end dates. The schedule properties on a given day will overwrite the base product properties on that given day. 

Once a calendar is defined, the `buildSchedule` function can be run with the API to build out the calendar into [one product item for every day](#specific-date-product-properties) it is offered between the start date and end date. These date-specific products will be what the user looks at to determine day-to-day availability of a certain product. They are analogous to the `reservations` object used in Day Use Pass. For every date between the start and end date inclusive, the `buildSchedule` function looks for that date in the calendar schedule. If the calendar contains changes on that date, the date-specific product item will contain those changes (essentially overwriting the base product properties). In cases where properties are not changed by the calendar, or where dates are not present in the calendar, the base product properties will be copied into the date-specific product.

The overwrite currently is just a basic object merge with the schedule properties taking precedence over the base product. 

For example, some day use passes are only offered on weekends and holidays. In this case, the base product properties would define what the day use offering is like on the weekends and holidays. The calendar would contain the start and end date for the season, and a schedule where every non-holiday weekday has `isPermitRequired: false`. When the schedule is built, only dates where `isPermitRequired: true` will be built into date-specific products. 

### Calendar Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|calendar::\<orcs>::\<activityType>::\<activityId>|'calendar::7::dayuse::1'|
|sk|`String`|\<productId>::\<startDate>|'1::2024-12-10'|
|orcs|`Number`|The ORCS number of the parent protected area|7|
|schema|`String` or `Enum`|The schema/data type (meta)|'calendar'|
|activity|`String`|Parent activity `sk`|'dayuse::1`|
|activityId|`Number`|ActivityId of the parent activity|1|
|activityType|`String` or `Enum`|The activity type (meta)|'dayuse'|
|startDate|`ISODate`|The start date of the calendar|2024-12-10|
|endDate|`ISODate`|The end date of the calendar|2025-02-15|
|schedule|`Schedule`|See [schedule properties](#schedule-properties)|{Schedule}|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|

### Schedule Properties
A schedule is a complex object where each key is an `ISODate` between `startDate` and `endDate`. If the base product properties deviate on an `ISODate`, the property with that `ISODate` key contains a sub-object with all the deviations.

**Example**
```
schedule: {
	2024-12-12: {
		isPermitRequired: false;
	},
	2024-12-13: {
		isPermitRequired: false;
	},
	2024-12-15: {
		baseCapacity: 250;
		description: 'Base capacity changed to account for expected change in demand to visit this facility';
	}
	
}
```
## Timezones
BC has [4 timezones](https://en.wikipedia.org/wiki/Time_in_Canada#/media/File:Canada_time_zone_map_-_en.svg):
|**Abbreviation**|**IANA String**|
|---|---|
|`PST/PDT`|`America/Vancouver`|
|`MST/MDT`|`America/Edmonton`|
|`MST`|`America/Fort_Nelson`|
|`MST`|`America/Creston`|
All reservations are currently done in `America/Vancouver` regardless of location.
`America/Creston` is rarely used and can be interchanged with `America/Fort_Nelson` since they share the same patterns.

# Users
Some projected user properties for users of all types within the system.
### User Contact Information
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|user::\<userId>|'user::745y2934927374'|
|sk|`String`|'information'|'information'|
|userId|`String`|Unique user id, likely generated by cognito|'745y2934927374'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'userInfo'|
|userName|`String`|Display name for the user|'Bruce Wayne'|
|role|[`Enum`](#user-role-enums)|The permissions role of the user| 'public'|
|email|`String`|User contact email|'bruce@waynetech.com'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|

### User Booking History
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|user::\<userId>|'user::745y2934927374'|
|sk|`String`|'bookings::\<year>'|'bookings::2024'|
|year|`Number`|Year of interest|2024|
|userId|`String`|Unique user id, likely generated by cognito|'745y2934927374'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'userBookings'|
|bookings|`[PrimaryKey]`|An array of booking keys to date of the year of interest|[]|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|



# Data Model
Written: 2024-11-15 
Updated: 2025-01-16
Author: Team Osprey

**Note** this data model is a work-in-progress  and is subject to change at any time.

[MURAL WIP](https://app.mural.co/t/bcparks2575/m/dds5274/1731535677616/06b2ecf8407b6736c15629da1a05a057b5f49f86)

### Goal
The goal of this document is to outline the datapoints that will most likely be necessary to move forward with PRDT reservation system as a whole.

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
Should start with the name of the datatype schema, and be followed by a collection identifier. Properties should be connected by a double colon `::`. See [schemas](#schemas) for more information.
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

The data model for PRDT contains the following data types, which will be explained thoroughly in the following sections:

 * Protected Areas
 * Geozones
 * Facilities
 * Activities
 * Products
 * Policies
 * Assets
 * Inventory
 * Permits

A visual representation of the data model can be found in this [**Mural**](https://app.mural.co/t/bcparks2575/m/dds5274/1731535677616/06b2ecf8407b6736c15629da1a05a057b5f49f86).

## Protected Areas
Also known as 'parks' these data types are the backbone of the data model and are uniquely defined by the ORCS of the park. The concept of a protected area is shared by several areas of BC Parks so this definition is analogous to those pre-understood concepts.

### Protected Area Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|'protectedArea'|'protectedArea'|
|sk|`String`|\<orcs>|'1'|
|orcs|`Number`|The ORCS number of the protected area|1|
|displayName|`String`|Display name synced from name data register|'Strathcona Provincial Park'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'protectedArea'|
|location|`OSGeo`|Protected area centroid, synced from CMS|`{type: "Point", coordinates: [lng, lat]}`|
|boundary|`OSGeo`|Protected area polygon or multipolygon boundary synced from Tantalis (only available in OpenSearch)|`{type: "Polygon", coordinates: [[[]]]}`|
|boundaryUrl|`String`|Url linking to an S3 storage bucket containing the geospatial information|''|
|timezone|[`Enum`](#timezone-enums)|The IANA string timezone identifier of the place|'America/Vancouver'|
|minMapZoom|`Number`|The smallest zoom level at which the object will appear|5|
|maxMapZoom|`Number`|The largest zoom level at which the object will appear|10|
|imageUrl|`String`|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|adminNotes|`String`|Administrator notes to describe the data, will not be surfaced to the public|'This is an admin note'|
|searchTerms|`String`|Comma-separated list of terms OpenSearch can use to link searches to this data item|'Term 1, Term 2'|

## Geozones
A geozone is a physical region within a park defined by a bounding box that groups [**facilities**](#facilities) and/or [**activities**](#activities) (and other future geolocated data concepts) that are interrelated. [**Protected areas**](#protectedareas) can be large and have vast areas with no features of interest. Geozones are spatial regions of the province that focus on areas of interest. They can be used for a variety of functions: for the public, geozones can group together facilities and activities that are all related to a common experience, like all the trails and campgrounds within Strathcona Park that relate to the Bedwell and Cream lakes experience. For administrative users, geozones can group together features that are all managed by the same bundle. Geozones vary in size, but efforts are made to group interrelated features such that they can all be viewed on the same map while retaining enough detail to accurately convey relationships in distance, size, and proximity. They can be used to create powerful and highly customized data searching and collecting experiences.

Geozones as defined by this project may share some similarities with other data concepts labelled 'subareas' from other data sources in BC Parks, but this geozone concept is not directly related to any preexisting data concept. 

#### Geozone Collections
Since geozones can be user-defined, there exists a need to differentiate groups of geozones from one another based on their intended audience. A particular group of geozones may be used by BC Parks to drive public searches to certain experiences that are made up of groups of features. Using the previous example of Bedwell Lakes, a geozone that encapsulates all the trails, parking lots, campgrounds and other data items that define the 'Bedwell Lakes' experience can be used as a landing zone for public users who start their query with 'bedwell'. Similar geozones can be used to drive users to the other 'experiences' offered at Strathcona, or even at other protected areas entirely. 

In the example above, the collection of all geozones across all protected areas that may contain reservable features for BC Parks would have its own collection, which could be further differentiated by incorporating the `orcs` of the parent protected area.

Geozones are partitioned based on their geozone collection to maintain higher cardinality in DynamoDB. The `pk` structure of a BC Parks geozone collection may look something like:

```
pk: geozone::bcparks_7
```
Querying for the above will cheaply return all geozones relating to `orcs=7` (Garibaldi Park), allowing front ends to create home pages for protected areas that easily route into areas of the protected area that users actually care about. 

A user with an account may want to define custom geozones for geospatial areas that are interesting only to them. DynamoDB can partition these geozones into their own geozone collections that may look something like:
```
pk: geozone::user_<userId>
```
High cardinality enables DynamoDB to decouple the size of the database from its ability to quickly and efficiently return queries. In other words, it improves scalability. 

Note that the collection ID may not have characters typically reserved in URLs. as the `gzCollectionId` will be used in API URLs.

### Geozone Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|geozone::\<gzCollectionId>|'geozone::bcparks::7'|
|sk|`String`|\<geozoneId>|'1'|
|gzCollectionId|`String`|See [geozone collections](#geozone-collections)|'bcparks_7`
|orcs|`Number`|The ORCS number of the parent protected area, if applicable|7|
|displayName|`String`|Display name for the geozone|'Cheakamus Lake Area'|
|description|`String`|Description of the geozone|'Describes the Cheakamus Lake area'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'geozone'|
|identifier|`Number`|Also `geozoneId`. Disambiguates the geozone if there are many geozones within a single geozone collection.|1|
|geozoneId|`Number`|See `identifier`|1|
|location|`OSGeo`|Geozone centroid, synced from CMS|`{type: "Point", coordinates: [lng, lat]}`|
|envelope|`OSGeo`|Geozone bounding box (only available in OpenSearch)|`{type: "Envelope", coordinates: [[[]]]}`|
|timezone|[`Enum`](#timezone-enums)|The IANA string timezone identifier of the geozone. A single timezone must be picked if the geozone crosses timezone boundaries.|'America/Vancouver'|
|isVisible|`Boolean`|Is the geozone visible to the public?|`true`|
|minMapZoom|`Number`|The smallest zoom level at which the object will appear|5|
|maxMapZoom|`Number`|The largest zoom level at which the object will appear|10|
|facilities|`[String]`|A list of `sk`s of facilities belonging to the subarea (facility `pk` can be inferred)|[parking::1, parking::2, trail::1]|
|activities|`[String]`|A list of `sk`s of activities belonging to the subarea (activity`pk` can be inferred)|[dayuse::1, dayuse::2]|
|imageUrl|`String`|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|adminNotes|`String`|Administrator notes to describe the data, will not be surfaced to the public|'This is an admin note'|
|searchTerms|`String`|Comma-separated list of terms OpenSearch can use to link searches to this data item|'Term 1, Term 2'|

## Facilities
A facility is a specific physical location defined by a geographical latitude and longitude. This makes a facility similar in definition to a  [**geozone**](#geozone), but on a more granular scale. They typically refer to a man-made feature like a trail, parking-lot, campground, or viewpoint, but they may be used in the future to also refer to a natural feature like a lake or mountain. They generally support  [**activities**](#activities) that park users may be interested in and usually refer to the location where the user can enjoy such activities. One facility may support none-to-many activities. Users may need permission to visit, stay at, or otherwise use certain facilities. 

Similar to geozones, facilities may have some similarities to preexisting data concepts within BC Parks, but they are entirely their own concept within this data model.

#### Facility Collections
Like [geozone collections](#geozone-collections), facilities can be user-defined, so there exists a need to differentiate groups of facilities from one another based on their intended audience. The facility collection ID used for BC Parks facilities is `bcparks_<orcs>` where `<orcs>` is typically the orcs of the related park but may be a different identifier if the orcs doesn't sufficiently encapsulate the intended collection.

Note that `fcCollectionId` & faciltyType must not include any URL reserved characters as they will be used in API URLs.

### Facility Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|facility::\<fcCollectionId>|'facility::7'|
|sk|`String`|\<facilityType>::\<facilityId>|'parking::1'|
|fcCollectionId|`String`|See [facility collections](#facility-collections)|bcparks_7
|orcs|`Number`|The ORCS number of the parent protected area|7|
|displayName|`String`|Display name for the facility|'Cheakamus Lake Trailhead Parking Lot'|
|description|`String`|Description of the facility|'Describes the Cheakamus Lake Trailhead Parking Lot'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'facility'|
|facilityType|[`Enum`](#facilitytype-enums)|The facility type (meta)|'parking'|
|facilitySubType|[`Enum`](#facilitysubtype-enums)|The facility subtype (meta)|'overflowParking'|
|location|`OSGeo`|Facility centroid, synced from CMS|`{type: "Point", coordinates: [lng, lat]}`|
|address|`String`|Street address of the facility - used for map routing|'Cheakamus Lake Rd, Whistler, BC V0N 1B1'|
|identifier|`Number`|Also `facilityId`. Disambiguates the facility if there are many facilities of a certain type within a protected area|1|
|facilityId|`Number`|See `identifier`|1|
|geozone|`String`| pk/sk of parent geozone separated by `#`|'subarea::7#1'|
|activities|`[String]`|List of `sk`s for activities that are associated with the facility. Note that activity `pk` should be able to be inferred from the orcs of the parent park|['dayuse::1', 'dayuse::2'] 
|isVisible|`Boolean`|Is the facility visible to the public?|`true`|
|timezone|[`Enum`](#timezone-enums)|The IANA string timezone identifier of the facility|'America/Vancouver'|
|location|`OSGeo`|Facility geospatial centroid.|`{type: "Point", coordinates: [lng, lat]}`|
|minMapZoom|`Number`|The smallest zoom level at which the object will appear|5|
|maxMapZoom|`Number`|The largest zoom level at which the object will appear|10|
|showOnMap|`Boolean`|Whether or not to allow this facility to be rendered on a map|`true`|
|imageUrl|`String`|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|adminNotes|`String`|Administrator notes to describe the data, will not be surfaced to the public|'This is an admin note'|
|searchTerms|`String`|Comma-separated list of terms OpenSearch can use to link searches to this data item|'Term 1, Term 2'|

## Activities
An activity is a specific experience or offering provided by BC Parks at one or many facilities (physical locations). They are ultimately defined by the type of experience combined with the list of [**facilities**](#facilities) they are offered at. If more than 1 of the same type of experience is offered at the same list of facilities, the activities are disambiguated with an `identifier`, i.e. 1, 2, 3...

Types of activities include but are not limited to: camping (frontcountry/backcountry/group), cabin use (frontcountry/backcountry), day-use (parking, trail passes, picnic shelters), boat launching, and canoe circuits.

Activities are at roughly the same level of data hierarchy as facilities. The reason for this is to group together different search mechanisms that users may take to find what they are looking for. Within a user's destination of choice ([**geozone**](#geozone)), the user may choose where they want to visit (facility) or what they want to do (activity). In cases where a user knows where they want to visit, for example, 'I want to go to Alouette Lake South Beach', the Alouette Lake South Beach facility shows the user what activities they can do there (day use parking, boat launching). In cases where a user knows what they want to do, for example 'I want to go backcountry camping in Cape Scott Park', the Cape Scott Backcountry Camping activity shows the user where they can go backcountry camping within the park. 

Activities and facilities form many-to-many relationships, but every activity must belong to at least 1 facility. The searching mechanism of the system as a whole will funnel users to activities, as they are the datatype that will drive the user to the level of data hierarchy where they are able to book specific experiences -, [**products**](#products).

### Activity Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|activity::\<acCollectionId>|'activity::bcparks_7'|
|sk|`String`|\<activityType>::\<activityId>|'dayuse::1'|
|acCollectionId|`String`|Activity collection ID|'bcparks_7'|
|orcs|`Number`|The ORCS number of the parent protected area|7|
|displayName|`String`|Display name for the activity|'Cheakamus Lake Day Use'|
|description|`String`|Description of the facility|'Describes the Cheakamus Lake Day Use activity'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'activity'|
|activityType|[`Enum`](#activitytype-enums)|The activity type (meta)|'dayuse'|
|activitySubType|[`Enum`](#subactivitytype-enums)|The type of activity type (meta)|'vehicleParking'|
|identifier|`Number`|Also `activityId`. Disambiguates the activity if there are many activities of a certain type within a protected area|1|
|activityId|`Number`|See `identifier`.|1|
|geozone|`String`| pk/sk of parent geozone separated by `#`|'subarea::7#1'|
|facilities|`[String]`|List of `sk`s for facilities that are associated with the activity. Note that facility `pk` should be able to be inferred from the orcs of the parent park|['parking::1', 'parking::2'] 
|isVisible|`Boolean`|Is the activity visible to the public?|`true`|
|imageUrl|String|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|searchTerms|`String`|A list of terms that OpenSearch can index to guide users to the activity|'[Helm Creek, Singing Creek]'|
|asminNotes|`String`|Administrative notes for the data that will not be surfaced.|'Notes on the data'|

## Products
A product is an instance of an activity with specific rules that govern that activity for a set period of time. Products control how [**inventory**](#inventory) is managed within the system. They are defined by their parent activity, the group of [**policies**](#policies) they abide by, and the span of time they are available for users.

### Product Structure

Each product serves as a **base configuration** that defines:
- **Default policies** (Booking, Party, Change, Fee) stored as full objects
- **Date-specific policy overrides** stored as a map of dates to policy IDs
- **Product metadata** (name, description, activity reference, etc.)

The product acts as a template from which **ProductDate** instances are generated. For most dates, the product's default policies are used directly (requiring no additional queries). For special dates (holidays, peak seasons, etc.), the date override map specifies alternative policies to apply.

### ProductDate Generation

When ProductDates are created:
1. System reads the Product's configuration
2. For each date:
   - If date is **NOT** in the override map → Use default policies (already full objects in Product)
   - If date **IS** in the override map → Query the override policies by ID
3. Creates a ProductDate record with all policy data denormalized (full objects)

This approach optimizes performance: ~95% of dates require zero queries since default policies are already stored as complete objects in the Product.

### Product Granularity

Products are finer-grained offerings compared to activities. They add definition to an activity to control how a user can experience/obtain the offering.

**Example:**
- **Activity:** "Cheakamus Lake Day Use" implies there are day-use offerings at Cheakamus Lake, but does not define when they are available, how many people can take advantage of the offering, what it costs, etc.
- **Products:** The activity has two products:
  - "Cheakamus Lake Day Use: Morning Pass"
  - "Cheakamus Lake Day Use: Afternoon Pass"

Each product has specific opening and closing times, days of the week, capacity limits, and other specific rules (defined through their policies) that govern how users can have a "Day Use" experience at "Cheakamus Lake".

### Base Product Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|product::\<orcs>::\<activityType>::\<activityId>|'product::7::dayuse::1'|
|sk|`String`|\<productId>::properties |'1::properties'|
|orcs|`Number`|The ORCS number of the parent protected area|7|
|displayName|`String`|Display name for the product|'Cheakamus Lake Day Use Pass (AM)'|
|description|`String`|Description of the product|'Morning parking pass for Cheakamus lake'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'product'|
|activity|`String`|Parent activity `sk`|'dayuse::1`|
|activityType|[`Enum`](#activitytype-enums)|The activity type (meta)|'dayuse'|
|subActivityType|[`Enum`](#subactivitytype-enums)|The type of activity type (meta)|'vehicleParking'|
|isPermitRequired|`Boolean`|Is a permit required to experience this product?|`true`|
|identifier|`Number`|Also `productId`. Disambiguates the product if there are many products within an activity|1|
|productId|`Number`|See `identifier`.|1|
|season|[`Enum`](#season-enums)|To be used to differentiate products that vastly change between seasons|`winter`|
|allocationType|[`Enum`](#inventory-allocationtype-enums)|Inventory allocation type (fixed or flex)|'flex'|
|baseCapacity|`Number`|Number of permits that can be issued for this product (if flex type)|49|
|isInventoryFinite|`Boolean`|Is the inventory controlled by the product part of an infinite pool?|`false`|
|isVisible|`Boolean`|Is this product currently surfaceable on the website?|`true`|
|status|[`Enum`](#facility-status-enums)|Open/closed/other status of the facility (or other destination where the product is offered). Differs from whether or not the product is currently requiring permits. |'open'|
|defaultPolicies|`Object`|Default policy objects (full) used for most dates. Contains bookingPolicy, changePolicy, partyPolicy, and feePolicy as complete objects.|{ bookingPolicy: {...}, changePolicy: {...}, partyPolicy: {...}, feePolicy: {...} }|
|dateOverrides|`Object`|Map of dates to policy IDs for date-specific overrides. Only dates with different policies are listed. Keys are ISO date strings, values are objects with policy ID references.|{ "2025-07-01": { feePolicyId: "fee_holiday_v1", changePolicyId: "change_restricted_v1" } }|
|imageUrl|'String'|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|

Sometimes product properties change with time, which is handled by [calendars](#calendars) and schedule building. Building a schedule results in date-specific products. See [scheduling](#scheduling) for more details.

## ProductDate (Date-Specific Products)

A **ProductDate** represents a single day's instance of a Product with all policies and rules fully resolved and denormalized for that specific date. ProductDates are generated from the base Product configuration and serve as the primary data structure for user bookings.

### Purpose and Design

ProductDates exist to:
- **Optimize query performance** - All policy data denormalized into a single record (no joins needed)
- **Enable date-specific variations** - Different policies on holidays, peak seasons, etc.
- **Track daily inventory** - Available capacity for each date
- **Snapshot policy state** - Preserves policy values at time of ProductDate creation

### Generation Process

ProductDates are created by reading the base Product configuration:

1. **System reads Product** with `defaultPolicies` and `dateOverrides`
2. **For each date in range:**
   - Check if date exists in `dateOverrides` map
   - **If NO override:** Copy `defaultPolicies` directly (zero queries, ~95% of dates)
   - **If HAS override:** Query the override policy IDs and fetch full policy objects (~5% of dates)
3. **Create ProductDate record** with all four policies as complete denormalized objects
4. **Initialize inventory** based on Product's `baseCapacity`

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|product::\<orcs>::\<activityType>::\<activityId>|'product::7::dayuse::1'|
|sk|`String`|\<productId>::\<shortDate>|'1::2024-12-02'|
|productId|`String`|Reference to parent Product|'camping_001'|
|date|`String`|ISO date string for this specific date|'2025-06-30'|
|**bookingPolicy**|**`Object`**|**Full denormalized Booking Policy object**|**`{ minStay: { days: 1 }, maxStay: { days: 14 }, resWindowType: "rolling", ... }`**|
|**changePolicy**|**`Object`**|**Full denormalized Change Policy object**|**`{ changeWindowDuration: { weeks: 2 }, inWindowNightsForfeit: 1, ... }`**|
|**partyPolicy**|**`Object`**|**Full denormalized Party Policy object**|**`{ minSize: 1, maxSize: 8, minOccupantAge: 18, ... }`**|
|**feePolicy**|**`Object`**|**Full denormalized Fee Policy object**|**`{ adultNightlyCampingFee: 35.00, baseReservationFee: 10.00, ... }`**|
|availableInventory|`Number`|Current available capacity for this date|15|
|totalInventory|`Number`|Total capacity for this date (from Product baseCapacity)|20|
|isAvailable|`Boolean`|Is this date currently bookable? (considers inventory, status, etc.)|`true`|
|status|[`Enum`](#facility-status-enums)|Override status for this specific date (if different from Product)|'open'|
|creationDate|`DateTime`|Timestamp when ProductDate was generated (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update (meta)|`2024-11-15T00:00:000Z`|

## Inventory
Inventory refers to the most granular level of detail an offering from BC Parks can have, that is, it cannot be further divided to be offered to more than 1 user at a time. Inventory typically includes the specific offering (exactly what the user gets) and a specific time where the offering is valid (exactly when the user gets it). A basic example of inventory might be a single tentpad for a single night at a specific campground:
```
Tentpad #43 at Rathtrevor Beach campground on 2024-08-15
```
 If this tentpad is claimed by a user, then it cannot be claimed by another user on the same date. There may be another tentpad available on that date, or Tentpad #43 may be available on a different day, but both of those possibilities refer to different inventory. Once claimed by a single user, inventory is unavailable for others.

If the same user also claims Tentpad #43 at Rathtrevor for the following two nights (2024-08-16 and 2024-08-17), that user now has claimed 3 inventory items total, one for each night of their projected stay (1 [Booking](#bookings): 1 [asset](#assets) for 3 nights).

Alternatively, if the same user instead claims Tentpad #44 and Tentpad #45 on the same night as Tentpad #43, that user still has claimed 3 inventory items total, though the inventory itself is different (3 [Bookings](#bookings): 3 [assets](#assets) for 1 night each). 

When it comes to inventory allocation, and looking at inventory availability, there are two different types of inventory to consider: fixed and flex.

* **Fixed Inventory**  refers to inventory of specific [assets](#assets) that cannot be freely exchanged between users during a user's [booking](#booking) dates. The system must allocate the same specific asset to that user for the duration of that user's stay. Typically, fixed inventory refers to physical assets, like a campsite. If the user wants to camp for 3 nights, they don't want to switch campsites part way through their stay. Therefore, the system must ensure that the inventory that the user claims for their stay all refers to the same campsite asset. The campground may have availability on all 3 nights, but not have the same single asset available for every night in question.
* **Flex Inventory** refers to inventory of non-specific assets or assets that can be freely exchanged between users during a user's booking dates. The system can be asset-agnostic when allocating inventory or checking availability on any given day. Flex inventory is typically conceptual inventory that exists only as needed. One example of flex inventory is the day-use capacity for a trail. The maximum capacity of the trail can be easily adjusted on different dates to suit park operator needs. Users can claim inventory (capacity units on any given day) until the trail capacity limit is reached. If a user wants to visit the trail 3 days in a row, the system only needs to ensure there is capacity available on each day, not whether the user has the same inventory for all 3 days.  Another counterintuitive example of flex inventory is backcountry reservations. Backcountry reservations 'guarantee' the user a tentpad at their destination, but they do not assign the user a specific asset, ie specific tentpad. Like the day-use example, backcountry reservation offerings have a daily capacity limit equal to the number of tentpads the offering includes. If a user wants to make a backcountry reservation for 3 consecutive days, the system does not have to ensure they are assigned the same tentpad for the duration of the user's visit. So long as there is availability on all of the days in their visit, the user can show up on their arrival date, pick any unoccupied tentpad, and they will not have to move for the duration of their stay.

## Assets
Assets are the non-temporal part of inventory. They can be something physical, like a tentpad (but not on any specific date) or conceptual, like trail capacity (again, not on any specific date). An asset persists year-round, meaning it isn't created or destroyed based on what time of year it is. An asset can be made available to users through a product, which makes an asset availability time-dependent (basically turning it into inventory). 

For example, a tentpad in a campground is physically persistent year-round, but the campground might only be open from May to September. A product makes the tentpad (asset) available between May and September (inventory), so a user can access the tentpad only when the campground is open, despite the asset always existing.

Physically permanent assets should be accompanied by a latitude and longitude. Other properties may be important depending on the type of asset in question: for example, it might be important to show a picture of a campsite.

In the future, assets may also be used to track resources that have less importance to reservations, like outhouses, fire rings, etc. 

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|asset::\<assetCollectionId>|asset::bcparks::7::vehicleParking::1|
|sk|`String`|\<assetType>::\<assetId>|parkingStall::1|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'asset'|
|assetCollectionId|`String`|Similar to [`gzCollectionId`](#geozone-collections)|'bcparks::7::vehicleParking::1'|
|displayName|`String`|Human readable name for the asset|'Parking Stall 1'|
|description|`String`|Human readable description of the asset|'It's the first parking stall'|
|assetType|[`Enum`](#assettype-enums)|The asset type (meta)|`parkingStall|
|identifier|`Number`|Also `assetId`. Disambiguates the asset if there are many assets of the same type within an assetCollection. |1|
|assetId|`Number`|See `identifier`|`|
|location|`OSGeo`|Asset geospatial centroid.|`{type: "Point", coordinates: [lng, lat]}`|
|minMapZoom|`Number`|The smallest zoom level at which the asset will appear|5|
|maxMapZoom|`Number`|The largest zoom level at which the asset will appear|10|
|showOnMap|`Boolean`|Whether or not to allow this asset to be rendered on a map|`true`|
|imageUrl|`String`|Url to an image representing the object|'https://picsum.photos/500'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|
|searchTerms|`String`|A list of terms that OpenSearch can index to guide users to the asset|'[Helm Creek, Singing Creek]'|

### Additional Asset Properties
In the case where an asset is a campsite (likely a common use for an asset), additional properties may be of interest to include. Some examples follow:
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|campsiteNumber|`Number`|The number of the campsite in the campground|1|
|campsiteLoopNumber|`Number`|The number of the campsite loop the campsite is a part of|1|
|campsiteType|`Enum`|List of campsite types|'regular'|
|hasPicnicTable|`Boolean`|Whether or not there is a picnic table with the campsite |`true`|
|hasFireRing|`Boolean`|Whether or not there is a fire ring with the campsite |`true`|
|hasSani|`Boolean`|Whether or not the campsite has a sanitation hookup|`false`|
|hasElec|`Boolean`|Whether or not the campsite has an electrical hookup|`false`|
|isWalkIn|`Boolean`|Whether or not the campsite is walk-in only|`false`|
|onCampgroundPerimeter|`Boolean`|Whether or not the campsite is on the edge of the campground (typically more popular)|`false`|
|onShoreline|`Boolean`|Whether or not the campsite is on the edge of a lake, the ocean, etc.|`false`|
|metersToPotWater|`Number`|Distance in meters to nearest potable water|16|
|metersToToilet|`Number`|Distance in meters to nearest toilet|34|
|metersToShower|`Number`|Distance in meters to nearest shower|34|
|rating|`Number`|Crowdsourced rating of the site|4.5|
|doubleSiteAssetKey|`PrimaryKey`|If the site is part of a double site, the pk/sk of the other site is listed here.|`{pk: asset::bcparks::193::loop1, sk: campsite::45 }`|

Naturally there is opportunity to make any number of custom properties with campsites or any other asset type to suit the needs of the system.

## Policies

Policies are rulesets that control how inventory is made available to users, how users can claim and exchange inventory, and how much users will pay for their inventory.

Certain policies are the same for many products, hence policies being their own entity rather than baked into the properties of products. This reusability reduces policy duplication from thousands to hundreds across the system.

### Policy Types

The system uses **four core policy types** that work together to define product behavior:

1. **[Booking Policy](#booking-policies)** - Controls when and how users can make reservations
   - Booking windows (rolling vs fixed)
   - Stay duration limits (min/max nights)
   - Check-in/check-out times
   - Special date intervals (holiday weekends)

2. **[Change Policy](#change-policies)** - Defines rules for modifying or cancelling reservations
   - Change/cancellation windows
   - Forfeited nights penalties
   - Change prohibition periods
   - Inventory re-release timing

3. **[Party Policy](#party-policies)** - Dictates party composition and size restrictions
   - Party size limits (min/max)
   - Age requirements for primary booker
   - Multi-unit booking limits
   - Vehicle restrictions

4. **[Fee Policy](#fee-policies)** - Defines all monetary charges
   - Nightly camping fees (can vary by age)
   - Reservation/booking fees
   - Change and cancellation fees
   - Additional charges (vehicles, deposits)
   - Discounts (seniors, special programs)

### Policy Structure in Products

Products reference policies in two ways:

- **Default Policies** - Stored as complete objects in the Product, used for ~95% of dates (zero additional queries needed)
- **Date Overrides** - Stored as policy IDs in a date map for special dates (holidays, peak seasons, etc.) that require different rules

When ProductDates are generated, the system resolves which policies apply to each date and denormalizes all policy data into the ProductDate record for optimal query performance.

### Policy Immutability and Versioning

Policies follow a **versioning model** rather than direct editing:
- Existing policies are never modified after being referenced by bookings
- New policy versions are created when rules need to change (e.g., "Summer Fee Policy v2")
- Products are updated to reference new policy versions
- Future ProductDates use the new version
- Existing reservations retain snapshotted values from old versions

This approach protects users from retroactive policy changes and maintains a clear audit trail.

### Root Policy Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|policy::\<policyType>::\policyId|'policy::booking::1'|
|sk|`String`|v\<policyIdVersion> or `latest` |'v1' or `latest|
|schema|[`Enum`](#schema-enums)|The schema/datatype (meta)|'policy'|
|identifier|`Number`|Also policyId. Disambiguates the policy if there are many policies of the same policyType.|1|
|policyId|`Number`|See identifier|1|
|displayName|`String`|Display name for the policy|'Standard Day Use Parking and Trail (ALL DAY) Booking Policy'|
|description|`String`|Description of the policy|'This booking policy is for Day Use - ALL DAY parking and trail passes.'|
|policyIdVersion|`Number`|The version number of the current version of the `policyId`|1|
|creationDate|`DateTime`|Timestamp when policy was created|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update|`2024-11-15T00:00:000Z`|

### Booking Policies
Booking policies define how inventory is made available to users and how users are able to claim inventory. They control booking windows, stay duration limits, physical arrival/departure times, no-show handling, and special date requirements like holiday weekend minimums.

Some definitions as used in the property table below:
* **desired arrival date** pertains to the date on which a user would like to arrive for their experience. If the user is planning on going for multiple days, the desired arrival date is the first day in the string of days.
* **desired departure date** pertains to the date on which a user would like to leave from their experience. If the user is planning on going for multiple days, the desired departure date is the last day in the string of days. The desired departure date can be the same as the desired arrival date if the experience does not extend overnight, but it cannot be less than the desired arrival date.
* **reservation date** pertains to the date on which the reservation is being made by the user, not the desired dates for which the reservation is for. 

**Some fields are optional** - products use only the fields relevant to their booking model (day use passes vs camping vs group sites).

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|policyType|[`Enum`](#policyType-enums)|Policy type.|'booking'|
|minStay|`Duration`|The minimum duration a user is permitted to reserve at once. Stored as duration object (not converted to days).|`{days: 1}`|
|maxStay|`Duration`|The maximum duration a user is permitted to reserve at once. Stored as duration object (not converted to days).|`{days: 14}`|
|reservationWindowType|[`Enum`](#reservation-window-type-enums)|The type of advanced booking window: 'rolling' or 'fixed'|'rolling'|
|rollingWindowOpenDuration|`Duration`|If rolling reservation window type, the duration of time before 00:00 on the desired arrival date that reservations are open to make.|`{months: 4}`|
|fixedWindowOpenDate|`DateTime`|If fixed reservation window type, the datetime after which users are permitted to book. Used when `resWindowType` is 'fixed'. Includes timezone offset.|`2025-01-17T08:00:00.000-08:00`|
|rollingWindowCloseDuration|`Duration`|The duration of time before 00:00 on the desired arrival date that reservations must be made by. If negative values, the duration is applied AFTER 00:00. Must be less than `reservationWindowOpens`. Note that this may apply even in fixed window cases.|`{months: 4}`|
|reservationOpeningTime|`Time`|If provided, used as the time of day (24H) reservations open, overriding time of day set by `rollingWindowOpenDuration`|`{hour: 7}`|
|reservationClosingTime|`Time`|If provided, used as the time of day (24H) reservations close, overriding time of day set by `rollingWindowCloseDuration`|`{hour: 18}`|
|checkInTime|`Time`|The time of day (24H) after which users are permitted to physically arrive at their reserved site/inventory|`{hour: 14, minute: 30}`|
|checkOutTime|`Time`|The time of day (24H) by which users must have physically vacated/given up their inventory|`{hour: 11}`|
|noShowTime|`Duration`|Duration after the reservation start day begins (at 00:00) after which the user is considered a no-show|`{hours: 37}`|
|allDatesBookedIntervals|`Array of Arrays`|Array of date intervals where users must book ALL dates in the interval if their booking includes ANY date in that interval. Used for holiday weekends and special events. Each inner array represents one interval.|`[["2025-06-28","2025-06-29","2025-06-30","2025-07-01"], ["2025-08-30","2025-08-31","2025-09-01"]]`|
|timezone|[`Enum`](#timezones)|The timezone which will be used for all temporal calcuations|America/Vancouver|

**Note on Duration Objects:**
- Store as `{days: X}`, `{weeks: X}`, or `{months: X}` - do NOT convert to days
- Preserves user intent and avoids February/leap year calculation issues
- API will need to convert to days for calculations when needed

### Change Policies
Change policies define how users are able to change existing claims they may have on inventory. Cancellations fall within change policies as the user is still changing an existing claim they have by returning all their claimed inventory to the system. Fee + Change policies can likely be rolled into 1 policy type.

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|policyType|[`Enum`](#policyType-enums)|Policy type.|'change'|
|areChangesAllowed|`Boolean`|Is the user permitted to change their inventory?|`true`|
|changeWindowDuration|`Duration`|The duration prior to the first date of a booking where a user is penalized in addition to change fees for making changes to their inventory. Before this window, changes and cancellations receive a full refund less change fees|`{weeks: 2}`|
|changeProhibitionDelayDuration|`Duration`|The duration after creating or changing a booking that a user is forbidden from making further changes (discourages speculative booking). |`{weeks: 1}`|
|isRestrictedBookingWindowApplied|`Boolean`|Applies the Restricted Booking Window policy. Certain reservations that were made on the first day of inventory release may not change their arrival date. |`false`|
|rereleaseDelay|`Duration`|The duration after inventory is rereleased after a change or cancellation when it again becomes available to reserve by someone else, eg "next day at 7am" would have a `rereleaseDelay` of `{days: 1}` but would rely on the `openBookingTime` in the `bookingPolicy` to determine what hour of the day it actually becomes available to book.|`{days: 1}`|
|inWindowNightsForfeit|`Number`|The number of nights worth of fees forfeit in addition to cancellation fees if the user makes changes within the change window|1|
|sameDayNightsForfeit|`Number`|The number of nights worth of fees forfeit in addition to cancellation fees if the user makes changes on the same day of their scheduled arrival|2|
|isFeeWaivedInWindow|`Boolean`|Is the change fee waived if the user makes a change within the change window (applicable to canoe circuits)|`false`|

### Fee Policies
Fee policies define all monetary charges associated with a product, including nightly fees, reservation fees, change/cancellation fees, additional charges, and discounts. 

**All fields are optional** - products use only the fields relevant to their pricing model (free permits, flat-rate parking, age-based camping fees, etc.).

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|policyType|[`Enum`](#policyType-enums)|Policy type.|'fee'|
|isAcceptingPayment|`Boolean`|Does this product require payment? When `false`, product is completely free.|`true`|
|currency|`String`|Currency code. Always "CAD" for now. Payment provider handles foreign currency conversion.|`"CAD"`|
|unitType|`String`|Type of unit being reserved (should match across all policies)|'campsite'|
|adultNightlyCampingFee|`Number`|Fee per adult per night, in dollars|35.00|
|youthNightlyCampingFee|`Number`|Fee per youth per night, in dollars|17.50|
|childNightlyCampingFee|`Number`|Fee per child per night, in dollars|0.00|
|flatUsageFee|`Number`|Single charge for product use (not per night). Used for day-use parking, permits, etc.|10.00|
|baseReservationFee|`Number`|Flat fee charged once per booking|10.00|
|unitReservationFee|`Number`|Fee per unit being reserved. Formula: `totalReservationFee = baseReservationFee + (units × unitReservationFee)`|5.00|
|baseChangeFee|`Number`|Flat fee charged per booking modification|20.00|
|unitChangeFee|`Number`|Fee per unit instance being changed. Unit instance = 1 unit on 1 night. Formula: `totalChangeFee = baseChangeFee + (unitInstances × unitChangeFee)`|5.00|
|baseCancellationFee|`Number`|Flat fee charged per booking cancellation|25.00|
|unitCancellationFee|`Number`|Fee per unit being cancelled.|0.00|
|additionalVehicleFee|`Number`|Fee per additional vehicle beyond the first. First vehicle included by default (number of included vehicles stored at product level).|10.00|
|damageDeposit|`Number`|Refundable deposit amount. Handling of refund/forfeiture managed by specific offering.|200.00|
|maxUnitCharge|`Number`|Optional cap on charges per individual unit. Prevents excessive charges on long stays.|500.00|
|seniorDiscountPercent|`Number`|Percentage discount for seniors.|50|
|hasSSCFEDiscount|`Boolean`|Social Service Fee Exemption program. Allows specific users to receive fee waivers validated at park entry. |`false`|
|SSCFEChangeCharge|`Number`|Change fee for SSCFE users. May be reduction or waived fee. |10.00|
|feeRegisterKey|`Primary Key`|The `pk` and `sk` from Fee Register that corresponds to this fee policy (legacy system reference)|`{'pk': 'FEES::7', 'sk': 'Cheakamus Lake Campground::Backcountry Camping::Child'}`|

### Party Policies
Party policies define rules and restrictions for party composition and size. They control who can make bookings (age requirements), party size limits, unit allocation, vehicle restrictions, and special requirements like access point declarations.

**All fields are optional** - products use only the fields relevant to their party restrictions (simple campsites vs complex multi-unit bookings).

|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|policyType|[`Enum`](#policyType-enums)|Policy type.|'party'|
|minSize|`Number`|Minimum total party size required. Used primarily for group sites requiring minimum attendance.|1|
|maxSize|`Number`|Maximum total party size allowed across all units in booking.|8|
|minOccupantAge|`Number`|Minimum age for PRIMARY BOOKER only (person making reservation). Children can be part of party even if below this age.|18|
|maxAdults|`Number`|Maximum number of adults allowed in entire booking (total across all units). Optional - used when age-based limits are needed.|12|
|maxYouthTotal|`Number`|Maximum number of youth allowed in entire booking (total across all units). Optional - used when age-based limits are needed.|8|
|maxChildTotal|`Number`|Maximum number of children allowed in entire booking (total across all units). Optional - used when age-based limits are needed.|6|
|maxUnitsPerBooking|`Number`|Maximum number of units that can be booked together. Controls adjacent sites/tent pads in single booking. Enables group camping or family multi-site bookings.|3|
|unitType|`String`|Type of unit being reserved (should match across all policies). Examples: "campsite", "tent pad", "cabin", "parking spot", "backcountry permit", "group site"|'campsite'|
|maxSizePerUnit|`Number`|Maximum party size per individual unit. Used when multiple units can be booked together. Optional - only needed for complex multi-unit offerings.|6|
|maxAdultsPerUnit|`Number`|Maximum adults per individual unit. Optional - only needed for complex multi-unit offerings.|4|
|maxYouthPerUnit|`Number`|Maximum youth per individual unit. Optional - only needed for complex multi-unit offerings.|4|
|maxChildPerUnit|`Number`|Maximum children per individual unit. Optional - only needed for complex multi-unit offerings.|3|
|maxVehicles|`Number`|Maximum vehicles allowed PER UNIT (not total). If booking multiple units, total vehicles = maxVehicles × numberOfUnits.|2|
|mustProvideAccessPoints|`Boolean`|Requires users to declare entry/exit points during booking. Used for backcountry sites, remote locations, safety tracking.|`false`|


## Permits
A permit is a document that captures inventory and assigns it to a specific user. It can be thought of a receipt or other proof of purchase that grants a user permission to use a specific asset on a specific date. It also doubles as an administrative record of which inventory items were claimed on which dates and by whom. 

**Asset** -> available on a specific date -> **Inventory** -> claimed by a specific user -> **Permit**

## Booking
A booking is a group of permits held by the same user for the same asset/inventory that span either a single date or many continuous dates.

Examples:
* Tentpad #43 at Rathtrevor Beach campground from 2024-08-15 to 2024-08-17 (3 nights, 3 inventory/permits, 1 fixed asset)
* One day-use pass for Joffre Lakes on 2024-07-22 (1 day, 1 inventory/permit, 1 flex asset)
* One tentpad at Wedgemount Lake campground (backcountry reservation) from 2024-08-15 to 2024-08-17 (3 nights, 3 inventory/permits, 1 flex asset)

# Scheduling
All of the previous datatypes primarily handle cases where data is static - that is, it does not change with time. In reality in a reservation system, properties like availability, cost, capacity, and others are in constant fluctuation. The reservation needs a way to keep track of these temporal properties and their relationships to static properties and datatypes.

As defined by [inventory](#inventory), it is predicted that the shortest interval that temporal properties can change between is **1 day**. Therefore, this implies that the properties of a single asset/product cannot have more than 1 value for any given day, and our scheduling system must deal in **days**.

Note: an example of a case where properties appear to change more than once per day might be the AM/PM day use passes for a day use area like Cheakamus. For the same 'assets' (parking spaces), the policies change during the day (AM capacity is only available in the morning, PM only in the afternoon). In this case, AM and PM offerings should be broken into their own products, such that each day has 2 offerings (AM or PM) but the properties of either do not change throughout the day (AM window is from 7am-12pm/1pm, PM window is from 12pm/1pm-dusk). Importantly, the assets and the durations they are offered for (inventory) managed by each product **have no overlap**.

## Calendar
A calendar is a data concept that allows for more granular control over the properties of a [product](#product) over a fixed period of time. It allows for system administrator to change how a product is offered on a predefined schedule if a product's properties change depending on the date, day of week, season, etc. 

At its core, a calendar contains a start date, an end date, and a [schedule](#schedule-properties) that contains any deviations from the base product properties that occur on any day in between the start and end dates. The schedule properties on a given day will overwrite the base product properties on that given day. 

Once a calendar is defined, the `buildSchedule` function can be run with the API to build out the calendar into [one product item for every day](#specific-date-product-properties) it is offered between the start date and end date. These date-specific products will be what the user looks at to determine day-to-day availability of a certain product. They are analogous to the `reservations` object used in Day Use Pass. For every date between the start and end date inclusive, the `buildSchedule` function looks for that date in the calendar schedule. If the calendar contains changes on that date, the date-specific product item will contain those changes (essentially overwriting the base product properties). In cases where properties are not changed by the calendar, or where dates are not present in the calendar, the base product properties will be copied into the date-specific product.

The overwrite currently is just a basic object merge with the schedule properties taking precedence over the base product. 

For example, some day use passes are only offered on weekends and holidays. In this case, the base product properties would define what the day use offering is like on the weekends and holidays. The calendar would contain the start and end date for the season, and a schedule where every non-holiday weekday has `isPermitRequired: false`. When the schedule is built, only dates where `isPermitRequired: true` will be built into date-specific products. 

### Calendar Properties
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|calendar::\<orcs>::\<activityType>::\<activityId>|'calendar::7::dayuse::1'|
|sk|`String`|\<productId>::\<startDate>|'1::2024-12-10'|
|orcs|`Number`|The ORCS number of the parent protected area|7|
|schema|`String` or `Enum`|The schema/data type (meta)|'calendar'|
|activity|`String`|Parent activity `sk`|'dayuse::1`|
|activityId|`Number`|ActivityId of the parent activity|1|
|activityType|`String` or `Enum`|The activity type (meta)|'dayuse'|
|startDate|`ISODate`|The start date of the calendar|2024-12-10|
|endDate|`ISODate`|The end date of the calendar|2025-02-15|
|schedule|`Schedule`|See [schedule properties](#schedule-properties)|{Schedule}|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|

### Schedule Properties
A schedule is a complex object where each key is an `ISODate` between `startDate` and `endDate`. If the base product properties deviate on an `ISODate`, the property with that `ISODate` key contains a sub-object with all the deviations.

**Example**
```
schedule: {
	2024-12-12: {
		isPermitRequired: false;
	},
	2024-12-13: {
		isPermitRequired: false;
	},
	2024-12-15: {
		baseCapacity: 250;
		description: 'Base capacity changed to account for expected change in demand to visit this facility';
	}
	
}
```
## Timezones
BC has [4 timezones](https://en.wikipedia.org/wiki/Time_in_Canada#/media/File:Canada_time_zone_map_-_en.svg):
|**Abbreviation**|**IANA String**|
|---|---|
|`PST/PDT`|`America/Vancouver`|
|`MST/MDT`|`America/Edmonton`|
|`MST`|`America/Fort_Nelson`|
|`MST`|`America/Creston`|
All reservations are currently done in `America/Vancouver` regardless of location.
`America/Creston` is rarely used and can be interchanged with `America/Fort_Nelson` since they share the same patterns.

# Users
Some projected user properties for users of all types within the system.
### User Contact Information
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|user::\<userId>|'user::745y2934927374'|
|sk|`String`|'information'|'information'|
|userId|`String`|Unique user id, likely generated by cognito|'745y2934927374'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'userInfo'|
|userName|`String`|Display name for the user|'Bruce Wayne'|
|role|[`Enum`](#user-role-enums)|The permissions role of the user| 'public'|
|email|`String`|User contact email|'bruce@waynetech.com'|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|

### User Booking History
|**Property Name**|**Property Type**|**Definition**|**Example**|
|---|---|---|---|
|pk|`String`|user::\<userId>|'user::745y2934927374'|
|sk|`String`|'bookings::\<year>'|'bookings::2024'|
|year|`Number`|Year of interest|2024|
|userId|`String`|Unique user id, likely generated by cognito|'745y2934927374'|
|schema|[`Enum`](#schema-enums)|The schema/data type (meta)|'userBookings'|
|bookings|`[PrimaryKey]`|An array of booking keys to date of the year of interest|[]|
|version|`Number`|Data revision (meta)|1|
|creationDate|`DateTime`|Timestamp of original data creation in UTC (meta)|`2024-11-15T00:00:000Z`|
|lastUpdated|`DateTime`|Timestamp of last update in UTC (meta)|`2024-11-15T00:00:000Z`|

# ENUMs
#### Schema ENUMs
```
protectedArea
geozone
facility
activity
product
asset
policy
permit
calendar
userInfo
userBookings
```
#### Timezone ENUMs
See [timezones](#timezones).
```
America/Vancouver
America/Edmonton
America/Fort_Nelson
America/Creston
```

#### FacilityType ENUMs
```
campground
structure
trail
accessPoint
naturalFeature
dayUse
```

#### FacilitySubType ENUMs
```
// structures
parkingLot
boatLaunch
yurt
building
cabin

// natural features
lake
summit
pointOfInterest
bay
river
beach
```

#### ActivityType ENUMs
```
frontcountryCamp
backcountryCamp
groupCamp
dayuse
boating
cabinStay
canoe
```

#### SubActivityType ENUMs
```
// frontcountryCamp
campsite
walkin
rv

// backcountryCamp
reservation
passport

// groupCamp
*N/A*

// dayuse
vehicleParking
trailUse
shelterUse
saniUse
showerUse
elecUse

// boating
dockMooring
buoyMooring

// cabin
frontcountry
backcountry

// canoe
portionCircuit
fullCircuit
```
#### Season ENUMs
```
regular
offSeason
summer
winter
fall
spring
```
#### Inventory AllocationTypes ENUMs
```
flex
fixed
```
#### Facility Status ENUMs
```
open
closed
```

#### AssetType ENUMS
```
// likely important for reservations
campsite
rvSite
trailCapacityUnit
parkingStall
parkingStallTrailer
bunk
picnicShelter

// less important but still may be used in the future
gatehouse
picnicTable
fireRing
toilet
outhouse
potableWaterSource
foodCache
```
#### PolicyType ENUMs
```
booking
fee
change
party
```
#### Reservation Window Type ENUMs
```
rolling
fixed
```
#### User Role ENUMs
```
superadmin
public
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



